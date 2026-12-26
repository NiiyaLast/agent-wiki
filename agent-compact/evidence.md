# 长程任务的实验结果与成本

[首页](index.md) · [压缩机制](mechanism.md) · [压缩质量与历史依赖](quality.md) · [长输入与选择性读取](selective-reading.md)

压缩能降低任务的上下文峰值，但整个任务的对话总长度和按标准费率计算的费用都可能增加。下文先看任务完成率和上下文峰值，再用同一组 token 用量算两遍费用。

*A smaller peak context can coexist with a longer workflow and a higher bill at standard rates.*

## 到阈值再压缩，任务还能完成吗？

论文把每个动作和观察都保留在同一段对话里，作为完整历史基线（Full-History Accumulation，FHA）。对话结束时压缩（End-of-Conversation Compaction，EoCC）在越过阈值后写下任务状态，另开对话接着做。下文的 **16K / 12K** 表示总上限 16K、压缩阈值 12K，差额给压缩回合留空间。实验同步调整两个值，无法单独判断改变其中一个值的效果。[§2.4.1 图 3，PDF 第 7 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=7) · [§3 图 5，第 9 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=9)

在六项长程基准上，两款权重不公开的模型 Claude Opus 4.5 和 GPT 5.6 Sol 各测了 22 组基准与阈值组合。与各自的 FHA 基线相比，**准确率降幅超过 2 个百分点**的组合，每个模型至多有 5 组。具体表现因任务而异。[§3，第 10 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=10)

- **修复代码。** 在 SWE-bench Verified 的 500 个问题上，Opus 基线解决率为 70.0%，24K / 18K 时升到 74.8%，再收紧到 16K / 12K 则降到 68.8%。同一模型也会随预算变化从高于基线变成低于基线。[§2.2，第 4 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=4) · [附录 C 表 3，第 22 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=22)
- **整合多篇文章的证据。** FRAMES 有 824 道多跳问题。两个模型在四组 EoCC 配置下都低于各自基线。24K / 18K 时，Opus 的答对率从 81.0% 降到 77.3%，GPT 从 90.2% 降到 86.9%。表中没有逐题说明损失了哪条证据。[§2.2，第 4 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=4) · [附录 C 表 6，第 23 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=23)

**换模型也会改变结果。** 在 SWE-bench Verified 上，五个量化开放权重模型用 16K / 12K 时都低于自身基线。Qwen 3 Coder Next 从 53.0% 跌到 3.6%。作者认为，冗长的执行记录挤占了两次压缩之间能用来推进任务的空间。同一模型在 Terminal-Bench 2.1 上却从 29.2% 到 30.3%。据此很难给所有模型和任务指定同一阈值。[附录 D 表 9、10，第 24 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=24)

## 每个动作后都压缩，峰值降了多少？

单动作压缩（Single-Action Compaction，SAC）让每段对话只执行一个环境动作，把更新后的语义状态交给下一段。在相同的 mini-swe-agent 框架、模型和任务环境下，论文只在两项基准上做了这组对照。下表摘自 [§5 表 2，PDF 第 14 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=14)。

| 模型与任务 | FHA 解决率 | 最佳 EoCC 解决率（上限 / 阈值） | SAC 解决率 | FHA 峰值（K） | 最佳 EoCC 峰值（K） | SAC 峰值（K） |
|---|---:|---:|---:|---:|---:|---:|
| Opus · SWE-bench Verified | 70.0% | 74.8%（24K / 18K） | 70.2% | 32 / 200 | 19 / 22 | 8 / 16 |
| Opus · Terminal-Bench 2.1 | 47.2% | 52.8%（32K / 24K） | 51.8% | 27 / 130 | 24 / 31 | 9 / 19 |
| GPT · SWE-bench Verified | 84.4% | 88.8%（48K / 36K） | 82.4% | 18 / 173 | 22 / 35 | 7 / 15 |
| GPT · Terminal-Bench 2.1 | 87.6% | 88.8%（48K / 36K） | 84.3% | 17 / 133 | 23 / 40 | 8 / 37 |

