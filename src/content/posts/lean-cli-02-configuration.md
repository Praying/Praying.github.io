---
title: 拆解 LEAN CLI（二）命令行里的参数去了哪里
date: 2026-12-23T04:05:00Z
---

给策略加一个实验标签，下一次只调仓位，标签却恢复成了 `default`。打开项目配置，原来的标签还好端端地留在那里。要弄清楚发生了什么，可以把同一条命令截成三段看。终端把什么交给了 Click，回测命令改了哪些值，启动时引擎能读到哪一份配置？

## 先把差别做出来

沿用第一篇的 `Harbor`。在 `Harbor/config.json` 中找到 `parameters`，只把这个字段的值改成下面这个对象，保留同级的语言、描述和已有 ID。

```json
{
  "weight": "0.25",
  "label": "october"
}
```

在工作区根目录运行两次。分别指定输出位置，便于事后逐行比对。

```bash
lean backtest Harbor --output Harbor/backtests/project
lean backtest Harbor --output Harbor/backtests/override \
  --parameter weight 0.75
grep FIRST Harbor/backtests/{project,override}/log.txt
```

第一条日志的末尾应当是 `weight=0.25 label=october`，第二条是 `weight=0.75 label=default`。第二次传入的参数字典只有一项。策略读不到 `label`，便执行了 `or "default"`。这个回退值来自我们写的策略。

[![两次回测都先读取项目参数，第一次沿用两项，第二次传入 weight 后整组替换，缺失的 label 由策略补上。](/lean-cli/configuration.svg)](/lean-cli/configuration.svg)

## 谁接住了终端输入

安装时，`setup.py` 把 `lean` 入口绑定到 `lean.main:main`。用 `python -m lean` 运行时，`__main__.py` 也调用同一个函数。这让终端 UI 能选定当前解释器，在子进程里重新走完整的解析流程。[安装入口](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/setup.py) · [模块入口](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/__main__.py)

导入 `lean.commands` 会执行一组显式的 `add_command` 调用。根组是 Click 的 `AliasedCommandGroup`，所以 `create-project` 和 `project-create` 可以到达同一个回调。顺着注册表查一条命令，比在整个仓库搜索命令名更快，尤其是 `live` 这样还带子命令的组。[注册表](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/__init__.py) · [根命令](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/lean.py)

回测函数上有一行很值得停下来的声明。

```python
@command(cls=LeanCommand, requires_lean_config=True, requires_docker=True, supports_native=True)
```

`LeanCommand` 把准备工作分到两个时间点。

1. **解析选项时**，`get_params` 增补 `--verbose`，对需要工作区的命令还增补 `--lean-config`。后者的回调提前把路径交给配置管理器。`expose_value=False` 让业务函数省去了同名形参。项目路径由 `PathParameter` 展开用户目录、解析成绝对路径，再检查存在性和文件类型。
2. **调用业务函数前**，`invoke` 先确认工作区。它还根据命令是否支持原生、是否指定镜像以及是否设置 `lean-root`，决定是否需要 Linux 上的 Docker 权限检查。`requires_docker=True` 与 `supports_native=True` 因而可以同时出现。[LeanCommand](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/click.py)

遇到参数格式错误，Click 产生的 `UsageError` 会回到 `main`。入口调用 Click 时传了 `standalone_mode=False`，因此能统一打印帮助、处理取消、按条件清理临时目录并设置失败退出码。排查时用 `lean backtest Harbor --verbose` 可以看到调试信息。共享日志前注意其中的主机名、路径和参数值。[main.py](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/main.py)

## 管理器是怎样接起来的

全局的 `container` 在导入时由 `Container()` 创建。这里的容器是一个 Python 对象，负责组装其他对象。`initialize` 先把文件路径交给 `Storage`，再组装配置管理器、项目管理器和执行器。命令通过 `container.project_manager` 等属性取用它们。执行器的构造函数则显式接收自己需要的依赖。[container.py](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/container.py)

