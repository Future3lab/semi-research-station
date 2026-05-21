# 数据来源 · 半导体研究站

**最近一次刷新:** 2026-05-21
**维护者:** Tom (tomvitalbridge@gmail.com)

站点上每一条量化主张都汇集在这里,附带来源 URL、检索日期、置信度。

- ✅ **primary** —— 公司 IR / SEC / 财报电话会
- ⚠️ **secondary** —— TrendForce / Counterpoint / SemiAnalysis / 路透 / 行业媒体
- 🟡 **estimate** —— 由公开数据推导
- ❓ **unknown** —— 存在争议;站点上以问题形式明确展示

当两个来源差异超过 10%,数字以区间形式呈现,绝不给点估计。

---

## NVIDIA 路线图

| 产品 | 关键事实 | 来源 | 置信度 |
|---|---|---|---|
| H100 | 80GB HBM3, 700W SXM, FP8 4 PFLOPS | https://www.nvidia.com/en-us/data-center/h100/ | ✅ |
| B200 | 192GB HBM3E, 1000W, FP4 20 PFLOPS, 208B 晶体管 | https://wccftech.com/nvidia-blackwell-gpu-architecture-official-208-billion-transistors-5x-ai-performance-192-gb-hbm3e-memory/ | ✅ |
| GB200 NVL72 | 72-GPU 整机柜, 1.44 EFLOPS FP4 | https://www.nvidia.com/en-us/data-center/gb200-nvl72/ | ✅ |
| GB300 Ultra | 288GB HBM3E 12-Hi, 1400W, 15 PFLOPS FP4 | https://developer.nvidia.com/blog/inside-nvidia-blackwell-ultra-the-chip-powering-the-ai-factory-era/ | ✅ |
| Vera Rubin VR200 | HBM4 288GB, 50 PFLOPS, NVL144 = 3.6 EFLOPS | https://www.nextplatform.com/ai/2026/01/06/nvidias-vera-rubin-platform-obsoletes-current-ai-iron-six-months-ahead-of-launch/ | ⚠️ |
| Rubin Ultra Kyber | HBM4E 1TB, 100 PFLOPS FP4, 3600W | https://www.tomshardware.com/tech-industry/semiconductors/nvidia-enterprise-roadmap-rubin-rubin-ultra-feynman-and-silicon-photonics | ⚠️ |
| Feynman | 2028 路线图 | https://www.tweaktown.com/news/110521/ | ⚠️ |

## HBM 市占率 —— 2026 Q1

| 厂商 | 份额 % | 置信度 | 来源 |
|---|---|---|---|
| SK Hynix | 55–62 | ⚠️ | https://counterpointresearch.com/en/insights/global-dram-and-hbm-market-share + https://www.astutegroup.com/news/general/sk-hynix-holds-62-of-hbm-market-share-micron-overtakes-samsung-2026-battle-pivots-to-hbm4/ |
| Samsung | 17–35(仅 HBM3E vs 全 HBM 口径) | ⚠️ | https://www.kedglobal.com/korean-chipmakers/newsView/ked202603080004 |
| Micron | 11–21 | ⚠️ | https://www.trendforce.com/news/2026/01/09/news-nvidia-demand-fuels-hbm4-race-12-layer-ramps-16-layer-push-by-sk-hynix-samsung-and-micron/ |

**来源冲突说明(站点上明示):** Counterpoint 2025 Q3 拆分为 53 / 35 / 11。到 2026 Q1,Astute 报出 62 / 17 / <17,Micron 反超 Samsung。差异来自:(a) 仅 HBM3E 口径 vs 全 HBM 口径,(b) 收入份额 vs 单位份额,(c) Samsung 近期通过 NVDA HBM4 认证。

