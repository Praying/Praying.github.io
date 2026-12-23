---
title: 读懂 LEAN 引擎（二）谁调用了 Initialize
date: 2026-12-23T05:27:00Z
---

在 `FirstMinute` 上设两个断点，一个放在构造函数，一个放在 `Initialize` 的第一行。中间隔着一段很长的引擎代码。等第二个断点命中时，`AddEquity` 已经能找到市场日历，`GetParameter` 也能读到启动参数。是谁在这段空隙里准备了它们？

沿用第一篇的实验目录。在 `FirstMinute/Main.cs` 中，把发单那一行替换成下面这行，参数缺省时仍买十股。

```csharp
var ticket = MarketOrder(_spy, GetParameter("size", 10));
```

```bash
bash run.sh param --parameters size:3
cat param/spy-log.txt
```

这次 `Filled` 旁边出现了 `3@167.45`，收盘净值为 99998.91。沿着这个 3 的去向，可以把启动过程拆开看。

## 从字符串到作业

入口在 `Launcher/Program.cs`。`Main` 先让参数解析器处理命令行。这里直接调用 Launcher，`--parameters` 属于多值选项，解析器先按逗号分组，再按冒号拆成键和值，所以多个简单参数可以写成 `size:3,label:trial`。这一层得到的值仍是字符串。[入口](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Launcher/Program.cs#L47-L75) · [参数定义](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Configuration/LeanArgumentParser.cs#L141-L155) · [拆分规则](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Configuration/ApplicationParser.cs#L55-L80)

`Config` 先读配置文件，再将参数合并到根对象。读取具体键时还有一次选择。假设当前 `environment` 是 `backtesting`，读取 `transaction-handler` 时，程序先取根值，再去选中的环境里找同名键。找到就更新候选值，还可以沿着嵌套环境继续找。调试某个配置为什么生效，要同时看命令行合并和取值时选中的环境。[合并](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Configuration/Config.cs#L57-L71) · [递归取值](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Configuration/Config.cs#L417-L447)

例如，实验使用的 `data-folder` 由脚本传入，默认回测环境没有为它另设值。`transaction-handler` 则由该环境指定为 `BacktestingTransactionHandler`。想确认最终选中了谁，可以在第一篇的 `baseline/log.txt` 里搜索 `DataFeed` 或 `Setup` 看实际类型。[环境配置](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Launcher/config.json#L367-L394)

[![Launcher 合并配置，系统组件提供作业，算法组件负责装配，Engine 交给 AlgorithmManager 推进时间。](/lean-engine/launcher.svg)](/lean-engine/launcher.svg)

`Initializer` 先组装系统级组件。这里有接收任务的 `JobQueue`、提供运行管理的 `LeanManager`、API 和消息通道。程序向队列索取一份作业，同时拿到策略程序集路径。在这个版本中，本地队列可以直接从配置和磁盘构造作业，单机运行也沿用这套接口。[初始化入口](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/Initializer.cs#L60-L79) · [系统组件](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/LeanEngineSystemHandlers.cs#L107-L114)

队列把参数读成字符串字典，连同算法字节、语言、ID、历史数据提供者和资源限制装进 `BacktestNodePacket`。`spy` 是我们指定的作业 ID，结果文件以它开头。`FirstMinute` 是算法类型名，加载器用它从候选算法中选出实例。`FirstMinute.dll` 则回答到哪个程序集里找。三个名字在简单项目中经常相同，排错时要分开看。[读取参数与限制](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Queues/JobQueue.cs#L125-L156) · [回测作业](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Queues/JobQueue.cs#L227-L261) · [加载器](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/Setup/BacktestingSetupHandler.cs#L97-L115)

## 组件在何处可以替换

拿到作业，程序再装配算法级组件。`LeanEngineAlgorithmHandlers` 读取各个处理器的类型名，交给 `Composer` 按接口寻找实现。把回测配置里的几项译成运行中的动作，接口的边界就清楚了。[组件装配](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/LeanEngineAlgorithmHandlers.cs#L235-L261)

- `ISetupHandler` 负责创建算法、创建券商对象、初始化账户和策略。回测使用 `BacktestingSetupHandler`。
- `IDataFeed` 按订阅供给行情。`FileSystemDataFeed` 组织文件读取和数据迭代，读取文件的服务还可以单独指定。
- `IRealTimeHandler` 管理定时任务。即便只回放历史，仍要有组件决定什么时候触发开盘前五分钟的回调。
- `ITransactionHandler` 接收订单请求和券商事件。`IResultHandler` 处理日志、图表和结果。订单进入前者，策略观察到的成交才有机会出现在后者记录的结果里。

接口还解释了本地版保留 `Api` 对象的原因。系统处理器仍通过接口调用它。这个分支在 `Globals.Reset` 中把用户 ID 置零、清空令牌和默认 API 地址。默认连接只在给定地址时设置客户端，缺少客户端的请求会返回失败。本地样本回测可以离线完成，策略自行访问的外部数据源仍由策略负责。[本地默认值](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Globals.cs#L82-L108) · [连接构造](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Api/ApiConnection.cs#L74-L106) · [请求分支](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Api/ApiConnection.cs#L259-L273)

## 构造完成以后

`Engine.Run` 先初始化结果处理器、选择同步器，再请求 Setup 实例化算法。此时进入第一个断点。回测 Setup 同时提供模拟券商 `BacktestingBrokerage`。这时还没有执行用户写的 `Initialize`。[创建实例](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/Engine.cs#L104-L150) · [创建券商](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/Setup/BacktestingSetupHandler.cs#L125-L129)

接着引擎把市场时段、证券属性、代码映射和账户现金簿交给 `SecurityService`，把它装进证券管理器。`DataManager` 接上订阅管理器和同步器。数据源要提前初始化，这样用户添加证券或证券池时，它就能接到相应的变更。历史数据提供者也在这个阶段接好，供初始化期间的历史查询使用。[装配证券和数据服务](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/Engine.cs#L155-L230)

现在轮到 `BacktestingSetupHandler.Setup`。它先调用 `SetParameters(job.Parameters)`，登记可用数据类型，接入定时调度，再调用用户的 `Initialize`。这便是第二个断点。等到 `OnData` 读 `GetParameter("size", 10)`，整数重载按参数名拿到字符串并转换，最后发出三股的订单。[调用顺序](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/Setup/BacktestingSetupHandler.cs#L168-L194) · [参数重载](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Algorithm/QCAlgorithm.cs#L890-L914)

还可以在 `PostInitialize` 前再停一次。作业如果携带起止日期，Setup 会在用户初始化之后应用它们，并处理样本外日期边界和作业资金。随后引擎调用 `SetLocked`，完成交易和调度组件的初始化，在运行时间限制内交给 `AlgorithmManager.Run`。此后在行情回调中重新 `SetCash` 会触发异常，买卖发生后的资金变化应从成交账本追踪。[作业覆盖](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/Setup/BacktestingSetupHandler.cs#L194-L227) · [锁定与启动](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/Engine.cs#L330-L367) · [现金设置条件](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Algorithm/QCAlgorithm.cs#L1699-L1709)

## 用日志定位失败阶段

若 `JobQueue.NextJob` 选中的 DLL 路径就有问题，先核对工作目录和编译输出。若日志进入了 `Setup`，随后出现 `Algorithm.Initialize() Error`，可以检查初始化中的证券、数据目录和参数。若已经出现 `Begin DataStream`，说明引擎进入时间循环，排查重点移到订阅和时间范围。

运行结束时，`Engine` 依次让交易、调度、行情和结果组件退出，移除订阅，等待后台工作收尾，再断开券商。最后 `Program.Exit` 确认作业并释放两组处理器。`Packet removed from queue` 表示作业已确认，判断运行结果还应看进程退出码和之前的异常记录。[关闭顺序](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/Engine.cs#L419-L461) · [进程退出](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Launcher/Program.cs#L116-L160)

[一 · 动手跑一次回测](/posts/lean-engine-01-first-minute/)　·　[三 · 订阅与切片](/posts/lean-engine-03-slice/)