例如，`LeanConfigManager` 持有 `ProjectConfigManager`，所以能把项目参数带进引擎配置。`OutputConfigManager` 持有 `LeanConfigManager`，所以按 ID 查找结果时知道从哪个工作区开始。测试可以向 `initialize` 传入替身，截住 Docker 调用，直接检查准备好的挂载列表。原生执行器的创建时间稍晚，等命令拿到实际的 `--image` 后才调用 `NativeRunner.resolve`。

## 四个位置，各自回答一个问题

**用户习惯存在哪里？** `~/.lean/config` 保存 `lean-root`、默认语言和镜像偏好。`~/.lean/cache` 另存曾经用过的工作区配置路径。在不同目录执行 `lean config get lean-root`，读取的是同一用户的设置。[CLIConfigManager](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/config/cli_config_manager.py)

**行情从哪里读？** `LeanConfigManager` 优先使用显式指定的配置，否则从当前进程的工作目录逐级向上找最近的 `lean.json`。查找失败时，`invoke` 会让用户从仍然存在的缓存路径中选择。没有候选才报错。相对的 `data-folder` 以选中的配置文件所在目录为基准。[查找工作区](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/config/lean_config_manager.py#L45)

这条规则在脚本里尤其重要。从 `work` 的父目录运行同一个项目，可以把工作区写清楚，免得脚本等待交互选择。

```bash
lean backtest work/Harbor --lean-config work/lean.json
```

**运行哪一个算法？** `find_algorithm_file` 收到文件时直接使用，收到目录时依次找 `main.py` 和 `Main.cs`。入口所在目录的 `config.json` 提供项目参数、库引用和 `local-id`。首次需要本地 ID 时会生成并保存它。例如本地 ID 为 `123456789`，合成后的 `project-id` 是 `-123456789`，`job-project-id` 是 `123456789`。[入口选择](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/util/project_manager.py#L61) · [项目标识](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/config/project_config_manager.py#L52)

**本次结果属于谁？** `Harbor/backtests/project/config` 这个无扩展名的文件保存运行 ID。`get_backtest_id` 优先复用目录中已有的 ID，新建时则在九位随机数前加上 `1`。两个不同目录可以共享项目 ID，各有自己的回测 ID。把新实验写进旧目录会复用原 ID，还可能留下旧文件。[输出元数据](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/config/output_config_manager.py#L164)

## 最后一笔赋值

在 `get_complete_lean_config` 里，工作区配置被读成字典，环境设为 `backtesting`。本地化处理会从顶层及各环境移除旧账户字段，将旧的 API 数据提供器换成本地默认实现。接着填入语言、入口位置以及项目里的 `parameters`。此时两个实验的参数仍完全一样。[合成引擎配置](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/config/lean_config_manager.py#L195)

分歧发生在回测回调快结束的地方。下面保留了影响参数的两次赋值，省去了中间步骤。[backtest.py](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/backtest.py#L343)

```python
config["parameters"] = project_config.get("parameters", {})

if parameter:
    config["parameters"] = lean_config_manager.get_parameters(parameter)
```

`--parameter` 的 Click 类型是 `(str, str)`，可以出现多次。`get_parameters` 调用 `dict(parameters)`，同名键以后一次为准，数值在此处仍是字符串。想在第二次保留标签，就把它一并写出来。

```bash
lean backtest Harbor --output Harbor/backtests/tagged \
  --parameter weight 0.75 --parameter label october
```

这次赋值只改运行中的字典。历史数据提供器的设置另有一条写回 `lean.json` 的路径。若要判断命令会留下哪些变化，沿着 `Storage.set` 和 `set_properties` 找到实际写文件的位置，比套用一张通用的「配置优先级表」更可靠。

[系列与示例](/posts/lean-cli-01-workspace/) · [下一篇，原生进程与 Docker 的分岔口](/posts/lean-cli-03-runners/)