### HBM4 关键节点
- SK Hynix:2025-09 完成 12-Hi 量产体系;占 NVDA Rubin 约 70% 配额 —— https://www.trendforce.com/news/2026/01/28/news-sk-hynix-reportedly-to-supply-about-two-thirds-of-nvidia-hbm4-samsung-targets-early-delivery/
- Samsung:2026-03 在 10/11 Gb/s 档位通过 NVDA 认证 —— https://www.kedglobal.com/korean-chipmakers/newsView/ked202603080004
- Micron:HBM4 送样中,VR 配额较小

### HBM 单价(🟡 estimate)
HBM3 约 $200 / 颗,HBM3E 约 $300,HBM4 约 $500 —— https://siliconanalysts.com/tools/hbm-analysis

## CoWoS —— 2026

| 指标 | 数值 | 置信度 | 来源 |
|---|---|---|---|
| 2026 年底月产能 | 127k–150k 片晶圆 | ⚠️ | https://markets.financialcontent.com/stocks/article/tokenring-2026-2-5-tsmc-to-quadruple-advanced-packaging-capacity-reaching-130000-cowos-wafers-monthly-by-late-2026 |
| 2026 Q1 月产能 | 约 75k wpm | 🟡 | 推导 |
| NVDA 占比 | 约 60%(年约 850k 片) | ⚠️ | https://www.astutegroup.com/news/industrial/advanced-packaging-demand-soars-nvidia-secures-60-of-cowos-capacity/ |
| Broadcom 占比 | 约 18% | ⚠️ | https://www.itiger.com/news/1121636208 |
| AMD 占比 | 约 9% | ⚠️ | 同上 |
| 台积电 2026 capex | $56B | ⚠️ | https://www.financialcontent.com/article/tokenring-2026-1-26-the-great-unclogging-tsmc-commits-56-billion-capex-to-double-cowos-capacity-for-nvidias-rubin-era |

## 晶圆代工 —— 2nm 级别

| 节点 | 量产时间 | 良率 | 来源 |
|---|---|---|---|
| TSMC N2 | 2025 Q4 | 约 70% | https://www.techspot.com/news/110755-tsmc-2nm-n2-process-officially-enters-volume-production.html ⚠️ |
| Samsung SF2 | 2025 Q4 | 40–60% | https://cyberraiden.wordpress.com/2026/03/11/comparing-the-leading-2nm-nodes-in-2026-tsmc-n2-intel-18a-and-samsung-sf2-density-performance-yields-and-ecosystem/ ⚠️ |
| Intel 18A | 2026-01 | 约 60% | https://www.topcpu.net/en/news/intel-announces-breakthrough-18a-process-surpasses-samsung-in-yield ⚠️ |

## ASML High-NA EUV

| 数据 | 数值 | 来源 |
|---|---|---|
| EXE:5200 2026 年中状态 | 出货中;HVM 目标 2027–28 | https://www.trendforce.com/news/2026/03/19/news-imec-secures-asmls-most-advanced-exe5200-high-na-euv-for-sub-2nm-4q26-qualification-target/ ⚠️ |
| 2026 年中 EXE:5200 装机量 | Intel ≥1,Samsung 1,SK Hynix 1,imec 1,TSMC 0 | TrendForce 多篇 ⚠️ |
| 单机价格 | $350–400M | https://www.tomshardware.com/tech-industry/semiconductors/asml-lithograpy-roadmap-examined-from-duv-to-hyper-na ⚠️ |

## DRAM 周期

- 2026 Q1 合约价 QoQ:+55–60% —— https://www.trendforce.com/presscenter/news/20260331-12995.html ⚠️
- 2026 Q2 合约价 QoQ 指引:DRAM +58–63%,NAND +70–75% ⚠️
- 2026 年 AI 占 DRAM 晶圆比例:约 20% —— https://www.trendforce.com/news/2025/12/26/news-ai-reportedly-to-consume-20-of-global-dram-wafer-capacity-in-2026-hbm-gddr7-lead-demand/ ⚠️
- HBM / DDR5 单价倍数:当下 4–5 倍 → 2026 年底回落至 1–2 倍 ⚠️

## 超大规模厂商 capex(2026 Q1)

