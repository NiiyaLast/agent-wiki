# 附录 G 的压缩提示词中英文对照

[首页](index.md) · [长对话如何压缩与接续](mechanism.md) · [交接信息如何组织](handoff.md) · [压缩质量与历史依赖](quality.md)

两份压缩提示词都要求 Agent 暂停手头的工作，只写一份简明的交接摘要（handoff recap）。[附录 G](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=30)（[译文第 843–845 行](../../agent-compact/you-dont-need-long-context/你不需要长上下文-3.0.md#L843-L845)）给出的是带占位符的模板。下文保留框内全文，花括号中的变量留待具体任务填入。

## G.1　mini-swe-agent 压缩提示词（Compaction prompt）

[PDF 第 30 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=30) · [译文第 847–873 行](../../agent-compact/you-dont-need-long-context/你不需要长上下文-3.0.md#L847-L873)

G.1 明确说明，一旦达到压缩阈值，框架就把这段提示词作为一条用户消息发给模型。

**英文原文**

```text
Stop work. Write only a concise handoff recap; do not run commands or call tools.
The conversation will reset to the system prompt, task, and this recap.
{persistence}

Record:
1. Objective - one line describing the required result.
2. Established facts - exact paths, relevant symbols or commands, observed values,
   and important errors/output. Separate observations from unverified ideas.
3. Applied changes - each changed/created file, what changed, and whether verified.
4. Verification - exact checks run, outcomes, failures, obstacles, and workarounds.
5. Dead ends - failed approaches that should not be repeated.
6. Remaining plan - outstanding subgoals, in execution order; the immediate next
   command or edit; and the condition for completion.

{handoff_details}

If needed output was truncated, give a narrow command to retrieve it.
{submission_reminder}
```

**中文对照**

```text
停止工作。只写一份简明的交接摘要，不要运行命令或调用工具。
对话将重置，只保留系统提示词、任务和这份摘要。
{persistence}
请记录以下内容。
1. 目标。用一行描述要求得到的结果。
2. 已确认的事实。写明确切路径、相关符号或命令、观察到的值，以及重要错误或输出。
   区分观察结果和未经验证的想法。
3. 已应用的改动。逐一列出改动或创建的文件、改动内容，以及是否已验证。
4. 验证。写明确切执行了哪些检查、结果如何、有哪些失败、障碍和变通办法。
5. 死路。哪些办法已经失败，不应重试。
6. 剩余计划。按执行顺序列出尚未完成的子目标、紧接着要运行的命令或要做的编辑，
   以及任务完成的条件。

{handoff_details}

如果所需的输出遭到截断，给出一条限定检索范围的命令来取回它。
{submission_reminder}
```

## G.2　mini-agent 压缩提示词（Compaction prompt）

[PDF 第 30 页末](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=30) 至 [第 31 页顶部](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=31) · [译文第 912–931 行](../../agent-compact/you-dont-need-long-context/你不需要长上下文-3.0.md#L912-L931)

**英文原文**

```text
Stop work. Write only a concise handoff recap; do not call tools.
The conversation will reset, and the system prompt, task, and recap will be
provided again. {persistence}

Preserve what your next stretch needs:
1. Current progress and best answer/result, separating verified facts from assumptions.
2. Relevant evidence with exact values and source locations; changes already made,
   if any, with paths and verification status.
3. What was solved, what worked, what remains unresolved, what failed, and useful commands already tried.
4. Remaining plan - outstanding subgoals, in execution order; the immediate next
   command or edit; and the condition for completion.

{handoff_details}

If important output was truncated, name a narrow command to retrieve the missing
part. Do not invent observations or repeat the full task or document manifest.
{submission_reminder}
```

**中文对照**

```text
停止工作。只写一份简明的交接摘要，不要调用工具。
对话将重置，届时会重新提供系统提示词、任务和摘要。{persistence}

保留下一个工作阶段所需的内容。
1. 当前进展和目前最好的答案或结果。区分已核实的事实与假设。
2. 相关证据，包括确切数值和来源位置。如已做改动，写明路径和验证情况。
3. 解决了什么，哪些办法有效，还有哪些问题没解决，哪些办法失败了，
   以及已经试过的有用命令。
4. 剩余计划。按执行顺序列出尚未完成的子目标、紧接着要运行的命令或要做的编辑，
   以及任务完成的条件。

{handoff_details}

如果重要输出遭到截断，写出一条限定检索范围的命令来取回缺失部分。
不要虚构观察结果，不要复述完整任务或整份文档清单。
{submission_reminder}
```

## G.2　mini-agent 执行任务时的提示词

以下两段用于执行任务，均不属于压缩指令。系统提示词说明如何工作，用户提示词提供任务和输入。采用压缩时，`{recap_section}` 会带上继续执行的指令与交接摘要。初始的 `recap` 只用一句话说明此前尚未开展工作。不采用压缩时，`{recap_section}` 为空。G.1 只列出压缩提示词，未列出 mini-swe-agent 的完整系统提示词和任务模板。

### 系统提示词（System prompt）

[PDF 第 30 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=30) · [译文第 875–889 行](../../agent-compact/you-dont-need-long-context/你不需要长上下文-3.0.md#L875-L889)

**英文原文**

```text
You solve the supplied task by interacting with a computer through bash.
Work step by step: inspect relevant evidence, act, observe the result, and verify
that it meets the task’s requirements. Keep command output focused.

{command_rules}

{context_instructions}
```

**中文对照**

```text
你要通过 bash 与计算机交互，解决给定的任务。
一步步工作。查看相关证据，采取行动，观察结果，并验证结果是否满足任务要求。
让命令输出聚焦于相关内容。

{command_rules}

{context_instructions}
```

### 用户提示词（User prompt）

[PDF 第 30 页](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=30) · [译文第 891–910 行](../../agent-compact/you-dont-need-long-context/你不需要长上下文-3.0.md#L891-L910)

**英文原文**

```text
<task>
{task}
</task>

{input_details}

Available tools:
{tools}

How to work:
{work_instructions}

Submission:
{submission_instructions}

{recap_section}
```

**中文对照**

```text
<task>
{task}
</task>

{input_details}

可用工具：
{tools}

工作方法：
{work_instructions}

提交方式：
{submission_instructions}

{recap_section}
```

## 对照导读

**什么时候可以运行命令？** G.2 的系统提示词要求通过 bash 工作，`{command_rules}` 规定执行回合的调用要求。到了压缩回合，G.1 明令禁止运行命令或调用工具，G.2 明令禁止调用工具。如果重要输出遭截断，写下能取回缺失部分的命令，留给下一段执行。G.2 还要求交接摘要不得虚构观察结果，也不要复述完整任务或整份文档清单。

**哪些内容仍待填入？** [第 31 页变量表](../../agent-compact/you-dont-need-long-context/原文/2611.05306v1.pdf#page=31)（[译文第 933–946 行](../../agent-compact/you-dont-need-long-context/你不需要长上下文-3.0.md#L933-L946)）解释了各变量的用途，未给出每项任务实际填入的文本，例如哪些文件能跨对话保留、要补充哪些证据、用哪条命令提交。字段对照和变量说明见[交接信息如何组织](handoff.md)。

**排版说明。** 英文保留 PDF 框内的分行、缩进和标点，G.2 压缩提示词在 `{persistence}` 后接续第 31 页，略去页眉、页码和框线。中文照录本地译稿，保留译稿的分行和标点，未按英文重新断行。
