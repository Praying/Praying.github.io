---
title: 读懂 LEAN 引擎（八）把模拟时钟换成墙上时钟
date: 2026-12-23T05:21:00Z
---

把配置里的 `environment` 从 `backtesting` 改为 `live-paper`，启动日志里同时出现了 `LiveTradingDataFeed` 和 `BacktestingTransactionHandler`。前一个名字说行情按实时时钟到达，后一个名字说交易沿用模拟撮合。它们怎么会出现在同一份作业里？

第二篇的组件装配给出了一条线索。`live-mode` 影响作业类型和时钟，`data-queue-handler` 决定从哪里接收实时市场数据，`live-mode-brokerage` 决定谁接收订单。选中的环境把这些配置组合在一起。分开读各项，就能看懂 Paper 模式验证了哪一段流程。[环境定义](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Launcher/config.json#L369-L394) · [实时作业](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Queues/JobQueue.cs#L153-L188)

[![实时引擎独立选择时间、行情和交易组件，模拟券商复用回测撮合，默认行情队列只提供占位实现。](/lean-engine/paper.svg)](/lean-engine/paper.svg)

## 做一次能自己停下来的实验

这次只验证实时引擎的启动、预热结束回调和退出。使用第一篇同一份源码里原样的 `live-paper` 配置，其中券商为 `PaperBrokerage`，交易处理器为 `BacktestingTransactionHandler`。把 `FirstMinute/Main.cs` 整份替换为下面的代码。保留原来的类型名，便于沿用项目文件。

```csharp
using QuantConnect.Algorithm;

public class FirstMinute : QCAlgorithm
{
    public override void Initialize()
    {
        SetCash(100000);
        SetBenchmark(_ => 1m);
        Log($"PAPER INIT live={LiveMode}");
    }

    public override void OnWarmupFinished()
    {
        Log($"PAPER READY orders={Transactions.OrdersCount}");
        Quit("Probe complete");
    }

    public override void OnEndOfAlgorithm()
    {
        Log("PAPER END");
    }
}
```

`SetBenchmark(_ => 1m)` 给出固定基准，省去基准证券的行情需求。这里用 `OnWarmupFinished` 作为退出点，因为它描述算法的生命周期。即便没有用户行情订阅，也可以观察到这次回调。若把退出语句写在 `OnData`，还需要有可见数据触发它。[预热结束通知](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/AlgorithmManager.cs#L173-L191) · [触发检查](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/AlgorithmManager.cs#L244-L255)

在 `lean-lab` 运行以下命令。把工作目录变化限制在子 Shell 里，`paper` 目录单独存放此次输出。

```bash
(
  set -e
  root="$PWD"
  dotnet build FirstMinute -c Release --nologo
  mkdir -p "$root/paper"
  cd Lean/Launcher/bin/Release
  dotnet QuantConnect.Lean.Launcher.dll \
    --close-automatically true \
    --environment live-paper \
    --algorithm-type-name FirstMinute \
    --algorithm-location "$root/FirstMinute/bin/Release/net10.0/FirstMinute.dll" \
    --data-folder "$root/Lean/Data" \
    --algorithm-id probe \
    --results-destination-folder "$root/paper"
)
cat paper/probe-log.txt
```

这次日志里可以找出三个标记。

```text
PAPER INIT live=True
PAPER READY orders=0
PAPER END
```

`Quit` 把算法状态设为 `Stopped`。在这次运行里，管理器下一轮检查状态时打印了带 `ERROR` 前缀的 `Algorithm state changed to Stopped`，随后调用结束回调并完成收尾。要判断一次退出是否来自这段代码，可以在 `probe-log.txt` 同时找 `Quit(): Probe complete` 和 `PAPER END`，在 `log.txt` 看组件退出记录。[主动停止](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Algorithm/QCAlgorithm.cs#L3102-L3106) · [循环退出条件](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/AlgorithmManager.cs#L191-L203) · [结束回调与状态](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/AlgorithmManager.cs#L613-L660)

## 真实时间怎样传进循环

在第三篇，前沿时间来自历史数据迭代器下一条记录的结束时刻。周五收盘和周一开盘之间隔了一个周末，进程可以很快把这段时间走完。到了实时模式，`Engine.Run` 选择 `LiveSynchronizer`，实时阶段的时间由 `RealTimeProvider` 提供。同步器等待数据到达信号，协调时间推进和数据派发。时间前进时，能否触发用户的 `OnData` 还取决于切片里是否有可见数据。[选择同步器](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/Engine.cs#L110-L119) · [等待与交付](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/DataFeeds/LiveSynchronizer.cs#L85-L180) · [实时时间源](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/DataFeeds/LiveSynchronizer.cs#L200-L218)

第四篇中定时事件和均线的先后顺序，也带着回测环境这个前提。实时调度器在预热阶段沿用回测调度，预热结束后会启动后台线程，按实时时钟检查到期事件。设想在 09:32 刚好有一根分钟线经过网络送达，时钟走到这一秒和数据处理完成是两件独立的事。若决策要求使用刚收齐的 K 线，合并回调提供了明确的数据边界。若定时任务要读共享状态，还需要处理并发访问。[实时调度线程](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/RealTime/LiveTradingRealTimeHandler.cs#L97-L155)

## 行情从哪里来

启动时的 `LiveTradingDataFeed` 负责组织实时订阅，真正提供普通市场数据的是数据队列处理器。跟到本分支默认 `live-paper` 指向的 `LiveDataQueue`，会看到 `IsConnected` 固定返回 `false`，`Subscribe` 和 `Unsubscribe` 抛出 `NotImplementedException`。这就是实验只登记固定基准的原因。直接把第一篇的 SPY 订阅搬进来，还需要能供应美股行情的队列实现。[订阅入口](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/DataFeeds/LiveTradingDataFeed.cs#L207-L260) · [默认队列实现](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/DataFeeds/Queues/DataQueue.cs#L27-L63)

`dev` 另有一条装配外部插件的构建路径。`Local/Brokerages.targets` 把并排检出的券商项目引用接到本地引擎上，`Local/BrokerageSmoke.py` 通过 `Composer` 枚举行情处理器、加载券商工厂的引用程序集并检查下载器类型。这个测试回答插件及其依赖能否加载。接着要验证行情链路，可以单独记录订阅标的、首条数据的结束时间和到达时间。[本地项目引用](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Local/Brokerages.targets#L1-L30) · [离线插件检查](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Local/BrokerageSmoke.py#L1-L30)

## 券商接管的是账户

`BrokerageSetupHandler` 根据实时作业的券商名称找到工厂，创建券商，建立连接。接着设置默认交易模型和参数，调用策略初始化。对接外部券商时，这个版本会在初始化后清空本地现金簿里的金额，再从券商读取余额、未完成订单和持仓。`PaperBrokerage` 有专门的现金处理分支，可以利用作业配置和模拟账户的现金簿。[创建券商](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/Setup/BrokerageSetupHandler.cs#L120-L139) · [初始化和同步](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/Setup/BrokerageSetupHandler.cs#L191-L331) · [恢复订单与持仓](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/Setup/BrokerageSetupHandler.cs#L404-L440)

`PaperBrokerage` 继承 `BacktestingBrokerage`，重写了现金和持仓读取，扫描时处理分红，再调用基类 `Scan`。回测交易处理器也会根据实时模式与并发设置选择处理路径。这解释了开头那一对看似矛盾的类型名。[模拟券商](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Brokerages/Paper/PaperBrokerage.cs#L29-L98) · [处理方式](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/TransactionHandlers/BacktestingTransactionHandler.cs#L48-L82)

再看第一篇那一美分。在历史实验里，我们能从同一分钟的两份 ZIP 找回成交价和卖价，在票据里核对成交，再把十股与现金加回收盘净值。换到实时环境，要把同一笔账讲清楚，还得记下报价何时到达、订单交给了谁、成交事件由谁发回。到这里，启动日志里的每一个处理器名字，都能对应到那笔账的一段来历。

[系列入口](/posts/lean-engine-01-first-minute/)　·　[七 · 统计与报告](/posts/lean-engine-07-results/)
