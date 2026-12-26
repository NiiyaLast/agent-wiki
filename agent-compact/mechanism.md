# 长对话如何压缩与接续

[首页](index.md) · [压缩质量与历史依赖](quality.md) · [长输入与选择性读取](selective-reading.md) · [实验证据](evidence.md)

Agent 刚收到一条命令的结果，下一步还能看到哪些历史？**FHA 一直保留原始记录，EoCC 等对话超过阈值再交接，SAC 每做一个动作就交接。** 后两种都让模型在当前对话中写出下一步所需的状态，再由运行框架（harness）带着原任务和这份状态另开对话。

*FHA keeps the full history. EoCC and SAC carry the task and a compact state into a fresh conversation, either at a length threshold or after each action.*

## 三种方式共用什么

长程任务（long-horizon task）的后续动作依赖前面得到的观察、产物或决策。论文用 `mini-swe-agent` 处理软件工程和终端任务，用 `mini-agent` 处理其余基准。两者沿用同一个 ReAct 循环。用户先给出任务，模型每次发起一个 Bash 动作，框架把动作及其结果追加到对话。结果包括标准输出、返回码和执行错误。

一次推理步骤（inference step）指调用一次模型。模型这次能读到的全部 token 构成输入上下文（input context）。一段对话可以包含多次推理，一项任务也可以跨越多段对话。下表按论文图 3 对照。

| 管理方式 | 何时压缩 | 执行下一步时模型能看到什么 |
| --- | --- | --- |
| 完整历史累积（Full-History Accumulation，FHA） | 从不压缩。两个框架的默认基线 | 同一段对话中的所有动作和观察，全程不删改历史 |
| 对话结束时压缩（End-of-Conversation Compaction，EoCC） | 当前对话超过预设长度阈值 | 交接前逐条累积的历史。交接后从原任务和压缩状态继续 |
| 单动作压缩（Single-Action Compaction，SAC） | 每执行一个环境动作并观察结果后 | 新对话拿到原任务和更新后的语义状态，几乎不带旧对话记录 |

![三种方式如何累积历史、触发压缩和开启新对话](../../agent-compact/you-dont-need-long-context/figures/fig3.png)

[论文 §2.4.1 图 3，PDF 第 7 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=7)。从左到右依次为完整历史累积（FHA）、对话结束时压缩（EoCC）和单动作压缩（SAC）。

术语和框架见 [§2.1，PDF 第 3–4 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=3) 和 [§2.4，PDF 第 6 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=6)。

## EoCC 在什么时候结束一段对话

图 3 用 *compact at the threshold* 概括 EoCC。这里的“结束”指当前这段对话结束，任务仍可继续。以表 2 的 **24K / 18K** 为例，前者是上下文总上限（total context limit），后者是压缩阈值（compaction threshold），单位均为 token。

1. 框架先按 FHA 累积历史。对话上下文长度超过 18K 时，框架在**当前对话**末尾追加一条用户消息，要求模型暂停工作，写一份简短、与任务相关的交接摘要（handoff recap）。这个回合不调用工具。
2. 较高的 24K 上限为压缩回合留出空间。若到达上限仍未完成压缩，当前对话就会终止。两个数的差额并不代表摘要的固定长度。
3. 压缩成功后，框架沿用系统提示词，在新对话中提供原任务和压缩结果。再次超过阈值时，模型根据上次交接和新增记录重新写出状态。框架只传递最新一份摘要，无须逐份追加历次摘要。

出处见 [§2.4.1 图 3 中栏，PDF 第 7 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=7)、[§5 表 2，PDF 第 14 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=14) 和 [附录 G.1–G.2，PDF 第 30–31 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=30)。

## SAC 如何在动作之间更新状态

图 3 右栏用 *compact after every action* 概括 SAC。这一栏的前两列都标作 **Conversation 1**，第二列展示的是同一段对话在收到工具结果后如何更新状态。

1. **执行动作。** 模型读入系统提示词、原任务和当前语义状态（current semantic state），发起一次工具调用，接收工具响应。
2. **更新状态。** 框架在这段对话中追加压缩提示（compaction nudge）。模型能同时看到旧状态、刚才的动作及其结果，据此写出更新后的语义状态（updated semantic state）。
3. **接续任务。** 框架丢弃这段对话，为下一个动作另开对话。更新后的状态成为新一轮的当前状态。

因此，“单动作”限制的是每段对话中的环境动作次数。写出状态仍需要一个模型回合。第 5 节在 `mini-swe-agent` 上测试这一管理方式，底层框架、模型和任务环境保持不变。

出处见 [§2.4.1 图 3 右栏，PDF 第 7 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=7) 和 [§5，PDF 第 14 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=14)。

## 原任务、交接摘要和环境各保留什么

图 3 中，框架在**当前对话末尾**以用户消息发出压缩提示（compaction nudge），模型以助手消息写回摘要。附录 G.1 给出 `mini-swe-agent` 达到阈值时收到的这条提示。G.2 列出 `mini-agent` 的压缩提示，还展示了**新对话开头**的系统消息和用户消息。四份模板见[压缩提示词中英对照](compaction-prompts.md)。

| 模板字段 | 接续时的作用 |
| --- | --- |
| `task` | 框架单独提供原任务，因此 G.2 要求模型在摘要中避免复述整个任务或文档清单 |
| `recap`、`recap_section` | 开启压缩时，初始摘要简述此前尚未开展工作。之后，框架将上一段的摘要放在继续执行的指令后，随用户消息一起交给模型 |
| `context_instructions` | 系统提示词说明如何接续、如何在另开对话前再次压缩。未启用压缩时，该字段和 `recap_section` 均为空 |
| `persistence` | 压缩提示词说明哪些文件和环境状态跨对话仍可用，哪些信息必须写进摘要。具体能保留什么取决于任务环境 |

附录 A 强调尽量逐字保留原任务。上表中，框架已把任务单独交给模型，摘要可以集中写后续需要的状态。两套提示词怎样把这些内容分成六项和四项，见[交接信息如何组织](handoff.md)。若接手者还需要查回某一次观察，见[压缩质量与历史依赖](quality.md)。

出处见 [附录 A，PDF 第 20 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=20)、[附录 G.1–G.2 模板，PDF 第 30–31 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=30) 和 [附录 G.2 变量表，PDF 第 31 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=31)。

## 从 SAC 实验到 SSSM 设想

第 5 节验证了现有模型能否在每个动作后交接。第 5.1 节进一步提出**语义状态空间模型（Semantic State Space Model，SSSM）**，设想通过后训练让模型学会读懂自然语言状态、推理下一步、执行一个动作、记录结果，再把推理结论、动作决策和结果写回状态，让另一个独立的推理实例接手。

作者把这种跨回合、可解释的自然语言状态与状态空间模型（SSM）在相邻 token 生成之间传递的黑箱神经网络状态作比较。SSSM 能否提高训练数据效率、达到完整历史模型的表现，仍属作者推测。表 2 报告的是 SAC 等运行方式的[实验证据](evidence.md)。

出处见 [§5 表 2、§5.1，PDF 第 14–15 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=14) 和 [§6，PDF 第 15 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=15)。中文对照见[译文 3.0](../../agent-compact/you-dont-need-long-context/你不需要长上下文-3.0.md) 的对应章节。
