# Agent Wiki

[知识库总目录](index.md)收录 Agent 上下文压缩、权限控制与长期记忆的研究笔记、译文和实践讨论。

| 专题 | 从这些问题开始 |
| --- | --- |
| [上下文压缩](agent-compact/index.md) | 长任务交接要保留什么？哪些历史可以按需回查？ |
| [权限控制](agent-access-control/index.md) | 如何判断一次操作是否获得授权？委托和撤销如何生效？ |
| [智能体记忆](agent-memory/index.md) | 怎样纠正旧记忆？哪些知识值得整理成 Wiki？ |
| [工程实践](engineering-practice/index.md) | 什么时候清理工具结果或压缩上下文？进程重启后怎样接续任务？ |

## pi Agent 设计建议

- [长期多模态研究任务的上下文压缩与交接](pi-agent-compaction-design.md)
- [如何找到并采用项目 Wiki 中的更正](pi-agent-wiki-corrections-design.md)
- [Q06 · 如何评估分期研究的长期记忆保真度](pi-agent-memory-fidelity-design.md)
- [如何让统一权限控制约束工具的实际执行效果](pi-agent-access-control-design.md)
- [工具内部的间接访问、派生信息与披露控制](pi-agent-information-flow-design.md)
- [交卷后原稿的跨会话写权与安全不变量](pi-agent-submission-invariants.md)
- [怎样预判权限、解释裁决和评估规则变更](pi-agent-permission-explanations.md)

各份设计建议分别列出研究依据、工程推论和待验证的对照实验。

## 阅读说明

可直接在 GitHub 阅读专题正文。上下文压缩专题的论文 PDF、译稿和配图已收录在本仓库。权限控制专题的[三篇论文原文、中文译文和修订记录](agent-access-control/index.md#回查三篇论文)也可在本仓库查阅。论文版本与校对流程见[项目约定](agent-access-control/project-notes.md)。
