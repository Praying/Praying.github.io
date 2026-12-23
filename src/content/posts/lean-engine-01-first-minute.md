---
title: 读懂 LEAN 引擎（一）第一笔成交差了一美分
date: 2026-12-23T05:28:00Z
---

开盘后的第一分钟，SPY 最后一笔成交报 167.44 美元。策略读到这个价格，立刻发出买入十股的市价单。回报上写着 167.45。多付的一美分从哪里来？

翻开同一分钟的报价，买方最高出价 167.44，卖方最低要价 167.45。成交记录告诉我们刚才有人以什么价格做成了交易，报价告诉我们此刻向对手方买入要付多少。LEAN 在这次回测里分别用两份数据回答了这两个问题。

这套文章沿着这一笔订单读 LEAN。它是一套事件驱动的交易引擎，策略作者描述需要哪些行情、收到行情后做什么，引擎掌管时间、数据、订单和账户。只要知道谁在什么时候改了哪一份状态，就能从那一美分一直算到收盘净值。

源码固定在 Praying 维护的 `dev` 分支，写作时的提交为 `be0d2527a`。八篇里的源码链接都指向同一份快照。这个版本把本地运行所需的改动集中在一次提交，包含本地构建脚本、默认 API 连接和报告生成。数据订阅、算法循环和成交模型则可沿着原有的引擎代码往下读。[源码快照](https://github.com/Praying/Lean/tree/be0d2527a152b32adefd85c6333554c025d19248) · [分支改动](https://github.com/Praying/Lean/commit/be0d2527a152b32adefd85c6333554c025d19248)

## 从一笔交易看引擎

把交易日缩短成一个动作，留下四处可以观察的地方。

- 在 `Initialize` 设置交易日期、资金和订阅。引擎据此准备行情。
- 在 `OnData` 读取同一时刻的行情集合 `Slice`。策略在这里做决定。
- 在 `OnOrderEvent` 观察订单状态。一次请求可能收到多次通知，成交时还能读到更新后的持仓。
- 在 `OnEndOfAlgorithm` 读取最后的账户价值，再拿它与磁盘上的结果核对。

[![本地行情送入算法回调，交易组件撮合订单并更新账户，结果处理器写出日志和回测文件。](/lean-engine/first-minute.svg)](/lean-engine/first-minute.svg)

图中的交易组件在回测里由软件扮演券商。它接单，按当前数据和证券的成交规则模拟成交，把事件交回引擎。策略只需要向引擎提交请求。这层分工让同一套回调也能用于实时运行。要看两种运行方式的差别，可以一直跟到第八篇。

## 在空目录编译

下面的命令使用 Bash、Git 和 .NET 10 SDK。我在 macOS 上用 SDK 10.0.405 跑了这组 C# 实验。第一次构建会从 NuGet 恢复依赖，行情使用仓库自带的美国股票样本。选用 C# 可以从一个独立的算法程序集直接进 Launcher，调试时沿着同一门语言读到撮合代码。

```bash
mkdir lean-lab
cd lean-lab
git clone --branch dev https://github.com/Praying/Lean.git
git -C Lean checkout --detach be0d2527a152b32adefd85c6333554c025d19248
dotnet --version
dotnet build Lean/Launcher -c Release --nologo
mkdir FirstMinute
```

`lean-lab` 是后文的实验目录。把下面的项目文件保存为 `FirstMinute/FirstMinute.csproj`。其中的 `Import` 会引入刚才生成的 Launcher 目录下的 DLL。这样编译策略和运行策略用的是同一组类型定义。[算法引用规则](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Local/Algorithm.targets#L1-L7) · [Launcher 项目](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Launcher/QuantConnect.Lean.Launcher.csproj#L1-L38)

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
  </PropertyGroup>
  <Import Project="../Lean/Local/Algorithm.targets" />
</Project>
```

这次只构建了回测需要的入口。若要同时打包分支配套的六个券商插件、Python 环境和报告工具，仓库另有 `Local/build.sh`，它会引用与 Lean 并排检出的插件仓库。[完整构建说明](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Local/README.md) · [构建脚本](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Local/build.sh#L1-L17)

## 让策略只发一次请求

把下面的代码保存为 `FirstMinute/Main.cs`。SPY 是一只跟踪标普 500 指数的交易所交易基金。交易区间的起止日期都设为 2013 年 10 月 7 日，使用纽约时间、常规交易时段和原始价格。选用 `Raw` 便于逐行核对当天的行情文件。

```csharp
using QuantConnect;
using QuantConnect.Algorithm;
using QuantConnect.Data;
using QuantConnect.Orders;

public class FirstMinute : QCAlgorithm
{
    private Symbol _spy;
    private bool _sent;

    public override void Initialize()
    {
        SetStartDate(2013, 10, 7);
        SetEndDate(2013, 10, 7);
        SetCash(100000);
        _spy = AddEquity("SPY", Resolution.Minute,
            dataNormalizationMode: DataNormalizationMode.Raw).Symbol;
    }

    public override void OnData(Slice slice)
    {
        if (_sent || !slice.Bars.TryGetValue(_spy, out var bar)) return;
        _sent = true;
        Log($"BAR {bar.Time:HH:mm}-{bar.EndTime:HH:mm} close={bar.Close}");
        var ticket = MarketOrder(_spy, 10);
        Log($"TICKET {ticket.OrderId} {ticket.Status}");
    }

    public override void OnOrderEvent(OrderEvent e)
    {
        Log($"EVENT {e.OrderId} {e.Status} {e.FillQuantity}@{e.FillPrice}");
        if (e.Status == OrderStatus.Filled)
            Log($"BOOK cash={Portfolio.Cash} qty={Portfolio[_spy].Quantity}");
    }

    public override void OnEndOfAlgorithm()
    {
        Log($"END mark={Securities[_spy].Price} equity={Portfolio.TotalPortfolioValue}");
    }
}
```

这里有两处刻意的选择。策略只在 `Bars` 中找到 SPY 时行动，因为一次回调也可能只带来报价或其他证券的数据。`_sent` 则记录「已经尝试下单」，在调用 `MarketOrder` 之前就置为真。即使这笔订单被拒，下一分钟也会跳过它。若用 `Portfolio.Invested` 判断，零持仓既可能表示尚未发单，也可能表示上次下单失败。第五篇会用一笔超出购买力的订单观察区别。

## 保留每次实验的结果

在 `lean-lab` 下保存 `run.sh`。首个参数是相对于实验目录的输出目录名，后续参数传给 Launcher。把工作目录切到编译产物所在位置，可以直接读取随程序集复制的 `config.json`。策略和数据路径都在切目录前确定。

```bash
#!/usr/bin/env bash
set -eu
root="$PWD"
dotnet build FirstMinute -c Release --nologo
mkdir -p "$root/$1"
cd Lean/Launcher/bin/Release
dotnet QuantConnect.Lean.Launcher.dll \
  --close-automatically true \
  --environment backtesting \
  --algorithm-type-name FirstMinute \
  --algorithm-location "$root/FirstMinute/bin/Release/net10.0/FirstMinute.dll" \
  --data-folder "$root/Lean/Data" \
  --algorithm-id spy \
  --results-destination-folder "$root/$1" "${@:2}"
```

```bash
cp FirstMinute/Main.cs original.cs
bash run.sh baseline
cat baseline/spy-log.txt
```

后续每组实验都从这份底稿开始，在 `lean-lab` 运行 `cp original.cs FirstMinute/Main.cs` 即可恢复。每次给 `run.sh` 一个新目录名，作业 ID 固定为 `spy`，便于并排比较各目录下的同名文件。

## 读日志的顺序

这次运行摘出六行，省去了日期和进程自己的日志前缀。

```text
09:31:00 BAR 09:30-09:31 close=167.4400
09:31:00 EVENT 1 Submitted 0@0
09:31:00 EVENT 1 Filled 10@167.45
09:31:00 BOOK cash=98324.50 qty=10
09:31:00 TICKET 1 Filled
16:00:00 END mark=167.4200 equity=99998.7000
```

第一行左边的 09:31 是算法当前时间。右边的 09:30 和 09:31 分别是这根 K 线的开始和结束时间。策略在这一分钟结束后才拿到完整的开、高、低、收。行情文件里还有盘前记录，默认订阅只保留常规交易时段的数据。

中间四行都指向订单 1。`Submitted` 表示已提交，本次成交量为零。`Filled` 带回十股和成交价。日志里先出现成交回调，才出现紧接着下单语句写的 `TICKET`。在这条同步回测路径上，函数返回前，持仓已经发生了变化。

最后一行可以先用纸笔验算。十股花掉 1674.50 美元，另付手续费 1 美元，账户剩下 98324.50 美元现金。十股按收盘价计值 1674.20 美元，两者相加正好是 99998.70 美元。打开 `baseline/spy-summary.json`，找到 `End Equity` 就能对上。同一份摘要里的 `Net Profit` 却写着 `0%`。第七篇会从统计代码中找出这个零的来历。

如果连第一行都没出现，先在终端找 `JobQueue.NextJob` 打印的 DLL 路径，再找 `Begin DataStream` 后面的起止日期。最后检查 `Lean/Data/equity/usa/minute/spy` 下当天的 `trade` 和 `quote` 两份 ZIP。三处分别对应加载哪份代码、回放哪段时间、能拿到什么数据。

## 系列阅读

- 一 · 动手跑一次回测（本篇）
- [二 · 配置与启动](/posts/lean-engine-02-launcher/)
- [三 · 订阅与切片](/posts/lean-engine-03-slice/)
- [四 · 时钟与指标](/posts/lean-engine-04-clock/)
- [五 · 订单与撮合](/posts/lean-engine-05-orders/)
- [六 · 持仓与现金](/posts/lean-engine-06-portfolio/)
- [七 · 统计与报告](/posts/lean-engine-07-results/)
- [八 · 实时模式与模拟券商](/posts/lean-engine-08-paper/)
