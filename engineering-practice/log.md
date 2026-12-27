# 工程实践维护日志

[工程实践目录](index.md) · [知识库总目录](../index.md)

## 2026-12-27 首次收录

按实际问题整理 Illiana Reed 在 camelAI Engineering 发表的三篇文章。

| 发布日期与原文 | 收录页 | 本次核对 |
| --- | --- | --- |
| 2026-12-04 [When to Compact AI Agent Context](https://camelai.com/blog/when-to-compact-ai-agent-context) | [压缩时机](compaction-timing.md) | 对照缓存时效、长度阈值和手动操作，注明 30 轮费用表的计量歧义 |
| 2026-12-05 [Prompt Caching vs Tool Clearing vs Context Compaction vs Agent Memory](https://camelai.com/blog/compaction-vs-tool-clearing-vs-agent-memory) | [工具结果与缓存](context-layers.md) | 复算第 8 至 15 轮的缓存读取、写入和重写费用 |
| 2026-12-06 [How to Persist LangChain & LangGraph Agent Memory Across Restarts](https://camelai.com/blog/persist-langchain-agent-memory-across-restarts) | [重启恢复](restart-recovery.md) | 区分线程恢复与跨线程取用，保留四类故障及迁移限制 |

与[上下文压缩](../agent-compact/index.md)和[智能体记忆](../agent-memory/index.md)专题互链。读者可从[实践目录](index.md#一份报告从生成到恢复)查看贯穿三个问题的报告示例。

**待验证。** 不同缓存策略下怎样选择压缩时机，改动后对任务正确率有何影响，进程中断后能否恢复文件并避免重复操作。本站未运行这些产品或复现生产负载。
