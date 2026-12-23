---
title: 拆解 LEAN CLI（六）一次模拟部署如何停下来
date: 2026-12-23T04:01:00Z
---

两个终端，两个 Python 进程。终端 A 正在等 LEAN 退出，终端 B 刚刚敲下 `lean live stop PaperHarbor`。它们各自创建了 `container`，内存互不相通。B 怎样找到 A 启动的引擎，又怎样确认它收到了指令？

## 把实验缩到一次启停

在前几篇的 `work` 工作区里单独建一个模拟项目。我们只关心引擎从初始化到退出的过程，因此把 Harbor 中的行情订阅与调仓逻辑都拿掉。

```bash
lean project-create PaperHarbor --language python
```

将 `PaperHarbor/main.py` 替换成下面的内容。

```python
from AlgorithmImports import *


class PaperHarbor(QCAlgorithm):
    def initialize(self):
        self.set_cash(100000)
        self.log("PAPER_READY")

    def on_end_of_algorithm(self):
        self.log("PAPER_END")
```

终端 A 在配置好 `lean-root` 的工作区启动原生模拟部署。

```bash
lean live deploy PaperHarbor \
  --brokerage 'Paper Trading' \
  --data-provider-live 'Custom data only'
```

两个选项回答两个独立的问题。`Paper Trading` 选择模拟经纪商。`Custom data only` 把行情输入留给自定义数据源，SPY 的实时价格需要另行接入。这个策略只写生命周期日志，等待行情的 `on_data` 在此处没有用处。

等终端 A 出现 `PAPER_READY` 并进入运行状态，在同一个工作区打开终端 B。先确认输出位置，再发出停止指令。

```bash
ls -la PaperHarbor/live/*/.native/
lean live stop PaperHarbor
lean logs --live --project PaperHarbor
```

`PAPER_READY` 说明引擎调用了初始化函数，B 中的成功消息说明命令处理器返回了成功回执，A 中的结束日志和进程退出则是收尾证据。它们发生在不同的时刻。把三个观察点记下来，出了问题就能缩小检查范围。

## 终端 A 如何留下地址

`live deploy` 可以使用已有的 `--environment`，也可以像上面这样明确指定券商与行情源。这两种输入互斥。后者从 `lean-cli` 环境骨架开始，把供应商设置放进指定环境，检查 `live-mode`，再准备运行 ID 和输出位置。默认输出在 `PaperHarbor/live/年-月-日_时-分-秒/`。[部署回调](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/live/deploy.py#L163)

原生回测和模拟部署共用 `NativeRunner.run`。两者都将引擎配置写入临时目录。检测到实时模式后，执行器把经纪商名称写入输出元数据，另建 `.native/` 作为子进程工作目录，并创建一个空的 `running` 文件。启动命令仍通过 `--config` 指向临时配置。`finally` 负责在子进程结束后移除标记。[原生运行过程](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/native_runner.py#L83)

有了稳定的工作目录，引擎就能在这里接收文件命令。临时配置可以随启动进程清理，B 只需知道项目所在的位置。

## 终端 B 如何选中一次部署

`get_latest_live_directory` 在项目的 `live/` 下按目录名称逆序检查，取第一个包含 `log.txt` 的目录。默认时间戳使字典序与启动顺序一致。改用自定义名称，或者把 `--output` 指到项目外，就会改变这个查找过程的结果。做启停实验时，给每个同时运行的实例使用独立项目目录，方便确认指令去向。[查找部署](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/config/project_config_manager.py#L77)

`send_command` 接下来查看 `.native/`。若目录存在，要求其中的 `running` 文件也存在。若目录缺席，就从输出元数据取出容器名，交给 `DockerManager` 在容器里写入命令文件。部署当时留下的目录结构决定了这里的通信方式。

[![终端 B 将停止命令写进原生工作目录，引擎读取命令后按命令 ID 写回结果，终端 B 轮询并核对回执。](/lean-cli/live.svg)](/lean-cli/live.svg)

## 两个 ID 各有用途

`stop` 生成一个 UUID，把它放在 `AlgorithmStatusCommand` 的 `Id` 字段中，目标状态设为 `Stopped`。以下是省略类型全名和长 ID 后的消息示意。[stop.py](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/live/stop.py)

```json
{
  "$type": "AlgorithmStatusCommand",
  "Id": "a1b2",
  "Status": "Stopped"
}
```

原生发送路径又生成一个独立的随机文件名。假设这次的文件名后缀缩写成 `c3d4`，文件在工作目录里经历如下变化。

1. 发送方把完整 JSON 写入 `command-c3d4.tmp`。
2. 同目录中调用 `replace`，将文件改名为 `command-c3d4.json`。轮询 `command*.json` 的引擎这时才看见它。
3. 引擎读取正文里的 `Id`。发送方等待的是 `result-command-a1b2.json`，后缀来自消息正文。

文件名解决多次写入的命名冲突，消息 ID 将请求和回执配对。临时文件再改名还解决了一个时序问题。假如引擎正好在写入一半时扫描目录，此时它只能看到扩展名为 `.tmp` 的文件。[发送与轮询](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/live/live.py#L40)

`get_result` 在原生路径用单调时钟计算截止时间。结果文件暂时缺失或尚无法解析为 JSON 时，默认隔一秒重试，默认超时三十秒。读取成功后将键名统一转为小写，检查 `success`，失败时报告引擎返回的错误。

如果 B 超时，先检查 A 中的日志、对应运行目录里的回执和进程状态。超时说明在期限内缺少可读的结果。引擎有可能已经执行指令。`running` 也只是启动进程维护的标记，强制结束进程时可能保留下来。

## 终端界面怎样复用命令

回到工作区运行 `lean ui`，选中之前的 Harbor。按 `b` 触发本地回测，按 `v` 查看已有结果。这里能看到另外两种跨进程协作方式。

`ProjectAction` 将按键映射成参数。常规 Python 安装使用 `sys.executable -m lean` 启动子进程，设置 `LEAN_UI_COMMAND`，再逐行读取输出。子进程重新经过第二篇的 Click 入口。于是同一个用户的 `lean-root`、当前工作区的 `lean.json` 和项目参数仍然生效。[UI 动作](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/ui/actions.py#L40)

查看结果时，`LocalBacktest` 优先用输出元数据中的 ID 定位完整 JSON，也能从目录中的数字文件名回退查找，跳过摘要与订单事件文件。若遇到正在写入的 JSON，`load` 可以暂时返回空值。UI 后续读取的是磁盘上正在形成的结果。[结果读取](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/ui/results.py#L224)

至此再看最初那条 `lean backtest Harbor`，可以从结果反向读回去。数字文件名关联一次运行，`code/` 留下当时的源码，`lean.json` 定位行情，`lean-root` 定位执行环境。到了模拟部署，工作目录又多承担了一项任务，让后来打开的终端也能向正在运行的引擎送达一条命令。

[回到系列与示例](/posts/lean-cli-01-workspace/) · [回看参数实验与报告](/posts/lean-cli-05-experiments/)
