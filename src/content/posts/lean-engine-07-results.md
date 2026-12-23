---
title: 读懂 LEAN 引擎（七）净值变了，为什么收益率还是零
date: 2026-12-23T05:22:00Z
---

同一份回测结果，`End Equity` 写着 99998.7，`Net Profit` 却写着 0%。十万美元少了 1.30，按期初资金计算是 −0.0013%。即使只显示到百分比小数点后三位，也该留下一个非零的尾数。这个零在哪一步产生？

答案藏在 `PortfolioStatistics` 的构造函数里。它先写入期初和期末权益。如果起始资金为零，或者处理后的基准、收益序列中任意一条不足两个样本，函数就提前返回。计算 `TotalNetProfit` 的语句排在后面，这个字段在单日实验中保留了默认值。[提前返回](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Statistics/PortfolioStatistics.cs#L223-L237) · [赋值位置](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Statistics/PortfolioStatistics.cs#L279-L284)

## 在哪个文件里找证据

第一篇用 `--algorithm-id spy` 固定了作业名称。打开 `baseline` 目录，有四份文件可以沿同一笔订单来回查。

- `spy-log.txt` 保存策略日志，`BAR` 和 `BOOK` 记录了回调时看到的状态。
- `spy-order-events.json` 按事件记录提交、成交等变化。查同一笔委托时看 `orderId`，区分这笔委托的不同事件再看 `orderEventId`。
- `spy.json` 保存完整结果。打开 `orders` 下的 `"1"`，在 `orderSubmissionData` 里能同时读到买价 167.44、卖价 167.45 和最后成交价 167.44。第一篇提出的问题，在这里留下了提交时的快照。
- `spy-summary.json` 适合快速比较一批作业，包含统计、运行状态和精简的净值图。要追溯逐笔成交，先在 `spy-order-events.json` 中按 `orderId` 找出成交事件，再到 `spy.json` 中核对相应的委托。

[![回测结果处理器分开保存订单事件、完整结果和摘要，报告程序以完整结果生成 HTML。](/lean-engine/results.svg)](/lean-engine/results.svg)

`BacktestingResultHandler` 结束时收集图表、订单、损益和统计。保存主文件时将订单事件分开写出。构造摘要时只挑出策略权益图里的净值序列，在序列较长时还会再次采样。从摘要画出的曲线未必保留每个盘中采样点。[完整结果与事件](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/Results/BacktestingResultHandler.cs#L327-L366) · [最终统计](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/Results/BacktestingResultHandler.cs#L382-L431) · [摘要采样](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/Results/BacktestingResultHandler.cs#L926-L960)

## 两个点究竟够不够

`BaseResultsHandler` 从图表提取序列交给 `StatisticsBuilder`。打开 `spy.json`，在 `charts` 下找到 `Strategy Equity` 的 `series`。`Equity` 有许多盘中净值点，`Return` 只有下面两个值。第一个元素是 Unix 时间戳，第二个元素以百分数表示收益。[取样与统计入口](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Engine/Results/BaseResultsHandler.cs#L1240-L1328)

```json
[[1381118400, 0.0], [1381176000, -0.0013]]
```

这里已经记录了实际的当日变化。接着 `PreprocessPerformanceValues` 会执行 `points.Skip(2)`，将保留下来的百分数除以 100。输入只有两个点，这一步输出零个样本。基准这边，`CreateBenchmarkDifferences` 用前后价格计算变化，跳过第一个差值。两条序列就这样走到了开头的长度检查。[组成统计输入](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Statistics/StatisticsBuilder.cs#L133-L148) · [预处理](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Statistics/StatisticsBuilder.cs#L337-L388)

## 再跑四天

把第一篇的 `original.cs` 复制回 `FirstMinute/Main.cs`，只将结束日期改成 `SetEndDate(2013, 10, 11);`，运行 `bash run.sh week`。这五个交易日里 `_sent` 始终记得第一笔订单，所以持仓仍是十股，现金也和第一天收盘时一样。周五收盘时证券价格为 170.30，账户净值为 100027.50。

下面这段 Python 只用标准库。在 `lean-lab` 把它保存成 `audit.py`，传入结果目录和从 `END mark` 读出的收盘价。脚本限定在这两组单一美元股票的实验，资金变动来自成交和手续费，期初为空仓。

```python
from decimal import Decimal
import json
from pathlib import Path
import sys

folder = Path(sys.argv[1])

def read(name):
    return json.loads((folder / name).read_text(), parse_float=Decimal)

result = read("spy.json")
events = read("spy-order-events.json")
stats = result["statistics"]
start = Decimal(stats["Start Equity"])
end = Decimal(stats["End Equity"])
cash, shares = start, Decimal(0)
for event in events:
    qty = event["fillQuantity"]
    shares += qty
    cash -= qty * event["fillPrice"] + event.get("orderFeeAmount", 0)

print("cash", cash, "shares", shares)
print("return %", (end / start - 1) * 100, "summary", stats["Net Profit"])
series = result["charts"]["Strategy Equity"]["series"]
print("return points", len(series["Return"]["values"]))
mark = Decimal(sys.argv[2])
assert cash + shares * mark == end
```

```bash
python3 audit.py baseline 167.42
python3 audit.py week 170.30
```

```text
cash 98324.500 shares 10.0
return % -0.001300 summary 0%
return points 2
cash 98324.500 shares 10.0
return % 0.027500 summary 0.028%
return points 6
```

五日结果的 `Return` 有六个点，预处理后还剩四个。这次能执行到净收益计算，摘要把百分数 0.0275 舍入到三位小数，得到 0.028%。两次实验分别遇到了长度检查和显示精度两种情况。脚本最后的断言把事件流水、收盘价格和期末净值联系起来，任意一项对不上时可以回到第六篇逐笔核账。[摘要格式化](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Common/Statistics/StatisticsBuilder.cs#L216-L232)

## 从完整结果生成 HTML

报告程序是独立的 .NET 入口，图表绘制还要用到 Python。下面是这次在 macOS 上走通的路径，使用 Homebrew 提供的 Python 3.12 和 `uv`，动态库和虚拟环境选同一套解释器。在 `lean-lab` 运行，括号让报告进程的目录和环境变量只影响这一次调用。

```bash
dotnet build Lean/Report -c Release --nologo
uv venv --python "$(brew --prefix python@3.12)/bin/python3.12" .report
uv pip install --python .report/bin/python -r Lean/Local/requirements.txt
(
  root="$PWD"
  cd Lean/Report/bin/Release
  py="$(brew --prefix python@3.12)/Frameworks/Python.framework/Versions/3.12"
  export PYTHONNET_PYDLL="$py/lib/libpython3.12.dylib"
  dotnet QuantConnect.Report.dll \
    --close-automatically true \
    --python-venv "$root/.report" \
    --data-folder "$root/Lean/Data" \
    --strategy-name FirstMinute \
    --backtest-data-source-file "$root/week/spy.json" \
    --report-destination "$root/week/report.html"
)
```

用浏览器打开 `week/report.html`。程序把 `spy.json` 作为 `BacktestResult` 读取，使用流式 JSON 读取器，浮点数按 `Decimal` 解析，随后编译模板并写入 HTML。若用本地版 CLI 生成报告，同样应给它完整回测结果路径。报告重放持仓时也可能输出统计日志，核对这次回测的收益请沿用输入文件里的数据。[报告读取](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Report/Program.cs#L36-L86) · [模板与输出](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Report/Program.cs#L127-L140) · [本地版报告说明](https://github.com/Praying/Lean/blob/be0d2527a152b32adefd85c6333554c025d19248/Local/README.md)

[系列入口](/posts/lean-engine-01-first-minute/)　·　[六 · 持仓与现金](/posts/lean-engine-06-portfolio/)　·　[八 · 实时模式与模拟券商](/posts/lean-engine-08-paper/)
