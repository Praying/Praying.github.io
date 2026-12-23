---
title: 读懂 LEAN 引擎（三）一根分钟线怎样进入 Slice
date: 2026-12-23T05:26:00Z
---

打开 SPY 的行情压缩包，第一行的时间字段是 `14400000`。换算成当地时间，才凌晨四点。回测打印出的第一根分钟线却从九点半开始，策略在九点三十一分读到它。哪一步决定了取哪一行，哪一步又决定了何时交付？

先在第一篇的 `lean-lab` 里找出当天的原始记录。下面的命令用到 `unzip`，筛选从当天零点算起第 34200000 毫秒开始的那一分钟。

```bash
bars=Lean/Data/equity/usa/minute/spy
unzip -p "$bars/20131007_trade.zip" | grep '^34200000,'
unzip -p "$bars/20131007_quote.zip" | grep '^34200000,'
```

```text
34200000,1674300,1675200,1674100,1674400,816453
34200000,1674100,1675200,1674100,1674400,4400,1674100,1675300,1674100,1674500,1400
```

第一行按「时间、开、高、低、收、成交量」排列。美股样本用整数保存价格，解析时乘以万分之一，所以这一分钟从 167.43 开始，最高 167.52，最低 167.41，收于 167.44，成交 816453 股。第二行按买方、卖方各放一组开高低收和数量，最后的买价为 167.44，卖价为 167.45。报价数量与一分钟内累计成交的股数各有含义。[价格缩放](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Data/Market/TradeBar.cs#L32-L40) · [成交解析](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Data/Market/TradeBar.cs#L668-L730) · [报价解析](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Data/Market/QuoteBar.cs#L529-L574)

## 一次订阅为何读两份文件

从 `AddEquity` 往下跟，会遇到三个分别回答「谁」「读什么」「现在怎样」的对象。

`Symbol` 标识证券。创建时引擎会核对缓存中的代码所属市场和证券类型，必要时创建新标识。`Value` 是可读的代码，比较两个普通 Symbol 时用的是 `ID`。策略保存 `AddEquity` 返回的 `Symbol`，以后就能用同一个键查行情、持仓和订单。[标识比较](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Symbol.cs#L699-L718) · [添加股票](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Algorithm/QCAlgorithm.cs#L2232-L2236)

`SubscriptionDataConfig` 描述一条数据流。同一只 SPY 可以有分钟成交、分钟报价，还能有内部基准所用的小时数据。配置里同时带有数据类型、分辨率、数据时区、交易所时区、是否填充和复权模式。`Raw` 保留当天的交易价格，文件中整数价格除以一万这一步仍然要做。[生成配置](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/DataFeeds/DataManager.cs#L610-L645) · [配置字段](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/DataFeeds/DataManager.cs#L699-L741)

`Security` 则持有变化中的证券状态。`AddSecurity<T>` 把标识和一组配置交给证券服务，再把证券加入用户指定的证券池。手工写下的 `AddEquity` 也会经过证券池机制，因此引擎能把固定名单和动态选股都转成订阅请求。[泛型入口](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Algorithm/QCAlgorithm.cs#L3153-L3173) · [用户证券池](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Algorithm/QCAlgorithm.Universe.cs#L580-L635)

## 从磁盘到迭代器

`DataManager.AddSubscription` 会检查现有订阅，需要新流时才请数据源创建。`FileSystemDataFeed` 按请求创建读取器，把填充、交易时间过滤等操作包在迭代器外面。消费者只需不断取下一项，底层可以跨文件、跨交易日读取。[订阅管理](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/DataFeeds/DataManager.cs#L287-L351) · [文件流](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/DataFeeds/FileSystemDataFeed.cs#L95-L166) · [填充与过滤](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/DataFeeds/FileSystemDataFeed.cs#L227-L253)

`TradeBar.GetSource` 根据数据目录、证券、日期、分辨率和数据种类拼出 ZIP 路径。文件里覆盖了盘前时段，本例沿用 `extendedMarketHours=false`，交易时段过滤器会跳过凌晨四点的记录。开盘第一分钟的 `Time` 是 09:30，`Period` 是一分钟，`EndTime` 由两者相加得到。[定位文件](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Data/Market/TradeBar.cs#L813-L827) · [结束时刻](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Data/Market/TradeBar.cs#L109-L113)

[![同一只 SPY 的成交和报价按结束时间对齐，切片将两种数据分开放入 Bars 和 QuoteBars。](/lean-engine/slice.svg)](/lean-engine/slice.svg)

## 用哪只钟合并

设想成交迭代器下一项结束于 09:31，报价迭代器下一项已经到了 09:32。如果各取一条凑成一组，第一分钟的策略就看到了第二分钟的卖价。LEAN 给每条订阅数据附上一个可交付的 UTC 时刻 `EmitTimeUtc`。本例从数据结束时间换算得到，纽约当天用夏令时，09:31 对应 13:31 UTC。[生成交付时间](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/DataFeeds/SubscriptionData.cs#L65-L79)

回测同步器会观察各条流当前项的交付时间，取其中最早的，且保证时钟只向前推进。这个界限在源码里叫 `frontier`。`SubscriptionSynchronizer` 收集所有交付时刻小于等于界限的数据，遇到更晚的记录就把它留在迭代器上，等下一轮。在刚才的假设里，09:32 的报价会留下来。实际样本里两条记录同时到达，所以能在 09:31 凑齐。[选择前沿](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/DataFeeds/SubscriptionFrontierTimeProvider.cs#L57-L96) · [收集数据](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/DataFeeds/SubscriptionSynchronizer.cs#L101-L170)

遇到选股数据时，同步器还会在当前时刻应用选股结果，处理新增订阅和待加入的内部数据，再构造时间片。因而一轮引擎工作可以包括证券名单的改变，甚至只推进一下时间。[选股与时间片](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/DataFeeds/SubscriptionSynchronizer.cs#L229-L265)

## 切片里能找回什么

`TimeSliceFactory` 同时准备两种视图。引擎拿到的 `TimeSlice` 包含更新证券、合并器和证券池所需的信息。用户得到 `Slice`，其中的 `Bars` 和 `QuoteBars` 分别按 Symbol 索引。内部订阅可以服务于引擎，用户字典只暴露相应的可见数据。[分发数据](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/DataFeeds/TimeSliceFactory.cs#L181-L241) · [两个对象的构造](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/DataFeeds/TimeSliceFactory.cs#L376-L391)

同一个 Symbol 的两根成交线若恰好同时结束，例如分钟线和小时线，`Bars` 只有一个位置。工厂会在已有记录周期较长时用短周期替换它。想稳定观察不同周期，可以订阅较细的数据，再主动合并出长周期，下一篇就这样做。

恢复第一篇的 `original.cs` 到 `FirstMinute/Main.cs`，在 `OnData` 找到 `bar` 之后、设置 `_sent` 之前加三行。

```csharp
        if (slice.QuoteBars.TryGetValue(_spy, out var quote))
            Log($"QUOTE bid={quote.Bid?.Close} ask={quote.Ask?.Close}");
        Log($"TIME {Time:HH:mm} UTC={UtcTime:HH:mm} ff={bar.IsFillForward}");
```

```bash
bash run.sh quote
```

```text
QUOTE bid=167.4400 ask=167.4500
TIME 09:31 UTC=13:31 ff=False
```

`ff` 来自 `IsFillForward`。开启填充时，允许交易的时段内若缺少新记录，填充器有机会克隆前一条数据并推进时间。统计实际到达的成交线时，应先确认 `Bars` 里存在对应标的，再检查这条记录的填充标记。若研究对象是没有成交的间隔，也可以在 `AddEquity` 中显式传 `fillForward: false`，同时保留报价和其他证券独立到达的可能。[填充条件](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/DataFeeds/Enumerators/FillForwardEnumerator.cs#L435-L462)

[系列入口](/posts/lean-engine-01-first-minute/)　·　[二 · 配置与启动](/posts/lean-engine-02-launcher/)　·　[四 · 时钟与指标](/posts/lean-engine-04-clock/)
