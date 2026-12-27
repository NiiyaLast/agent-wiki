# Agent 如何用短上下文完成长任务？

**交接时，框架保留原始任务，模型写清当前进展、意图、下一步计划、关键证据或其位置，以及任务的完成条件。** 新对话拿到原任务和这份摘要就能继续工作。遇到必须核对历史细节的任务，作者另提了一种补救办法，把完整记录保存在对话外，供 Agent 按需查阅。见 [§2.4.1，PDF 第 7 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=7)、[附录 A，第 20 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=20) 和 [§3.1，第 10 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=10)。

**交接摘要具体怎么写？** [交接信息如何组织](handoff.md)从附录 A 的选材原则出发，对照附录 G 两套框架怎样记录进度、证据和剩余计划。[压缩提示词中英对照](compaction-prompts.md)列出两份压缩提示词，以及 `mini-agent` 接续任务时使用的系统提示词和用户提示词（PDF 第 20、30–31 页）。

在 NVIDIA《You don’t need long context》测试的六项长程基准上，两款权重不公开的前沿模型 Claude Opus 4.5 和 GPT 5.6 Sol 按阈值压缩后，准确率通常能接近或达到保留完整历史时的水平。开放权重模型中有明显例外。上下文总上限为 16K、压缩阈值为 12K 时，Qwen 3 Coder Next 在 SWE-bench Verified 上的解决率从 53.0% 降至 3.6%。见 [§3，PDF 第 9–10 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=9) 和 [附录 D 表 9，第 24 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=24)。

*A handoff carries the original task, the agent’s intent and next steps, key evidence, and completion criteria. Threshold-based compaction broadly preserved accuracy for the two closed-weight frontier models tested, but some open-weight models suffered large losses.*

## 同一个任务，下一次行动时模型能看到什么？

| 方式 | 模型看到的内容 | English summary |
| --- | --- | --- |
| 完整历史累积 FHA（基线） | 同一段对话里保留每次行动和环境反馈。 | Full-History Accumulation keeps every action and observation in one conversation. |
| 对话结束时压缩 EoCC | 超过阈值后，模型写下限长的状态摘要。新对话沿用系统提示词，接收原始任务和摘要。 | End-of-Conversation Compaction starts a fresh conversation with the task and a bounded state summary once the history crosses a threshold. |
| 单动作压缩 SAC | 每段对话只执行一个环境动作。模型看到结果后更新语义状态，下一段对话从任务和新状态开始。 | Single-Action Compaction updates the semantic state after each action and observation. The next conversation receives the task and updated state. |

三种方式见 §2.4.1 图 3（PDF 第 7 页，译文第 156–170 行）。[长对话如何压缩与接续](mechanism.md)解释了为什么触发压缩时还要留出一段空间。

## 如果下一步要查第 *i* 次抛硬币的结果呢？

论文用这个问题说明压缩的局限。工具不断抛硬币，而可用于压缩的 token 预算固定。序列足够长时，单靠摘要就无法保证答对任意一次的结果。作者提出，框架可以另存所有消息，让 Agent 在需要时查回那次工具响应。这样，回忆历史就变成了从长文档中查找信息（§3.1，PDF 第 10 页，译文第 206–218 行）。

*Compaction loses information. An agent may still need to look up a past observation, even when it can work without the full history in context.*

- **哪些信息一旦丢失就会妨碍接手？** [压缩质量与历史依赖](quality.md)讨论如何判断摘要是否足够。
- **原始材料本来就很长，第一轮要读多少？** [长输入与选择性读取](selective-reading.md)说明 Agent 如何按需读取文件，必要时再压缩对话。
- **缩短上下文会影响准确率吗？成本又是怎么算的？** [长程任务的实验结果与成本](evidence.md)对照不同模型的实验结果，区分峰值上下文、总用量和估算成本。

## 工程实践

连续交互中，改写历史还会影响缓存和等待时间。可对读 camelAI 的[工具结果清理算例](../engineering-practice/context-layers.md)与[空闲压缩案例](../engineering-practice/compaction-timing.md)。两篇博客按各自的工作负载估算费用，未沿用本专题的论文基准。

## 中英对读

对照 [英文原文 PDF](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf) 与 [中文译文 3.0](../../agent-compact/you-dont-need-long-context/你不需要长上下文-3.0.md)。长输入的文件读取方式见 §2.4.2（第 7 页，译文第 172–174 行），实验结论与适用范围见 §6（第 15 页，译文第 287–293 行）。有歧义时以英文原文为准。

[维护日志](log.md)
