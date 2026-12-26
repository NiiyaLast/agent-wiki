# Agent 压缩时保留什么，如何组织？

[首页](index.md) · [压缩提示词中英对照](compaction-prompts.md) · [长对话如何压缩与接续](mechanism.md) · [压缩质量与历史依赖](quality.md)

**按接下来的工作选材。** 框架把原任务带进新对话。模型用一份简短的交接摘要（handoff recap）说明工作到了哪一步、下一步打算做什么、理由和依据是什么、还差什么才能完成。拿不准一条记录值不值得留时，可以想想，少了它，接手者会不会选错下一步，或误以为已经完成？

*The harness carries the original task forward. The model writes a brief for the work ahead, linking progress and evidence to the next action and the conditions for completion.*

## 先从任务拆解和完成要求倒推

作者发现，普通摘要容易给反复出现的片段过多篇幅，哪怕它们已与后续工作无关。附录 A 归纳了实验中最能保住任务准确率的三类交接内容。

1. **原任务（input task）。** 逐字或近乎逐字保留任务，接手者可以回到原要求核对目标。
2. **当前工作、意图和紧接着的步骤（current occupation, intentions, and planned next steps）。** 交代停在何处、这一步想解决什么、接下来准备怎么做。
3. **后续执行直接需要的产物（artifacts）。** 包括从原任务拆出的整体计划（3a，decomposed plan）、逐项说明何时算完成的要求清单（3b，list of requirements），以及与这两者有关的事实或指向相应产物的线索（pointers to artifacts）。

读 3a 和 3b 时，可以用两个问题筛选材料。对照**计划**，这条事实能帮接手者决定下一步做什么吗？对照**完成要求**，它能帮接手者判断任务是否已经完成吗？同一条事实可能同时回答两个问题。附录 A 没有要求把证据分成两栏。

