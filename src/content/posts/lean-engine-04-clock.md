---
title: 读懂 LEAN 引擎（四）同在九点三十二分，谁先读到新价格
date: 2026-12-23T05:25:00Z
---

有人打算在每天 09:32 读一次两分钟均线。开盘后刚好过了两分钟，两根收盘价都有了，均线也该准备好了。把这句话拆成两条日志，结果却有点意外。

```text
09:32:00 CLOCK price=167.3700 n=1
09:32:00 DATA n=2 ready=True value=167.4050
```

同一秒，定时回调能看到第二根分钟线的价格，均线采样数却还停在 1。等 `OnData` 开始，采样数才变成 2。两次读取之间，引擎做了什么？

## 把同一分钟放大

从第一篇的底稿恢复 `FirstMinute/Main.cs`，在类里加一个字段。

```csharp
    private QuantConnect.Indicators.SimpleMovingAverage _sma;
```

在 `Initialize` 中拿到 `_spy` 之后，订阅两期简单移动平均线，登记定时回调，再把分钟成交线合并成两分钟线。

```csharp
        _sma = SMA(_spy, 2, Resolution.Minute);
        Schedule.On(DateRules.EveryDay(_spy), TimeRules.At(9, 32),
            () => Log($"CLOCK price={Securities[_spy].Price} n={_sma.Samples}"));
        Consolidate(_spy, System.TimeSpan.FromMinutes(2),
            (QuantConnect.Data.Market.TradeBar b) =>
            {
                if (b.EndTime.Hour == 9 && b.EndTime.Minute == 32)
                    Log($"TWO {b.Time:HH:mm}-{b.EndTime:HH:mm} {b.Close}");
            });
```

在 `OnData` 的开头、`_sent` 判断之前打印均线状态。把日志放到判断后面，第二次回调就会提前返回。

```csharp
        if (Time.Hour == 9 && Time.Minute <= 32 && slice.Bars.ContainsKey(_spy))
            Log($"DATA n={_sma.Samples} ready={_sma.IsReady} value={_sma.Current.Value}");
```

执行 `bash run.sh clock`，从 `clock/spy-log.txt` 选出这三种日志。

```text
09:31:00 DATA n=1 ready=False value=167.4400
09:32:00 CLOCK price=167.3700 n=1
09:32:00 TWO 09:30-09:32 167.3700
09:32:00 DATA n=2 ready=True value=167.4050
```

