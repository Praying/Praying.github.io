---
title: 读懂 LEAN 引擎（六）账户里少掉的 1.30 美元
date: 2026-12-23T05:23:00Z
---

交易日结束，账户还持有十股 SPY。当天只有一张买单，刚买入就花掉 1674.50 美元，现金减少了 1675.50 美元，净值却只比开盘少了 1.30 美元。三个数字各自来自哪里？

从第一篇的日志里取出两行。`BOOK` 来自成交回调，`END` 来自算法结束回调，两个时刻之间隔着将近一个交易日。

```text
09:31:00 BOOK cash=98324.50 qty=10
16:00:00 END mark=167.4200 equity=99998.7000
```

## 一次成交，先后更新哪些对象

第五篇里，模拟券商用 `OrderEvent` 送回成交。订阅了券商事件的 `BrokerageTransactionHandler` 要同时照管几份记录。订单和票据回答委托进展，账户回答现金和持仓变化，交易构建器 `TradeBuilder` 负责把成交组织成可供统计的交易。

处理器先找出事件对应的订单和票据，整理出需要入账的成交，再调用 `Portfolio.ProcessFills`。接着把成交交给交易构建器，更新票据上的事件记录，通知结果组件和执行模型，最后进入策略的 `OnOrderEvent`。所以 `BOOK` 在成交回调内部就能观察到十股。若在回调里还维护着独立流水，可以读这里的持仓来核对累计数量。[关联订单](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/TransactionHandlers/BrokerageTransactionHandler.cs#L1270-L1312) · [入账与通知顺序](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/TransactionHandlers/BrokerageTransactionHandler.cs#L1422-L1494)

`SecurityPortfolioManager` 把每笔成交交给对应证券的 `PortfolioModel.ProcessFill`，并让缓存的组合总价值失效。这样股票可以按股数和成交价结算，其他资产也可以有自己的入账规则。[分派成交](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Securities/SecurityPortfolioManager.cs#L771-L784)

[![十股 SPY 以 167.45 美元成交，扣费后现金为 98324.50，收盘持仓市值为 1674.20，两者相加得到 99998.70。](/lean-engine/portfolio.svg)](/lean-engine/portfolio.svg)

## 一美元手续费怎么算

沿着普通美股的默认配置看，`DefaultBrokerageModel` 给这只股票选择了 `InteractiveBrokersFeeModel`。这里用到的是一段计算费用的代码，本次订单仍交给模拟券商。对美国股票，这个版本的模型按每股 0.005 美元计算，设有每单 1 美元的最低费用，同时考虑成交额 1% 的上限。[模型选择](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Brokerages/DefaultBrokerageModel.cs#L252-L275) · [美股费用规则](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Orders/Fees/InteractiveBrokersFeeModel.cs#L144-L190)

本次十股的按股费用是 0.05 美元，低于最低费用。成交额的 1% 为 16.745 美元，高于 1 美元，所以最终费用为 1 美元。模拟券商在得到成交、事件中的费用仍为零时调用费用模型，传入成交价。检查 `baseline/spy-order-events.json` 中 `filled` 那条记录，可以读到 `orderFeeAmount` 和 `orderFeeCurrency`。[填入费用](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Brokerages/Backtesting/BacktestingBrokerage.cs#L374-L386)

## 现金和持仓分开记

`SecurityPortfolioModel` 先把费用换算成账户货币，更新证券的费用记录，并通过费用对象实际扣款。接着按成交数量、成交价和合约乘数算出资金变化，交给结算模型。买入数量为正，对应现金流出。卖出数量为负，对应现金流入。[处理费用与结算](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Securities/SecurityPortfolioModel.cs#L36-L80)

这笔订单的报价货币和账户货币都是美元，乘数为 1，买入后可以逐项验算。

```text
 100000.00    期初现金
-  1674.50    10 × 167.45
-     1.00    手续费
----------
  98324.50    买入后现金
```

持仓对象 `SecurityHolding` 单独保存数量和平均价格。从空仓买入时，数量变为 10，平均价记 167.45。后续同向增加仓位时再计算新的均价。反向成交时，部分减仓保留原来的持仓均价，正好平仓时数量和均价归零，越过零点的部分按新成交价格建立反向仓位。[持仓分支](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Securities/SecurityPortfolioModel.cs#L84-L171) · [写入持仓](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Securities/SecurityHolding.cs#L434-L453)

## 到了收盘，按哪个价格估值

`TotalPortfolioValue` 汇总已结算和未结算现金的账户货币价值、适用证券的持仓市值及某些合约的专门估值。普通股票走持仓市值这一项。外汇和现货加密资产涉及现金簿里的币种余额，期货与差价合约也有不同分支，复用公式前要先看证券类型。[组合估值](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Securities/SecurityPortfolioManager.cs#L434-L481) · [持仓市值](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Securities/SecurityHolding.cs#L231-L243)

SPY 收盘时证券价格更新为 167.42，十股计值 1674.20 美元。加回现金便是 99998.70 美元。把净值变化写成另一个算式更容易查错。

```text
10 × (167.42 - 167.45) - 1.00 = -1.30
```

买入时相对当分钟收盘价多付的那一美分已经包含在成交价 167.45 中。若在这个算式后面再扣一次价差，就会多扣 0.10 美元。当天结束时仓位还在，结果里只有买入这次收费。

## 下一分钟就卖出

恢复第一篇的底稿，在 `OnData` 最前面、原来的 `_sent` 判断之前插入以下代码，再执行 `bash run.sh round`。

```csharp
        if (_sent && Time.Hour == 9 && Time.Minute == 32 && Portfolio[_spy].Invested)
        {
            MarketOrder(_spy, -10);
            return;
        }
```

```text
09:32:00 EVENT 2 Filled -10@167.37
09:32:00 BOOK cash=99997.20 qty=0
16:00:00 END mark=167.4200 equity=99997.20
```

卖出十股得到 1673.70 美元，再付 1 美元。来回价差亏损 0.80，费用合计 2，账户损失 2.80 美元。此后证券价格仍会更新，持仓已经归零，所以收盘时的 167.42 对账户价值没有贡献。这一趟买卖在订单表里有两笔，在 `totalPerformance.tradeStatistics` 下却只形成一笔闭合交易。

如果策略表达的是目标仓位，可以把实验中的 `MarketOrder(_spy, -10)` 换成 `SetHoldings(_spy, 0)`。前者明确卖十股，后者计算距离零仓位还差多少。`CalculateOrderQuantity` 调用 `PortfolioTarget.Percent`，考虑预留资金、杠杆和购买力模型。`SetHoldingsImpl` 还会扣除尚未完成的市价单和开盘市价单的剩余数量。两个写法在本例里得到相同结果，换成只买入三股的实验，固定卖十股就会多卖七股。[目标换算](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Algorithm/Framework/Portfolio/PortfolioTarget.cs#L135-L188) · [计算下单差额](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Algorithm/QCAlgorithm.Trading.cs#L1339-L1388)

[系列入口](/posts/lean-engine-01-first-minute/)　·　[五 · 订单与撮合](/posts/lean-engine-05-orders/)　·　[七 · 统计与报告](/posts/lean-engine-07-results/)
