---
title: 拆解 LEAN CLI（一）从空目录到第一次回测
date: 2026-12-23T04:06:00Z
---

敲下 `lean backtest Harbor`，屏幕上滚过一串收益和回撤。把项目拷到另一台机器，命令一字没改，却收到了构建 Docker 镜像的提示。哪一个文件决定了两次运行的差别？

先看用户目录里的 `~/.lean/config`。其中的 `lean-root` 指向一份编译好的 LEAN 源码。对支持原生运行的命令，只要设置了这个值，又省略了 `--image`，CLI 就在主机上启动引擎。换一台机器，连同策略一起拷走的 `config.json` 只带走了项目这一层。

这套系列以 Praying 维护的本地版为准，源码固定在 `dev` 的 `3654059`。这条分支移除了 QuantConnect 登录和云端项目同步，随后加入原生执行。想在自己机器上复现，先确认用的是同一份 CLI。[源码快照](https://github.com/Praying/lean-cli/tree/365405997a2ceb08a71382265beba6a85a9f78e9) · [本地化改动](https://github.com/Praying/lean-cli/commit/8be9aa5) · [原生执行改动](https://github.com/Praying/lean-cli/commit/365405997a2ceb08a71382265beba6a85a9f78e9)

## 一条命令，两个进程

LEAN 是事件驱动的交易引擎。它读取历史行情，推进模拟时钟，把同一时刻的数据交给策略，再按成交模型处理订单。写在 Python 里的 `on_data`，由引擎在合适的时刻调用。

LEAN CLI 是外面那层 Python 程序。它认识终端参数、工作区和项目目录，负责把这些信息整理成引擎能读取的配置，准备依赖和输出位置，最后启动运行时。

[![终端命令和工作区配置汇入回测命令，NativeRunner 启动 LEAN，引擎从数据目录读取行情并写出结果。](/lean-cli/workspace.svg)](/lean-cli/workspace.svg)

一次原生 Python 回测里，先启动的 Python 执行 CLI。随后 `dotnet` 加载 Launcher，后者通过 Python.NET 运行策略。两个 Python 环境各有一套依赖。终端能执行 `lean --help`，只说明第一套环境可以工作。要确认第二套，就得让引擎真正读到一个行情切片。

## 从源码装起

以下命令按配套引擎验证过的 Linux x86-64 环境编写。准备 Git、.NET 10 SDK、uv 和常用 Linux 构建工具。首次安装和恢复依赖需要联网。原生策略拥有启动者的系统权限，请选用可信的项目和依赖。[引擎构建说明](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Local/README.md)

在一个新的源码目录下并排放置 CLI、引擎和六个券商插件。即使本次只读本地 SPY 数据，配套构建脚本仍会编译这些插件。目录名的大小写也参与路径解析。

```bash
mkdir lean-lab && cd lean-lab
for repo in lean-cli Lean Lean.Brokerages.{Binance,ByBit,Coinbase,dYdX,Kraken,OANDA}
do
  git clone -b dev "https://github.com/Praying/$repo.git"
done

git -C lean-cli checkout --detach 365405997a2ceb08a71382265beba6a85a9f78e9
dotnet --version
uv tool install --python 3.12 -e ./lean-cli
./Lean/Local/build.sh
lean config set lean-root "$(realpath Lean)"
lean config get lean-root
```

上面用到了 Bash 的花括号展开。`uv tool install` 把 `lean` 安装到工具目录，若当前终端找不到它，按 uv 的提示将工具目录加入 `PATH`。`-e` 表示直接使用这份源码，移动目录会影响入口。要复现实验，另外记录引擎和各插件的 `git rev-parse HEAD`，它们都有各自的版本。

构建完成后，可以先做两项检查。第一行确认 .NET 入口存在，第二行确认引擎侧的解释器可以执行。

```bash
test -f Lean/Launcher/bin/Release/QuantConnect.Lean.Launcher.dll
Lean/Local/.venv/bin/python --version
```

## 工作区从哪里来

在 `lean-lab` 下面单独开一个空目录。后文各篇的命令默认都在这个目录运行。

```bash
mkdir work && cd work
lean init --language python
lean project-create Harbor --language python
ls data/equity/usa/minute/spy/20131007_trade.zip
```

`init` 先检查 `data/` 和 `lean.json` 是否已经存在，发现任意一个就停止，以免覆盖。若目录内只有其他文件，则询问是否继续。设置了 `lean-root` 时，命令复制引擎仓库里的 `Data`，清理 `Launcher/config.json`，把数据路径改为 `data`，再将配置位置记入缓存。以后更新源码目录里的数据，工作区里的副本仍保留初始化时的内容。[init.py](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/init.py)

省略 `lean-root` 会改变两个独立步骤。初始化会从 GitHub 下载 QuantConnect/Lean 的 `master.zip` 取样例，之后的回测默认寻找本机的 `lean-local:dev` 镜像。前一步成功，后一项仍需单独准备。

第二条 `lean` 命令把 `main.py`、研究笔记本和项目配置写进 `Harbor/`。显式写两次语言选项有个缘由。`init` 只在用户还没有默认语言时设置它，`project-create` 的选项决定这一次生成什么。[项目模板](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/create_project.py)

## 只观察第一根分钟线

保留模板使用的 SPY 和 2013 年 10 月 7 日至 11 日，把 `Harbor/main.py` 的内容替换为下面这段。策略在第一根有效的 SPY 分钟线上记录时间、收盘价和目标仓位，再发出一次调仓请求。后面几篇都沿用它。

```python
from AlgorithmImports import *


class Harbor(QCAlgorithm):
    def initialize(self):
        self.set_start_date(2013, 10, 7)
        self.set_end_date(2013, 10, 11)
        self.set_cash(100000)
        self.spy = self.add_equity("SPY", Resolution.MINUTE).symbol
        self.weight = float(self.get_parameter("weight") or "0.50")
        self.label = self.get_parameter("label") or "default"
        self.sent = False

    def on_data(self, data: Slice):
        if self.sent or self.spy not in data.bars:
            return
        bar = data.bars[self.spy]
        self.log(f"FIRST {bar.end_time} close={bar.close} "
                 f"weight={self.weight} label={self.label}")
        self.sent = True
        self.set_holdings(self.spy, self.weight)
```

一个 `Slice` 可以装入不同标的、不同类型的数据。检查 `data.bars` 才能确认当前切片带有 SPY 的成交 K 线。`sent` 记录策略已发出请求，成交情况另查订单事件。如果直接拿它当成交标记，拒单也会被统计成一次成功交易。

```bash
out=Harbor/backtests/baseline
lean backtest Harbor --output "$out" --backtest-name baseline
cat "$out/config"
grep FIRST "$out/log.txt"
ls "$out"
```

日志应出现 `weight=0.5 label=default`。再对照目录中三个不同来源的文件。

- `config` 是 CLI 记录的本次运行元数据，里面的 `id` 对应完整结果文件的数字文件名。
- `code/main.py` 是 CLI 保存的项目源码快照。把它和现在的 `Harbor/main.py` 做一次 `diff`，就能判断策略是否改过。
- `<id>.json` 是引擎的完整结果。报告读取这份文件，成交问题还可对照订单事件和日志。

如果只有 `config`，先看终端里 Launcher 的退出信息。CLI 在启动引擎前就分配了 ID。若有完整结果却找不到 `FIRST`，沿着交易日期、行情目录、订阅分辨率和 `data.bars` 的条件逐项检查。

## 沿着 Harbor 继续读

1. 本篇建立工作区，用一根分钟线确认策略已收到数据。
2. 追到 Click 回调，观察两次配置合成。[命令行里的参数去了哪里](/posts/lean-cli-02-configuration/)
3. 对照路径、编译和进程生命周期。[原生进程与 Docker 的分岔口](/posts/lean-cli-03-runners/)
4. 追踪一次运行从工作区读写的内容。[行情、共享库与对象存储](/posts/lean-cli-04-data/)
5. 用同一份样本完成小规模参数实验。[从研究笔记到可复查的报告](/posts/lean-cli-05-experiments/)
6. 从终端界面跟到运行目录和命令回执。[一次模拟部署如何停下来](/posts/lean-cli-06-live/)