这里有两种「二」。`SMA(_spy, 2, Resolution.Minute)` 每分钟取一个样本，计算最近两次输入的平均数。`Consolidate` 每两分钟输出一根 K 线，收盘价取区间最后一笔。于是均线等于 `(167.44 + 167.37) / 2`，而两分钟 K 线收于 167.37。第一分钟均线已有数值，`IsReady` 仍为假，判断窗口是否装满应读这个属性。[均线实现](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Indicators/SimpleMovingAverage.cs#L21-L75) · [成交线合并器](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Data/Consolidators/TradeBarConsolidator.cs)

[![算法管理器更新证券价格，触发同刻的定时任务，再送入合并器，最后调用 OnData。](/lean-engine/clock.svg)](/lean-engine/clock.svg)

## 一轮循环的两道时间边界

`AlgorithmManager.Run` 从同步器逐个取出 `TimeSlice`。取到 09:32 这一片，先检查运行状态和取消请求，再调用 `ScanPastEvents`，处理计划时间**严格早于**当前前沿的定时事件。例如在两根分钟线之间设了一个 09:31:30 的提醒，假设中间没有其他时间片，回放走到 09:32 时才有机会补执行。调度器会先把算法时钟调到提醒时刻。此时 09:32 这批行情仍在等着更新。[循环起点](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/AlgorithmManager.cs#L191-L244) · [补执行条件](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/RealTime/BacktestingRealTimeHandler.cs#L124-L147)

引擎还会检查已经跨过结束时刻的合并器，然后调用 `SetDateTime`。如果同步器送来的只是一个时间脉冲，循环检查预热进度后就转到下一轮。普通行情片则被设为 `CurrentSlice`，更新证券名单、价格缓存和换算汇率。这时 `Securities[_spy].Price` 已经是 167.37。[时间脉冲与状态更新](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/AlgorithmManager.cs#L237-L315)

随后交易处理器先处理一次同步事件，给已有订单按新行情成交的机会。接下来的 `realtime.SetTime` 处理到期时间**小于等于**当前前沿的事件。前面已经扫过更早的那些，恰好 09:32 的任务便落在这里。这是日志中 `CLOCK` 所处的位置。[交易与调度](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/AlgorithmManager.cs#L341-L355) · [同刻触发条件](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/RealTime/BacktestingRealTimeHandler.cs#L99-L121)

## 指标跟谁走

价格更新与指标更新分两处执行。`SMA` 工厂创建均线，并把它接到订阅上。注册指标时，引擎给合并器的 `DataConsolidated` 事件加了回调。每有一条输出，回调取出输入值和结束时间，构造指标数据点，再调用 `indicator.Update`。[创建均线](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Algorithm/QCAlgorithm.Indicators.cs#L2254-L2261) · [注册更新回调](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Algorithm/QCAlgorithm.Indicators.cs#L3324-L3337)

处理完这一轮的证券变化通知、分红和拆股后，管理器才遍历当前片的合并器更新列表。它把数据逐条传给 `Update`，随后用交易所本地时间调用 `Scan`。两分钟线在这里发出 `TWO`，自动均线也在这一阶段收到新样本。实验只依赖这一阶段相对定时任务和 `OnData` 的位置，两个独立合并器之间的调用次序可以留给引擎安排。[合并阶段](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/AlgorithmManager.cs#L425-L484)

如果交易条件依赖刚刚完成的两分钟 K 线，可以直接在对应的合并回调里判断。如果依赖本轮已经更新的多个自动指标，可以在 `OnData` 检查它们的 `IsReady` 和最近更新时间。手工调用一次已自动注册的均线的 `Update` 会让同一份样本有机会再进入窗口一次。

## 进入 OnData 以后

管理器检查 `Slice.HasData` 后调用普通的 `OnData`，随后调用 `OnFrameworkData`。后者还有证券池刷新和维护预测有效期的工作，`HasData` 为假时会在执行 Alpha 之前返回。接下来管理器再次处理交易事件，交给结果组件采样。[用户入口与第二次交易处理](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/AlgorithmManager.cs#L579-L605) · [框架入口](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Algorithm/QCAlgorithm.Framework.cs#L106-L165)

这条调用链也能容纳 Algorithm Framework 写法。比如 Alpha 发出一条「SPY 看涨、有效期一小时」的 `Insight`，组合构建模型据此计算目标持股，风险模型给出需要覆盖的目标，执行模型根据当前持仓和目标之间的差额决定如何发单。代码把风险调整目标排在原始目标之前，按 Symbol 去重，再交给 `Execution.Execute`。在 `OnData` 里也直接发单的策略，需要把这条独立的下单路径计入仓位推演。[目标合并与执行](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Algorithm/QCAlgorithm.Framework.cs#L176-L244)

## 给均线一段过去

在这次实验的 `Initialize` 中，创建均线前加上 `SetWarmUp(2, Resolution.Minute);`。再在 `OnData` 发单判断前加 `if (IsWarmingUp) return;`，执行 `bash run.sh warm`。此时开盘第一分钟日志中的 `ready` 已经变成 `True`。如果想亲眼看到提前送来的数据，可以在返回之前记录 `Time` 和 `_sma.Samples`。

预热逻辑根据订阅、交易日历和分辨率回推起点，回放这段时间，让同一套指标和合并器积累状态。周一开盘前的两个交易分钟可能落在上周五。请求的预热长度用来计算时间区间，实际指标是否就绪还取决于样本覆盖和它接收数据的频率。引擎会在订单预检阶段拒绝预热期的下单请求。[回推预热起点](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Algorithm/QCAlgorithm.History.cs#L175-L225) · [预热与常规数据衔接](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/DataFeeds/FileSystemDataFeed.cs#L115-L164) · [订单预检](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Algorithm/QCAlgorithm.Trading.cs#L842-L850)

[系列入口](/posts/lean-engine-01-first-minute/)　·　[三 · 订阅与切片](/posts/lean-engine-03-slice/)　·　[五 · 订单与撮合](/posts/lean-engine-05-orders/)