据 [附录 A，PDF 第 20 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=20)（[译文第 453–465 行](../../agent-compact/you-dont-need-long-context/你不需要长上下文-3.0.md#L453-L465)）。

## 两份压缩提示词如何安排这些内容？

作者在所考察的各类工作流中沿用了附录 A 的结构，但两份提示词的分项并不一一对应。下表左栏按交接用途归纳，后两栏保留各自的原编号和英文关键词。

| 交接用途 | G.1 `mini-swe-agent`（六项） | G.2 `mini-agent`（四项） |
| --- | --- | --- |
| 对照目标与现状 | **1. Objective** 用一行写出要求得到的结果。 | **1. Current progress and best answer/result** 写进展和目前最好的答案或结果，区分已核实事实与假设。 |
| 留下证据与改动 | **2. Established facts** 写确切路径、相关符号或命令、观测值和重要错误或输出，区分观察与未经验证的想法。**3. Applied changes** 逐个列出改动或新建的文件、改动内容及是否已验证。 | **2. Relevant evidence** 给出确切数值和来源位置。若有改动，一并写明路径与验证状态。 |
| 交代哪些做法有用 | **4. Verification** 写实际执行的具体检查、结果、失败、障碍及变通办法。**5. Dead ends** 标出已经失败且不应重试的办法。 | **3. What was solved, what worked** 写已解决的问题、有效办法、未解决的问题、失败做法和已试过的有用命令。 |
| 指明如何继续 | **6. Remaining plan** 按执行顺序列出未完成的子目标、紧接着的命令或编辑，以及完成条件。 | **4. Remaining plan** 与 G.1 第 6 项措辞相同。 |

G.1 开头问“要求得到什么”，G.2 开头问“目前得到什么”。两者都以剩余计划收尾，把附录 A 的整体计划落实到还要执行的部分，并把完成条件放在下一步旁边。附录 A 提到的意图可以通过子目标与下一步的关系表达，两份提示词都未单列 `intentions` 字段。

**文件已改，检查却失败了。** 按 G.1，改动本身记在第 3 项，第 4 项写清哪项检查失败、遇到了什么障碍。只有已知不应重试的办法才列入第 5 项。这样接手者能区分“改过文件”“做过检查”和“检查通过”，也能看出哪些问题仍要处理。

**关键输出被截断。** 两份提示词都要求在摘要里写出一条范围明确、能取回缺失部分的命令，留待接手后执行。G.2 还明确禁止虚构观察结果。已经看到的数值可以连同来源写作证据，尚未看到的部分留待补查。

据 [附录 G.1，PDF 第 30 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=30)（[译文第 847–873 行](../../agent-compact/you-dont-need-long-context/你不需要长上下文-3.0.md#L847-L873)）及 [G.2 压缩提示词，PDF 第 30–31 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=31)（[译文第 912–931 行](../../agent-compact/you-dont-need-long-context/你不需要长上下文-3.0.md#L912-L931)）。完整措辞见[压缩提示词中英对照](compaction-prompts.md)。

## 原任务要保留，为什么 G.2 又要求别抄全文？

图 3 把原任务和压缩结果画在新对话同一条用户消息的不同区块。以按阈值压缩（EoCC）为例，交接分三步。

1. **框架发出指令。** 在当前对话末尾追加一条用户消息（compaction nudge），要求模型暂停工作，只写简明摘要，不调用工具。
2. **模型写出状态。** 模型用助手消息交回摘要（recap）。它依据当前对话中的观察与进展，按压缩提示词选择后续所需的信息。
3. **框架开启新对话。** 沿用系统提示词，重新提供原任务和压缩状态。G.2 的用户提示词开头有 `task`，文档清单属于 `input_details`，末尾才是含摘要的 `recap_section`。因此模型可以遵守 G.2 的要求，在摘要里省去任务全文和整份文档清单，同时保留附录 A 所说的原任务。

据 [§2.4.1 图 3，PDF 第 7 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=7)（[译文第 156–168 行](../../agent-compact/you-dont-need-long-context/你不需要长上下文-3.0.md#L156-L168)）和 [附录 G.2，PDF 第 30–31 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=30)（[译文第 875–931 行](../../agent-compact/you-dont-need-long-context/你不需要长上下文-3.0.md#L875-L931)）。

## 哪些是写摘要的指令，哪些会交给下一段对话？

下表按使用位置重排附录 G 的 12 个变量。表中前三项出现在两份压缩提示词里，指导模型写摘要。其余各项按 G.2 所示的系统提示词、用户提示词及其内部结构列出。

| 位置 | 变量 | 框架在这里提供什么 |
| --- | --- | --- |
| 压缩提示词开头，重置说明之后 | `persistence` | 说明哪些文件和环境状态跨对话仍可用，哪些信息必须写进摘要。 |
| 压缩提示词的编号清单之后 | `handoff_details` | 补充指定要保留的证据、输入覆盖情况、计算或实现进度。 |
| 压缩提示词末尾 | `submission_reminder` | 提醒完成前须做的检查，以及摘要中须保留的完成规程。 |
| 系统提示词 | `command_rules` | 规定工作回合的 Bash 调用次数和 shell 执行方式。 |
| 系统提示词 | `context_instructions` | 说明怎样从压缩状态继续、怎样在另开对话前再次压缩。不采用压缩时为空。 |
| 用户提示词的 `<task>` 内 | `task` | 原问题或任务，包括答案选项和输出要求。 |
| 用户提示词的任务之后 | `input_details` | 源文件名、文档清单、大小、工作目录等元数据。 |
| 用户提示词的 Available tools | `tools` | 可用命令、参数和可取回的文本量限制。 |
| 用户提示词的 How to work | `work_instructions` | 收集证据的流程、计算、验证要求和允许的改动。 |
| 用户提示词的 Submission | `submission_instructions` | 标记任务完成的确切命令及答案或产物的格式。 |
| 用户提示词末尾 | `recap_section` | 先放继续执行的指令，再放压缩状态。不采用压缩时为空。 |
| `recap_section` 内部 | `recap` | 启用压缩时，初始内容简述此前尚未开展工作。后续由框架插入上一段对话中模型写出的摘要。模板没有单独的 `{recap}` 占位符。 |

只留产物位置是否够用，要先看 `persistence` 说明的可用范围。如果接手后已无法访问产物，单靠路径就找不回其中的事实。提交也分两处看，工作时依 `submission_instructions` 执行，交接时依 `submission_reminder` 保留必要的检查和完成规程。

附录 G 给出的是模板概要。表中的变量不等于模型要逐一填写的摘要栏位。除 G.1 要求目标写一行外，两份提示词都只要求摘要简明，未指定统一字数或 token 数，也未列出各任务的实际变量取值。

据 [附录 G 模板，PDF 第 30 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=30)和 [G.2 续页及变量表，PDF 第 31 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=31)（[译文第 843–946 行](../../agent-compact/you-dont-need-long-context/你不需要长上下文-3.0.md#L843-L946)）。
