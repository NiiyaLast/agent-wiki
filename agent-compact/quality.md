# 压缩质量与历史依赖

[首页](index.md) · [长对话压缩机制](mechanism.md) · [实验证据](evidence.md) · [长输入与选择性读取](selective-reading.md)

**新对话开始时，Agent 知道下一步该做什么、依据在哪里、怎样才算完成吗？** 判断压缩（compaction）质量时，作者关心的是交接后能否保住任务准确率。即使摘要忠实概括了此前的工作，也可能漏掉下一步要用的关键事实。

*A useful handoff preserves what the agent needs next. Some tasks still require access to exact records from earlier steps.*

## 为什么普通摘要容易选错重点

作者在自主软件工程任务中尝试过生成摘要和删减消息，也试过处理整条执行轨迹，或只处理“上次压缩结果加上此后的新记录”。他们发现，模型做摘要时倾向于给各条事实相近的权重，又容易多写反复出现的片段。到了交接时，这些片段可能早已无关紧要。

附录 A 给出的筛选依据是**后续工作会用到哪些事实**。作者发现，在不同的压缩频率下，最能保住准确率的交接都包含三类信息。

1. **原任务**（input task）。逐字或近乎逐字保留用户交给 Agent 的任务。
2. **当前工作、意图和下一步**（current occupation, intentions, and planned next steps）。接手者需要知道眼下在做什么、为什么做、紧接着要做什么。
3. **后续执行直接需要的产物**（artifacts）。从整个任务拆出计划，列明判定任务完成的各项要求。对执行计划或核实验收要求有用的信息，要么直接写下，要么指出在哪份产物里可以查到。

*Across compaction frequencies, the most accuracy-preserving handoffs shared this structure.* 作者把同一结构用到了本文考察的每类工作流。仅凭这项观察，无法判断改变压缩频率会怎样影响准确率。附录 A 也没有报告逐项删去这些内容后的准确率变化。不同压缩方式下的任务表现见[实验证据](evidence.md)。

出处见 [附录 A，PDF 第 20 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=20) 和 [§3，PDF 第 10 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=10)。[中文译文](../../agent-compact/you-dont-need-long-context/你不需要长上下文-3.0.md)对应附录 A「怎样才算一次好的压缩？」第 2 段至末尾及第 3 节末段。

## 原任务要保留，摘要里还要抄一遍吗？

图 3 把原任务和压缩状态画在新对话的两个独立区块里。以 `mini-agent` 为例，框架把原任务放在 `task`，把上次交接摘要（handoff recap）放进 `recap_section`。这样，附录 A 要求的原任务仍在，附录 G.2 也就可以要求模型在摘要里省去任务全文和整份文档清单。

筛选证据时，先看 `persistence` 说明哪些文件和环境状态能跨对话保留。**如果关键输出被截断**，两份压缩提示词都要求写出一条范围明确、能取回缺失部分的命令，留给下一段执行。G.2 还明确禁止编造观察结果。两套框架如何区分事实与假设、记录验证结果和安排下一步，见[交接信息如何组织](handoff.md)。具体措辞见[压缩提示词中英对照](compaction-prompts.md)。

出处见 [§2.4.1 图 3，PDF 第 7 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=7)、[附录 G.1–G.2，PDF 第 30 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=30) 及 [G.2 续页与变量表，PDF 第 31 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=31)。译文对应图 3、附录 G 两段「压缩提示词」及末尾变量表。

## 哪些历史不能靠摘要恢复？

压缩是有损的（lossy）。上次摘要漏掉的观察，如果后来没有重新获得，就不会在下一次压缩时自行恢复。把旧摘要连同新记录再压缩，还可能丢掉更多信息。

**第 3.1 节用抛硬币说明这个限制。** 工具每次返回一次抛掷的结果。只靠容量固定的压缩状态，序列足够长时，总有一些结果留不下。若任务后来要查第 *i* 次正反面，而这条记录恰好已丢失，Agent 就无法可靠回答。这个思想实验说明，事先不知道会查哪一次时，固定预算无法保证答对任意一次查询。

作者提出让框架在对话之外逐条保存所有消息，并提供选择性读取工具（selective reading）。这样，查询第 *i* 次结果就成了[从长输入中定位证据](selective-reading.md)的问题。实验支持的是在所测长程任务上通常无须让全部历史常驻上下文。保留可查的完整记录是作者针对反例提出的方案，论文没有报告抛硬币回查实验。

**人参与指导时，哪些信息还可能用得上？** 附录 A 将这类软件工程工作流分为两个环节，Agent 自主执行任务，以及接收并理解人的指导性反馈（steering feedback）。反馈可能引出原计划之外的工作，先前指令里的用户偏好也可能重新变得关键。交接时还要考虑这些潜在需求。自主任务的准确率无法说明交接后保住了多少用户偏好。

出处见 [§3.1，PDF 第 10 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=10) 和 [附录 A 首段，PDF 第 20 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=20)。译文对应第 3.1 节「长程任务有时可能需要历史记录」和附录 A 首段。
