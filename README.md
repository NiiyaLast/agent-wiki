# Agent Wiki

[知识库总目录](index.md)收录 Agent 上下文压缩、权限控制与长期记忆的研究笔记、译文和实践讨论。

| 专题 | 从这些问题开始 |
| --- | --- |
| [上下文压缩](agent-compact/index.md) | 长任务交接要保留什么？哪些历史可以按需回查？ |
| [权限控制](agent-access-control/index.md) | 如何判断一次操作是否获得授权？委托和撤销如何生效？ |
| [智能体记忆](agent-memory/index.md) | 怎样纠正旧记忆？哪些知识值得整理成 Wiki？ |

## pi Agent 设计建议

- [长期多模态研究任务的上下文压缩与交接](pi-agent-compaction-design.md)
- [如何找到并采用项目 Wiki 中的更正](pi-agent-wiki-corrections-design.md)

两份设计建议分别列出研究依据、工程推论和待验证的对照实验。

## 阅读说明

可直接在 GitHub 阅读专题正文。部分论文 PDF、译稿、配图和项目记录使用跨仓库相对链接，依赖本地与本仓库并列的 `agent-compact/` 和 `agent-access-control/` 目录。仅克隆本仓库时，这些链接不可用。