**峰值的统计口径。** [§2.4.1，PDF 第 7 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=7)把峰值长度（*peak length*）定义为一项任务中最长一段对话的长度。[表 2 的表注，第 14 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=14)对最佳 EoCC 和 SAC 两列另有说明，取每项任务中单次调用的最大上下文长度（*largest single-call contexts*）。一段对话可包含多次调用，论文未说明这两种口径是否等价。表中各列峰值均按任务汇总，列出**中位数 / 最大值**，单位为千个 token（K）。

四组 SAC 的峰值中位数都降到 7K–9K，解决率相对 FHA 有升有降。例如 GPT 用 SAC 解决了 89 个终端任务中的 75 个，峰值中位数为 8K，最大值仍达 37K。

最佳 EoCC 指各行解决率最高的配置。**GPT 在两项基准上的峰值中位数都高于 FHA，最大值却都更低。** 例如在 SWE-bench Verified 上，中位数从 18K 升到 22K，最大值从 173K 降到 35K。表 2 没有报告 SAC 的总用量或费用，不能据此判断哪种策略最省钱。

## 为什么窗口缩小了，费用却可能上升？

*The authors measured decode throughput on open-weight models and estimated retail costs for the two closed-weight models.*

论文实测了开放权重模型的解码吞吐量，再据此估算两款权重不公开的模型在小窗口下的价格。以 GPT 在 SWE-bench Verified 上的结果为例，同一组用量按两套价格计算，会得到相反的费用变化。[附录 C 表 3，PDF 第 22 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=22)

| 指标 | FHA | EoCC 16K / 12K |
|---|---:|---:|
| 解决率 | 84.4% | 84.6% |
| 每任务压缩次数（中位数 / 最大值） | 0 / 0 | 2 / 61 |
| 每任务对话总长度（中位数 / 最大值，K） | 18 / 173 | 26 / 605 |
| 整项基准新增输入 / 缓存输入 / 输出（百万 token） | 16.4 / 100.2 / 3.1 | 19.7 / 45.8 / 5.3 |
| 按标准单价计算的名义零售成本（美元） | 167.68 | 203.12 |
| 优化后零售成本估算值（美元） | 167.68 | 40.62 |

**总长度（total length）**把一个任务各段对话结束时的长度相加，因而能达到 605K。计费要另看所有调用的三类 token 用量。缓存输入减少，但新增输入和更贵的输出都增加了。按论文采用的每百万 token 分别为 4、0.40、20 美元的标准单价，整项基准的名义成本反而增加了 35.44 美元。

**40.62 美元从何而来？** 附录 B 的估算分成两步。

1. **实测吞吐量。** 作者在 H100 上启用前缀缓存，每个请求生成 1,024 个 token，改变并发数，取没有 KV 缓存抢占时的峰值总解码吞吐量。窗口从 256K 缩到 16K，GLM 5.2、Kimi K2.6、Qwen 3 Coder Next 的吞吐量分别升至原来的 3.6、5.6、7 倍。固定硬件和时租，按吞吐量反推每百万输出 token 的成本。[§2.5 图 4，第 8 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=8) · [§1 图 1，第 1 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=1)
2. **假设单价随窗口下降。** 作者将上述三个模型的 16K 与 256K 成本比取平均并四舍五入，得到 0.20。为权重不公开的模型估算价格时，16K 及以下按标准价的 20% 计算，再到各模型的参考窗口线性插值，三类 token 的单价比例保持不变。于是上表的 203.12 × 0.20 ≈ 40.62 美元。图 5 的节省倍数取两组优化后零售成本估算值之比，这个约 4.1 倍的差距取决于定价假设。[附录 B 式（1）–（3），第 20 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=20) · [式（4），第 21 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=21)

本地实验测的是另一项指标。作者在 DGX Spark 上一次运行一个请求，逐步加长输入，观察接下来 1,024 个 token 的平均间隔和设备内存占用。几个模型在长输入下的 token 间延迟约为短输入时的两倍。单请求的生成速度和云端并发吞吐量都无法直接给出 Agent 完成整项任务要花多久。[§1 图 2，第 2 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=2) · [§2.5，第 8 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=8)

中英文对读可在[中文译文](../../agent-compact/you-dont-need-long-context/你不需要长上下文-3.0.md)查第 2.4.1、2.5、3、5 节与附录 B–D，图表编号与原文一致。依赖精确历史的任务另见[压缩质量与历史依赖](quality.md)，以完整输入为基线的实验另见[长输入与选择性读取](selective-reading.md)。
