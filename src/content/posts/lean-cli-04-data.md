---
title: 拆解 LEAN CLI（四）行情、共享库与对象存储
date: 2026-12-23T04:03:00Z
---

同一份 `main.py`，在两个工作区里可能读到两段行情、导入两份同名库，甚至接着上一次实验留下的状态运行。要复查 Harbor 的结果，先问一个很具体的问题。`FIRST` 那行日志里，哪一个值能一路追到磁盘上的输入文件？

## 从一根 K 线反查数据

第一篇的策略订阅了美股 SPY 分钟线。对这份随仓库分发的样本，`data-folder` 指向工作区的 `data/`。从市场、分辨率、标的和交易日逐级往下找，会落到一个按日打包的文件。

```bash
bars=data/equity/usa/minute/spy/20131007_trade.zip
unzip -l "$bars"
unzip -p "$bars" | head -3
sha256sum "$bars"
```

`trade` 存放成交数据，`quote` 存放报价。Harbor 访问的是 `data.bars`。即使同一目录里已经有 `20131007_quote.zip`，仍要确认成交文件存在。再往前一步，可以核对五个交易日的文件指纹。

```bash
sha256sum data/equity/usa/minute/spy/201310{07..11}_trade.zip
```

指纹能验证同一批归档是否发生变化。要把原始记录和 `bar.close` 对上，还要考虑 LEAN 对价格单位和股票复权的处理。检查数据目录里的 `factor_files` 和 `map_files`，前者涉及价格调整，后者涉及证券代码映射。Docker 执行器甚至要根据本地目录的组织形式调整读取这些辅助文件的组件。[数据提供器准备](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/docker/lean_runner.py#L440)

## 下载命令里的两份规格

从历史数据下载入手，能看见 CLI 怎样把一个供应商的能力转成命令行选项。运行下面两条帮助命令，留意同一个供应商在哪些地方出现。

```bash
lean backtest --help
lean data download --help
```

随包安装的 `providers.json` 描述模块及其输入项。`lean.models.cli` 读取它，构造 `JsonModule`，按券商、数据下载器、实时队列处理器和历史提供器等角色组织。`get_configs_for_options("download")` 取下载器的输入配置，`options_from_json` 再逐个生成 Click 选项。比如带连字符的选项名，到了 Python 回调里会变成下划线形式。[模块加载](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/models/cli/__init__.py) · [选项生成](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/models/click_options.py)

另一份规格在用户选定提供器之后才参与工作。以 Bybit 为例，设置了 `lean-root` 后，下载命令会优先找与引擎目录并列的 `Lean.Brokerages.ByBit/bybit.json`，读取 `module-specification.download`。里面的市场、证券类型、数据类型和分辨率限定了本次请求的可选值。供应商出现在帮助页、通过参数校验、运行时具有对应插件，分别需要这三处支持。

[![内置模块生成 Click 选项，供应商规格约束请求，下载器经 Docker 写入工作区数据目录，后续本地回测读取归档。](/lean-cli/data.svg)](/lean-cli/data.svg)

缺少本地规格时，Binance 有内置的下载范围。其他带 `specifications_url` 的提供器可以通过 HTTP 获取规格。输入的多个 ticker 会按逗号拆分、去空格并转大写，起始日期必须早于结束日期。[下载命令](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/data/download.py#L195)

例如，要观察一次日期校验，可以故意把开始和结束设在同一天。这个例子使用本地 Binance 规格支持的成交小时线。

```bash
lean data download --data-provider-historical Binance \
  --ticker BTCUSDT --market Binance --security-type Crypto \
  --data-type Trade --resolution Hour \
  --start 20240101 --end 20240101
```

在通过命令前置检查的环境里，预期会收到 `Historical start date cannot be greater than or equal to historical end date.`。若要实际取数，可把结束日期改为 `20240105`，按提供器提示完成设置。需要可用的 Docker 环境、本地引擎镜像和行情源访问权限。这个外部行情例子独立于 Harbor 的 SPY 样本。

`download` 使用 `get_basic_docker_config_without_algo`，因为它只需数据目录和提供器配置。容器里负责执行的是 `QuantConnect.DownloaderDataProvider.Launcher.dll`。回测则可用 `--data-provider-historical Local` 从已有文件取数。即使前面的回测走原生路径，独立下载命令也会进入 Docker。[下载器启动参数](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/data/download.py#L258)

选择提供器还有持久影响。`set_properties` 把提供器返回的字段更新到工作区配置，再用 `json.dumps` 重新序列化整份文件。自定义注释在这个过程中可能丢失。如果工作区放在版本控制下，审阅变更时也要检查服务连接参数，按私有配置管理凭据。[写回逻辑](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/config/lean_config_manager.py#L123)

## 让两个策略共享同一份代码

行情放在 `data/`，可复用的项目代码放在 `Library/`。用脚手架生成一个微型库，观察引用如何建立。

```bash
lean project-create Library/Weights --language python
lean library add Harbor Library/Weights
cat Harbor/config.json
```

工作区根目录下的 `Library` 会触发特殊模板。Python 项目的文件名变为 `Library.py`，其中有一个 `add` 函数。`library add` 先识别本地库，再由 `LibraryManager` 记录项目引用。可以在 Harbor 的 `initialize` 函数内临时加入两行，做一次导入检查。[项目生成](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/create_project.py#L429) · [库管理器](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/util/library_manager.py)

```python
from Weights import Library
self.log(f"LIBRARY {Library.add(2, 3)}")
```

```bash
lean backtest Harbor --output Harbor/backtests/library
grep LIBRARY Harbor/backtests/library/log.txt
```

为什么能从 `Weights` 导入？`get_complete_lean_config` 先将库引用整理成 `python-additional-paths`，其中包括 `/Library/Weights` 与 `/Library`。Docker 挂载同名目录，原生执行器则把这些路径改写成工作区下的实际路径。日志里的 `LIBRARY 5` 说明策略已成功调用这个库。实验结束后可移除两行探针，再执行 `lean library remove Harbor Library/Weights`。

第三方 Python 包走另一条路径。`lean library add` 可以更新项目的 `requirements.txt`，`--no-local` 控制是否跳过本地安装步骤。原生启动时加载引擎的虚拟环境。已有依赖清单的项目可显式安装到这里。[Python 包处理](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/library/add.py#L219)

```bash
uv pip install --python ../Lean/Local/.venv/bin/python \
  -r Harbor/requirements.txt
```

## 一个跨回测保留的值

给 Harbor 加一项只在实验期间使用的观察。在 `initialize` 中放入以下代码，每次运行都读取同一个专用键，再写入这次的标签。

```python
key = "harbor/demo/last-label"
if self.object_store.contains_key(key):
    self.log(f"PREVIOUS {self.object_store.read(key)}")
self.object_store.save(key, self.label)
```

```bash
lean backtest Harbor --parameter label first
lean backtest Harbor --parameter label second
lean logs --project Harbor --backtest
```

第二次日志应出现 `PREVIOUS first`。移除这段探针再继续下一篇，避免并行实验写同一个键。运行目录按次创建，对象存储的根却是工作区的 `storage/`。即便每次都指定全新的 `--output`，策略仍可能读到先前的值。

在这个分支，`lean object-store list` 和 `get`、`set` 几个子命令都会请求系统打开本地存储目录。无桌面环境里直接查看 `storage/` 即可。归档实验时，记录读过的键、库的版本和行情指纹，才能解释为什么同一份代码在下一次获得不同输入。[对象存储入口](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/object_store/list.py) · [打开目录的实现](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/util/object_store_helper.py)

[系列与示例](/posts/lean-cli-01-workspace/) · [下一篇，从研究笔记到可复查的报告](/posts/lean-cli-05-experiments/)
