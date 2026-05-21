# 季度数据刷新 Prompt

> 把整份文件复制到一个新的 Claude / ChatGPT 会话,然后附上当前的 `data/research-snapshot.json` 和 `DATA_SOURCES.md`。模型会返回更新后的两份文件,以及一份简短的变更日志。

---

你正在为一位名叫 Tom 的投资者刷新半导体研究站的数据。今天日期是 **[INSERT_DATE]**。当前数据快照的最近一次刷新时间为 **2026-05-21**。

## 你的工作

1. 阅读附带的 `research-snapshot.json` 和 `DATA_SOURCES.md`。
2. 对每一个量化字段,执行一次(或两次)网络检索,核验数字是否仍然有效或已变化。
3. 用最新来源更新每个字段。记录:新数值(或区间)、置信度等级(primary / secondary / estimate / unknown)、来源 URL、来源日期。
4. 补录上次刷新以来的新产品发布(新的 NVDA 芯片、新一代 HBM、新一代代工节点)。
5. 标记任何来源已超过 6 个月、或存在数字冲突的数据点。

## 规则

- **绝不使用训练数据中的数字。** 每一个数字都必须来自 2026 年(或当年)的来源。
- **来源分歧超过 10% 时,以区间形式呈现,不要给点估计。**
- **不要编造数字。** 如果一个数据确实查不到,标记 `"confidence": "unknown"`,不要猜。
- **保持 schema。** 返回的 JSON 结构必须与输入一致,不要重命名 key。

## 需要重新检索的话题(按优先级)

1. **NVIDIA 路线图** —— 最新 Rubin / Rubin Ultra / Feynman 规格(HBM、性能、TDP、状态)。当前快照里是否漏了新芯片?
2. **HBM 市占率** —— TrendForce + Counterpoint 最新季度数据。冲突要注明。
3. **HBM4 进度** —— 哪些厂商已通过 NVDA Rubin 与 Rubin Ultra 的认证;16-Hi 推进状态。
4. **CoWoS 产能** —— 台积电当下月晶圆产能 vs 年底预测;NVDA 占比 %。
5. **TSMC N2 / Samsung SF2 / Intel 18A** —— 良率、客户、量产爬坡。
6. **ASML High-NA EUV** —— 当年累计交付台数、EXE:5200 状态、EXE:5300 是否官宣。
7. **DRAM 周期** —— 当前季度 TrendForce 合约价 QoQ。
8. **超大规模厂商 capex** —— MSFT / GOOGL / META / AMZN 最近一季财报的资本开支。
9. **CPU 性能** —— 最新 Apple M 系 + Intel Core Ultra 跑分(Geekbench 6)。
10. **远期 P/E** —— 当前快照:NVDA、AMD、TSM、MU、AVGO、ASML、LRCX、AMAT、KLAC、CRWV、VST。

## 输出格式

返回三份产物:

1. **更新后的 `data/research-snapshot.json`** —— 与输入同 schema,数字已刷新。
2. **更新后的 `DATA_SOURCES.md`** —— 同表格格式,URL 与日期已更新。
3. **`CHANGELOG.md`** —— 短列表,概述本次更新相对上一次快照的变化。重点突出意外项(例如 "三星突然在 HBM4 反超"、"NVDA Feynman 规格泄漏"、"DRAM 合约价反转")。

## 质量门槛

每一个数据的来源 URL 必须是 2026 年(或当年)的链接,不是 2024 年的归档。若必须用更旧来源,标记 `confidence: "unknown"` 并说明原因。

三份文件请用 fenced code block 返回。
