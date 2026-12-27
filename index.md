# Agent Wiki

## Agent 上下文压缩

NVIDIA《You don’t need long context》

[上下文压缩 Wiki 目录](agent-compact/index.md) · [压缩提示词中英对照](agent-compact/compaction-prompts.md)

- [长对话如何压缩与接续](agent-compact/mechanism.md) — 比较保留完整历史、对话结束时压缩和每次动作后压缩三种做法。
- [交接信息如何组织](agent-compact/handoff.md) — 看摘要如何记录进度、关键证据、下一步计划和完成条件。
- [压缩质量与历史依赖](agent-compact/quality.md) — 判断哪些历史细节需要保留，何时需要查回原始记录。
- [长输入与选择性读取](agent-compact/selective-reading.md) — 看 Agent 如何按需读取长文件。
- [长程任务的实验结果与成本](agent-compact/evidence.md) — 比较不同模型的准确率、上下文用量和估算成本。
- [维护日志](agent-compact/log.md) — 按日期查看本专题的更新。

[英文原文 PDF](agent-compact/sources/2611.05306v1/原文/2611.05306v1.pdf) · [中文译文 3.0](agent-compact/sources/2611.05306v1/你不需要长上下文-3.0.md)（含插图）

## Agent 权限控制

Zhou 和 Zhang《Rethinking Access Control for AI Agents: Recent Advances and Open Challenges》

Wei 和 Xiong《Access Control for Agentic AI: From Permissions to Effects》

Malik 等《Decentralized Granular Access Control for Agentic AI Systems in Critical Infrastructure》

[权限控制 Wiki 目录](agent-access-control/index.md) · [综合导读：一份费用摘要怎样才能发出去？](agent-access-control/topics/agent-access-control.md)

- **核心概念** — [任务授权与效果](agent-access-control/topics/concepts.md) · [最小特权规划与上下文决策权](agent-access-control/topics/planning-context.md)
- **方案与实践** — [现有方案与适用边界](agent-access-control/topics/solutions.md) · [生产运维中的分层授权](agent-access-control/topics/operations.md)
- **执行与委托** — [效果契约与跨边界执行](agent-access-control/topics/effect-enforcement.md) · [委托、共享预算与撤销](agent-access-control/topics/delegation-state.md)
- **评估与研究** — [如何评估授权是否有效](agent-access-control/topics/evaluation.md) · [待解决的问题与研究路径](agent-access-control/topics/open-problems.md)
- **中文译文** — [访问控制综述](agent-access-control/translations/2611.06764v2/index.md) · [从权限到效果](agent-access-control/translations/2611.40914v3/index.md) · [关键基础设施运维实践](agent-access-control/translations/2607.22611v1/index.md)
- [权限控制维护日志](agent-access-control/log.md) — 按日期查看本专题的更新。

[三篇论文的原文 PDF、译文与修订记录](agent-access-control/index.md#回查三篇论文) · [项目约定](agent-access-control/project-notes.md)

## Agent 记忆

Anthropic《智能体记忆的组成部分》

[智能体记忆 Wiki 目录](agent-memory/index.md) · [图 1 的七条层间箭头](agent-memory/记忆层级.md#图-1-的七条层间箭头)

- [记忆层级与上下文注入](agent-memory/记忆层级.md) — 看新会话会自动加载哪些记忆，哪些需要按需查找。
- [记忆笔记](agent-memory/记忆笔记.md) — 从游戏策略和数据库错题看哪些经验值得当场记下。
- [做梦](agent-memory/做梦.md) — 看 Claude 如何在会话间回查实录，纠正笔记里记错的地标。
- [维基与搜索](agent-memory/维基与搜索.md) — 比较哪些问题值得预先整理成维基，哪些直接搜索原始文件就能解决。
- [双语来源](agent-memory/来源.md) · [维护日志](agent-memory/log.md) — 按图号核对原文和译文，查看专题更新记录。

可在本专题直接查阅[中文译文与配图](agent-memory/sources/智能体记忆的组成部分.md)。

## Agent 工程实践

[按问题查找](engineering-practice/index.md) · [维护日志](engineering-practice/log.md)

首批收录 camelAI 关于上下文管理和重启恢复的三篇工程博客。

- [清掉旧工具结果，为什么输入费反而涨了？](engineering-practice/context-layers.md) — 比较入口过滤、提示缓存、旧结果清理与长期记忆，复算一次缓存重写的费用。
- [何时压缩上下文，才能少打断用户？](engineering-practice/compaction-timing.md) — 结合用户停顿和缓存时效安排压缩，在连续工具调用中保留完整的调用与结果。
- [LangChain 与 LangGraph 重启后，Agent 能从哪里继续？](engineering-practice/restart-recovery.md) — 分清线程检查点、跨线程记忆、工作区文件和外部操作的恢复条件。
