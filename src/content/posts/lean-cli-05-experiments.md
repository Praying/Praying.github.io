---
title: 拆解 LEAN CLI（五）从研究笔记到可复查的报告
date: 2026-12-23T04:02:00Z
---

实验开始前，先在纸上写下三个仓位，25%、50%、75%。让 Harbor 在同一周、同一分钟收到第一根 SPY 行情。每次只调仓一次，比较三组结果。假如优化器说某组净利润最高，能否从那份报告一路找回它用过的行情、参数和订单？

## 在笔记本里看清样本

在第一篇的工作区里启动研究环境。原生模式使用引擎的 Python。换用第三篇构建的研究镜像时，给同一条命令追加 `--image lean-local-research:dev`。

```bash
lean research Harbor --port 8888 --no-open
```

原生执行器用临时目录作为 `IPYTHONDIR`，把构建产物里的 `start.py` 链接到 IPython 启动目录，再通过 `LEAN_RESEARCH_CONFIG` 传入本次配置。JupyterLab 以项目目录为工作目录，监听 `127.0.0.1`。`--no-open` 让浏览器由读者自己打开。端口被占用时，`port_retries=0` 会让启动直接失败，可换一个端口再试。[研究命令](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/research.py) · [启动过程](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/native_runner.py#L133)

沿终端打印的本机链接进入 JupyterLab，新建 Python 笔记本。先看一个交易日上午的数据。查询区间一直延伸到次日零点，给 10 月 7 日留出完整的一天。

```python
from AlgorithmImports import *
from datetime import datetime

qb = QuantBook()
spy = qb.add_equity("SPY", Resolution.MINUTE).symbol
bars = qb.history(
    spy, datetime(2013, 10, 7), datetime(2013, 10, 8),
    Resolution.MINUTE
)
print(bars.shape)
print(bars.head(3))
```

从表头找到时间索引和 `close`，同回测的 `FIRST` 对照。先看时间，再看价格。时间相差一分钟时，先确认比较的两端用的是 K 线开始时间还是结束时间。Harbor 记录了 `bar.end_time`。空表则应回到第四篇的样本检查。把这两个问题解决，再开多组任务，可以省去逐份翻日志的工夫。

## 一次优化需要两份配置

关掉研究进程，或者在同一工作区另开终端。确认 Harbor 只含第一篇的策略逻辑。先用默认输出目录跑一次普通回测，给估时提供依据。下面的 Bash 数组把两次命令的共同条件放在一起。

```bash
lean backtest Harbor
search=(
  --strategy 'Grid Search'
  --target 'Net Profit'
  --target-direction max
  --parameter weight 0.25 0.75 0.25
  --max-concurrent-backtests 2
)
lean optimize Harbor "${search[@]}" --estimate \
  --output Harbor/optimizations/estimate
lean optimize Harbor "${search[@]}" \
  --output Harbor/optimizations/grid
```

同样叫 `--parameter`，这里需要四个值。`weight` 是参数名，后三项依次是下界、上界和步长。这一维的网格有三个取值，最多同时运行两个回测。选择净利润只为了让比较标准足够简单。五天样本中，持有同一标的的收益很容易随仓位一起变化，排序反映了这段行情给各档敞口带来的结果。

[![优化器读取搜索配置，把三种 weight 分发给使用同一份策略配置的子回测，随后按子任务 ID 定位结果。](/lean-cli/experiments.svg)](/lean-cli/experiments.svg)

`optimize` 有三种输入方式。直接执行会进入向导，读取项目参数供选择。提供 `--strategy` 时，`ensure_options` 要求同时给出目标、方向和参数范围。提供 `--optimizer-config` 时读取已有的优化配置，这个选项和 `--strategy` 互斥。[优化命令](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/optimize.py#L204)

第一份配置描述搜索任务。CLI 将 `Grid Search` 转成策略类名，调用 `OptimizerConfigManager` 解析目标、参数与约束，把它们写进输出目录的 `optimizer-config.json`。第二份配置交给子回测。它沿用 `backtesting` 环境，包含入口、数据路径和项目参数。[参数解析](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/config/optimizer_config_manager.py#L123)

原生模式下，`NativeRunner.optimize` 为优化器和子回测各建一个临时目录。优化器的配置通过 `lean-working-directory` 指向子回测目录，通过 `lean-binaries-location` 指向引擎 Launcher。父进程启动的是 `QuantConnect.Optimizer.Launcher.dll`。这样，父任务能说明「尝试哪些组合」，子任务能说明「每一组如何运行」。[原生优化](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/native_runner.py#L105)

## 同一条日志的两种用途

估时先筛选 `Harbor/backtests/` 下名称符合默认时间戳格式的目录，取最新一次运行，用 `log.txt` 中首尾 `TRACE::` 的时间差近似单次耗时。前几篇使用的 `baseline`、`native` 等自定义目录会被这一步跳过。[单次耗时的计算](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/optimize.py#L34)

优化器以 `--estimate` 启动后，把预计回测次数写进日志。CLI 用次数乘以单次耗时，再除以并发数。假如单次 8 秒，上面的参数会给出 12 秒估计。最多同时执行两个任务，三个等长任务实际需要两轮，理想情况下也要 16 秒。准备环境和资源争用还会再占用时间。

正式搜索结束后，CLI 从优化日志提取 `ParameterSet` 和 `backtestId`，读取首个匹配项对应的结果文件来展示统计。可以从相同位置复核每组参数与结果的对应关系。[结果读取](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/optimize.py#L335)

```bash
grid=Harbor/optimizations/grid
cat "$grid/optimizer-config.json"
grep ParameterSet "$grid/log.txt"
```

选择一条记录，把它的 `backtestId` 记为 `child`。完整结果位于 `$grid/$child/$child.json`。优化目录自己的 `config` 中记录的是整个搜索任务的 ID。针对某一组生成报告，就用这组的子任务文件。

## 把报告钉在一次确定的回测上

回到第一篇的 `baseline`，这份普通回测可以完整演示从元数据到报告的路径。下面用 Python 标准库提取 ID，避免把摘要或订单事件误当成完整结果。

```bash
out=Harbor/backtests/baseline
id=$(python3 -c 'import json,sys; print(json.load(sys.stdin)["id"])' < "$out/config")
lean report --backtest-results "$out/$id.json" \
  --strategy-name 'Harbor baseline' \
  --report-destination "$out/report.html"
```

需要哪一组实验的报告，就将 `--backtest-results` 改成对应的子任务路径，同时更改标题和输出位置。指定 `--pdf` 会额外生成 PDF，主机端需要 WeasyPrint、Pango 和可用字体。覆盖已有报告要显式加 `--overwrite`。[报告命令](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/report.py#L132)

省略结果路径时，CLI 从当前目录向下搜索 `backtests/*/*.json`，按修改时间选出一个目录，再根据它的元数据寻找完整结果。只要有人重新写过旧实验的 JSON，自动选择就可能改变。原生报告进程从 `Report/bin/Release` 取模板和样式，在临时目录生成文件，再复制到目标位置。[自动选取逻辑](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/config/output_config_manager.py#L132) · [按 ID 找结果](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/util/live_utils.py#L219)

我会把报告同完整 JSON、策略快照、优化配置和输入版本放在一起。下次翻到一条收益曲线，可以先找到对应的订单，再回看触发这笔订单的第一根行情。

[系列与示例](/posts/lean-cli-01-workspace/) · [下一篇，一次模拟部署如何停下来](/posts/lean-cli-06-live/)