| 公司 | Capex | YoY | 来源 |
|---|---|---|---|
| MSFT | $30.88B(FY-Q3'26) | +84% | https://www.uncoveralpha.com/p/amazon-google-microsoft-meta-q1-earnings ⚠️ |
| GOOGL | $35.67B(Q1'26) | >+100% | https://thenextweb.com/news/alphabet-amazon-meta-q1-2026-earnings-ai-cloud ⚠️ |
| META | $125–145B FY26 指引 | (上调) | uncoveralpha ⚠️ |
| AMZN | $44.2B(Q1'26) | AWS +28% | thenextweb ⚠️ |
| 四家 2026 合计预估 | 约 $650–725B | 约 2025 年的 2 倍 | 🟡 推导 |

## CPU 性能

| 芯片 | GB6 单核 | GB6 多核 | 来源 |
|---|---|---|---|
| Apple M5 Max | 4268 | 29233 | https://www.macrumors.com/2026/03/05/m5-max-geekbench-benchmarks/ ⚠️ |
| Apple M5 (Air) | 4195 | ~17135 | https://9to5mac.com/2026/03/05/heres-how-the-new-m5-max-chip-did-on-early-geekbench-tests/ ⚠️ |
| Apple M4 Max | 3915 | — | https://appleinsider.com/articles/26/03/06/m5-max-geekbench-scores-show-impressive-results-beating-out-m3-ultra-cpu-matching-gpu ⚠️ |
| Intel Core Ultra 9 285K | 3420 | 23376 | https://www.tomshardware.com/pc-components/cpus/geekbench-6-warns-about-inconsistent-benchmarking-performance-from-new-core-ultra-200s-plus-chips-says-intels-ipc-boosting-binary-optimization-tool-modifies-scores-in-unclear-fashion ⚠️ |

注意:Intel BOT 工具可使 Geekbench 跑分虚高 40%;GB6.7 已将可疑结果标记为无效。

## 估值(远期 P/E, 2026-05-17)

| 代码 | Fwd P/E | 区间 | 来源 |
|---|---|---|---|
| NVDA | 25 | 24.5–26.7 | https://www.gurufocus.com/term/forward-pe-ratio/NVDA ⚠️ |
| AMD | 45 | 45.3–58 | https://www.financecharts.com/stocks/AMD/value/pe-ratio ⚠️ |
| TSM | 25.8 | 24.3–26.3 | https://www.gurufocus.com/term/forward-pe-ratio/TSM ⚠️ |
| MU | 7.0 | 6.8–10.7 | https://www.gurufocus.com/term/forward-pe-ratio/MU ⚠️ |
| AVGO | 38.5 | 38–60.6 | https://www.gurufocus.com/term/forward-pe-ratio/AVGO ⚠️ |
| ASML | 41.8 | — | https://valueinvesting.io/ASML.AS/metric/forward-pe ⚠️ |
| LRCX | 40 | 35–45.3 | https://seekingalpha.com/article/4898383-lam-research-is-approaching-frothy-levels ⚠️ |
| AMAT | 37.8 | 37.6–40 | https://www.gurufocus.com/term/forward-pe-ratio/AMAT ⚠️ |
| KLAC | 35.5 | 35.3–46.2 | https://www.gurufocus.com/term/forward-pe-ratio/KLAC ⚠️ |
| CRWV | N/A | — | https://public.com/stocks/crwv/pe-ratio(无正向远期 EPS)⚠️ |
| VST | 16.07 fwd / 25.67 ttm | — | https://stockanalysis.com/stocks/vst/statistics/ ⚠️ |

## 未决问题(❓)

- Samsung 2026 Q1 HBM 份额 —— Counterpoint 2025 Q3 给出 35%,Astute 2026 Q1 给出 17%,差距过大无法调和。
- TSMC N2 良率 70% —— 仅一个英文来源。
- 5 年期 P/E 分位 —— 多数标的在已查询来源中无数据。
- CoWoS 2026 Q1 月产出 —— 🟡 推导估计。
