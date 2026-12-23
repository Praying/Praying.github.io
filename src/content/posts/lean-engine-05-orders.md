---
title: 读懂 LEAN 引擎（五）市价单和限价单各在哪一刻成交
date: 2026-12-23T05:24:00Z
---

在 09:31 提交一笔限价 167.42 美元的买单。刚刚结束的那一分钟，最低成交价是 167.41。按价格看，有人愿意更便宜地卖出，按时间看，那次成交发生时，我们还没有下单。回测该拿哪一根线判断？

恢复第一篇的策略，把 `var ticket = MarketOrder(_spy, 10);` 换成下面这一行。

```csharp
var ticket = LimitOrder(_spy, 10, 167.42m);
```

执行 `bash run.sh limit`，取出 `limit/spy-log.txt` 里与订单有关的三行。

```text
09:31:00 EVENT 1 Submitted 0@0
09:31:00 TICKET 1 Submitted
09:32:00 EVENT 1 Filled 10@167.42
```

把它与第一篇的市价单日志放在一起。市价单返回时已经成交，这笔限价单返回时还在等待。两笔订单经过相同的提交入口，分歧出现在模拟券商扫描待处理订单的时候。

## 请求、委托和回报

`MarketOrder` 调用工厂创建 `SubmitOrderRequest`，记下标的、数量、订单类型等参数。普通单进入 `SubmitOrder`，先执行 `PrepareRequest`。这一步可以根据时段转换订单类型，还会做预检。若预检失败，方法直接返回携带失败响应的票据。若预检通过，`Transactions.AddOrder` 才接手。[市价单入口](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Algorithm/QCAlgorithm.Trading.cs#L211-L244) · [普通请求路径](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Algorithm/QCAlgorithm.Trading.ContingentOrders.cs#L136-L155) · [请求准备](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Algorithm/QCAlgorithm.Trading.ContingentOrders.cs#L249-L279)

接下来 `SecurityTransactionManager` 给提交请求分配订单 ID，交给交易处理器。处理器创建的 `Order` 表示这笔委托，同时给策略一个 `OrderTicket`，作为查询和操作委托的入口。票据能读到累计成交量、成交均价和剩余数量。持有它还可以发出更新和撤销请求。[分配 ID](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Securities/SecurityTransactionManager.cs#L189-L216) · [订单与票据](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/TransactionHandlers/BrokerageTransactionHandler.cs#L355-L387) · [票据字段](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Orders/OrderTicket.cs#L98-L130)

`OrderEvent` 描述一次变化。假设买十股的单子分两次成交，第一次四股，第二次六股，第二条成交事件的 `FillQuantity` 是 6，票据的 `QuantityFilled` 才是 10。用事件做流水时逐笔相加，用票据做状态展示时读取累计值。本次默认模型一次成交十股，两个数字恰好相等。

[![策略发出市价单，交易处理器把订单交给模拟券商，先回报提交，扫描后回报成交，更新账本并通知策略。](/lean-engine/orders.svg)](/lean-engine/orders.svg)

## 谁可以拒绝一笔订单

交易处理器在调用券商前还要做购买力检查，并询问 `BrokerageModel.CanSubmitOrder`。这个模型描述券商允许的交易规则。实际接收委托的是 `IBrokerage` 的实现，回测用 `BacktestingBrokerage`。它把订单放入待处理集合，并发出 `Submitted` 事件。[提交前检查](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/TransactionHandlers/BrokerageTransactionHandler.cs#L966-L996) · [模拟券商接单](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Brokerages/Backtesting/BacktestingBrokerage.cs#L124-L148)

把实验中的限价单换成 `var ticket = MarketOrder(_spy, 10000);`，执行 `bash run.sh reject`。这笔单子在到达模拟券商之前就遇到购买力限制。日志给出所需初始保证金 837250，可用保证金 100000。事件文件 `reject/spy-order-events.json` 中有一条 `invalid` 记录，成交量为零，消息中包含 `Insufficient buying power`。收盘净值保持在 100000。

策略里若要记录更早的预检错误，可以在取得票据后读最近一次请求响应。有些失败发生在创建有效订单之前，只统计成交回调会漏掉它们。[响应入口](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Orders/OrderTicket.cs#L478-L495)

```csharp
var response = ticket.GetMostRecentOrderResponse();
if (response.IsError) Log(response.ErrorMessage);
```

## 市价单为何在函数返回前成交

回测交易处理器沿用券商交易处理器的请求处理逻辑。普通回测启用同步处理，等待提交时会主动处理待办请求。处理池在执行 `HandleOrderRequest` 后紧接着调用 `ProcessAsynchronousEvents`，回测实现又在里面调用模拟券商的 `Scan`。因此方法名里虽然有「异步」，这条路径在本次回测中能在同一个调用栈上走到撮合。[处理池](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/TransactionHandlers/BrokerageTransactionHandler.cs#L279-L299) · [扫描与等待提交](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/TransactionHandlers/BacktestingTransactionHandler.cs#L65-L123)

还有另一处等待。提交后若票据仍处于开放状态，请求符合指定订单类型且要求同步执行，`WaitForOrderIfRequired` 会等待订单关闭。等待受超时参数约束，普通限价单走完提交即可返回。写回调时，还要考虑本例中 `OnOrderEvent` 先于 `MarketOrder` 返回的顺序。若把返回值存入字段，首次回调发生时字段可能还没赋值，可以从事件上的 `OrderId` 开始定位。[等待条件](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Algorithm/QCAlgorithm.Trading.ContingentOrders.cs#L284-L291) · [等待关闭](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Securities/SecurityTransactionManager.cs#L483-L504)

## 两种订单各用哪一份行情

`BacktestingBrokerage.Scan` 有一个时间判断。当委托时间等于算法当前 UTC 时间时，普通限价单要等到后面的扫描。市价单、组合市价单和期权行权属于例外。满足时间条件后还有有效期等检查，模拟券商再调用成交模型。[同刻判断](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Brokerages/Backtesting/BacktestingBrokerage.cs#L274-L295) · [调用成交和费用模型](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Brokerages/Backtesting/BacktestingBrokerage.cs#L349-L388)

本例的股票使用 `EquityFillModel`。常规交易时段内，市价买单取可用卖价加滑点，卖单取买价减滑点。默认滑点模型返回零，第一分钟缓存中的卖价 167.45 满足新鲜度要求，所以十股以 167.45 成交。`GetBestEffortAskPrice` 还要根据订阅类型、报价是否存在、时间是否足够新选择候选数据。换成只有成交线的数据集，需要重新核对它走的分支。[默认模型](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Brokerages/DefaultBrokerageModel.cs#L222-L284) · [市价成交](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Orders/Fills/EquityFillModel.cs#L124-L179) · [卖价选择](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Orders/Fills/EquityFillModel.cs#L774-L863)

再看开头的限价买单。09:32 到来的成交线开于 167.47，最低 167.31。买入条件是 `Low < limitPrice`，严格小于。满足条件后，模型先给出限价 167.42，只有开盘价更低时才改用更有利的开盘价。因此这里成交在 167.42。若最低价刚好等于限价，这段判断会继续等待。[限价成交](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Orders/Fills/EquityFillModel.cs#L406-L469)

一分钟 K 线记录了价格范围，丢掉了逐笔先后和排队位置。把一笔限价单的回测成交拆成「何时有资格检查」「用哪条价格条件」「最终填入什么价格」，就能准确说出这份结果依赖的成交假设。

[系列入口](/posts/lean-engine-01-first-minute/)　·　[四 · 时钟与指标](/posts/lean-engine-04-clock/)　·　[六 · 持仓与现金](/posts/lean-engine-06-portfolio/)
