# 长输入与选择性读取

[首页](index.md) · [长对话压缩机制](mechanism.md) · [压缩质量与历史依赖](quality.md) · [长程实验证据](evidence.md)

**选择性读取决定哪些原文进入对话，压缩决定对话过长时把哪些状态带到下一段。** Agent 可以搜索整份文档，只取回几段证据就答完题。即使框架启用了压缩，这道题的压缩次数也可以是零。

*Selective input reading limits what enters the conversation. Compaction is a fallback when the conversation grows too long.*

## 从文件里取证，什么时候才要压缩？

论文把长输入存成环境中的文本文件。LongBench v2 提供一份文档，LOONG 和 AA-LCR 提供多份。初始任务消息给出问题和文件信息。此后，读哪份文件、查哪个词、补读哪几行，都成为 `mini-agent` 的环境动作。这样，长输入任务就转化为一系列相互依赖的动作，即长程任务（long-horizon task）。

1. **定位。** 根据问题中的实体、数字或主张，用 `grep -n` 找到匹配行。命令可以扫描全文，模型只看到工具返回的片段。需要扩大搜索范围时，可用 `doc-syn` 查找检索词变体。
2. **核实。** 用 `doc-read` 按字符偏移或行号补读前后文，判断命中内容能否支持答案。工具默认读 6,000 个字符，硬上限为 8,000 个字符。这里计的是字符，对话阈值计的是 token。
3. **按需交接。** 动作和返回结果逐步累积。以对话结束时压缩（End-of-Conversation Compaction，EoCC）为例。[附录 F 表 11（PDF 第 27 页）](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=27)采用 **16K / 12K** 配置，当前对话超过 12K token 才触发压缩，16K 是为压缩回合留出空间后的上下文总上限。模型在当前对话中写下任务状态，框架带着原任务和压缩状态另开对话，继续查证。

出处见 [§2.4.1–2.4.2，PDF 第 7 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=7) 和 [附录 E、E.1，PDF 第 25 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=25)。[中文译文](../../agent-compact/you-dont-need-long-context/你不需要长上下文-3.0.md)对应“如何处理长对话上下文”“如何处理长输入”和“提供给智能体的指令”。

## 在 LOONG 中，哪篇论文引用了 OpenMoE？

题目问三篇论文之间的引用关系，文件合计约 13.8 万字符。附录 E.2 节选了两次操作，分别回答“哪里有引用”和“谁在引用”。

| 动作 | 返回的证据 | 能确认什么 |
| --- | --- | --- |
| `grep -rn -i -E "OpenMoE" doc02.txt doc03.txt` | `doc02.txt` 第 279 行列出了 OpenMoE 的参考文献条目 | 找到了引用所在的文件 |
| `doc-read doc02.txt --start 0 --chars 1000` | 这份文件共 44,964 个字符，开头 1,000 个字符中出现论文标题 *Lory: Fully Differentiable Mixture-of-Experts for Autoregressive Language Model Pre-training* | 确认是 Lory 引用了 OpenMoE |

这里的 1,000 个字符只指这次补读。原文省略了中间的核查步骤，不能用它估算整题的阅读量或压缩次数。

出处见 [附录 E.2，PDF 第 25–26 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=25)的[例 2，PDF 第 26 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=26)。译文对应 E.2“跨论文搜索，再核实命中的是哪篇论文”。

## 七项基准上，哪些任务真的压缩了？

§4 的完整输入基线（full-input baseline）按基准要求把全文放进对话，全程不压缩。实验组从文件选择性读取，并启用 EoCC。两组同时改变了输入方式和历史管理方式，因此不能把分数变化全部归给压缩。

下表每项基准选一组配置。得分列均为**完整输入基线 → 选择性读取并启用 EoCC**，单位为 %。压缩次数只列实验组，按每题的**均值 / 中位数 / 最大值**汇总。Opus 指 Claude Opus 4.5，GPT 指 GPT 5.6 Sol。

| 基准与指标 | 总上限 / 阈值 | Opus 得分 | GPT 得分 | Opus 压缩次数 | GPT 压缩次数 |
| --- | --- | ---: | ---: | ---: | ---: |
| LongBench v2 准确率 | 16K / 12K | 68.0 → 67.6 | 70.8 → 72.6 | 1.4 / 1 / 9 | 0.1 / 0 / 3 |
| LOONG 平均分 | 16K / 12K | 70.1 → 79.3 | 79.3 → 82.7 | 1.4 / 1 / 46 | 2.0 / 0 / 61 |
| AA-LCR 准确率 | 16K / 12K | 65.0 → 84.0 | 82.0 → 83.0 | 0.5 / 0 / 6 | 0.3 / 0 / 3 |
| NIAH 准确率 | 48K / 36K | 60.0 → 100.0 | 80.0 → 100.0 | 0 / 0 / 0 | 0 / 0 / 0 |
| RULER 平均召回率 | 16K / 12K | 62.5 → 95.7 | 65.5 → 96.4 | 0.0 / 0 / 7 | 0.0 / 0 / 2 |
| Counting-Stars 完全匹配率 | 16K / 12K | 65.1 → 81.2 | 76.6 → 81.2 | 0 / 0 / 0 | 0 / 0 / 0 |
| BABILong 准确率 | 16K / 12K | 67.1 → 92.0 | 70.7 → 94.0 | 0.0 / 0 / 1 | 0 / 0 / 0 |

**判断是否发生过压缩，要看最大值。** NIAH 和 Counting-Stars 上，两个模型都没有压缩过。作者认为，NIAH 的问题与目标句或其常用同义词有较直接的词语重合，方便检索。RULER 的压缩次数均值按表中精度显示为 0.0，但两个模型单题最多分别压缩了 7 次和 2 次。LOONG 上 GPT 的中位数为 0，平均每题压缩 2.0 次，最多达 61 次。

**短上下文也有代价。** 在 LongBench v2 上，Opus 准确率降低 0.4 个百分点。GPT 准确率提高 1.8 个百分点，但整项基准按标准费率计算的名义零售成本从 79.20 美元升至 90.20 美元。图 6 所示的 4.4 倍节省采用优化后零售成本估算值 18.04 美元，其中计入了用较小窗口提供推理服务的预期收益。

出处见 [§4 图 6，PDF 第 11–12 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=11)、附录 F [表 11–12，PDF 第 27 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=27)、[表 13–15，PDF 第 28 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=28) 和 [表 16–17，PDF 第 29 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=29)。译文对应第 4 节图 6 及附录 F“长输入任务详细结果”各同号表。

## 窗口上限是 16K，为什么对话总长度能超过 100K？

图 7 中，Opus 在 LongBench v2 上采用 16K / 12K 配置，仍有点落在 100K 以上。**上下文峰值（peak length）看一题中最长的一段对话，对话总长度（total length）把各段最终长度相加。** 16K 限制前者，图 7 的纵轴画的是后者。图 8 对 LOONG 的 1,600 道题采用 48K / 40K 配置，纵轴口径相同。

两图中，多数题目的对话总长度没有随文档长度成比例增长，也有少数题目需要更长的对话。由此能得出的结论是，单凭输入规模无法判断解题需要多大的上下文窗口。实验没有证明所有任务都只需少量证据。

出处见 [§2.4.1，PDF 第 7 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=7)、[§4 图 7，PDF 第 12 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=12) 和 [图 8 及 RQ2 小结，PDF 第 13 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=13)。译文对应“上下文长度的度量”和第 4 节图 7、图 8 及末段。
