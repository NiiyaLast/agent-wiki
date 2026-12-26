# 维护日志

## 2026-12-26 · 首次建库

建立 [Wiki 索引](index.md) 和[智能体访问控制主题页](topics/agent-access-control.md)，核对三份原文的题名和版本，登记原文与中文译文入口。

- 研究综述 [2611.06764v2 原文](../../agent-access-control/2611.06764v2.pdf) · [译文](translations/2611.06764v2/index.md)
- 运维案例 [2607.22611v1 原文](../../agent-access-control/2607.22611v1.pdf) · [译文](translations/2607.22611v1/index.md)
- AGAC 模型 [2611.40914v3 原文](../../agent-access-control/2611.40914v3.pdf) · [译文](translations/2611.40914v3/index.md)

本次对照了报告发送示例、生产访问控制矩阵和 AGAC 的定理前提。待查问题包括工具行为改变后如何更新契约，以及跨智能体重试时如何核清共享额度。

## 2026-12-26 · 核验预算限制

对照 [AGAC §5.7](../../agent-access-control/2611.40914v3.pdf#page=14) 和[定理 5.16、推论 5.17](../../agent-access-control/2611.40914v3.pdf#page=15)，在[主题页](topics/agent-access-control.md)补充账本、重试与结果查询的前提，区分单任务预算和主体滚动预算。运维案例中的服务是否支持去重或结果查询仍待核实。

## 2026-12-26 · 发布三篇中文译文 3.0

三篇论文原文共 58 页，每篇均经两轮独立校对和修订，中文终稿已发布。各篇修订记录见[运维案例](../../agent-access-control/translation-history/2607.22611v1/revision-2.md)、[研究综述](../../agent-access-control/translation-history/2611.06764v2/revision-2.md)和 [AGAC 模型](../../agent-access-control/translation-history/2611.40914v3/revision-2.md)。本地 AGAC 原文 PDF 未附文中提到的系统映射 CSV 和 JSON Schema 文件，本次未联网核验外部链接。

## 2026-12-26 · 按任务授权流程整理八个主题

重排 [Wiki 索引](index.md)，重写[综合导读](topics/agent-access-control.md)。围绕季度费用摘要，对照综述、AGAC 的定理条件和运维部署的观测范围。新增以下主题。

- 核心概念与计划选择 · [任务授权与效果](topics/concepts.md) · [最小特权规划与上下文决策权](topics/planning-context.md)
- 方案与实践 · [现有方案与适用边界](topics/solutions.md) · [生产运维中的分层授权](topics/operations.md)
- 跨边界执行 · [效果契约与跨边界执行](topics/effect-enforcement.md) · [委托、共享预算与撤销](topics/delegation-state.md)
- 评估与研究 · [如何评估授权是否有效](topics/evaluation.md) · [待解决的问题与研究路径](topics/open-problems.md)

待核实的问题包括 [AGAC 附录 A](../../agent-access-control/2611.40914v3.pdf#page=25) 的父授权如何覆盖审核者的 `read(S)`、工具升级后如何发现新增披露，以及运维服务是否支持跨智能体共享预留、去重和超时结果查询。

## 2026-12-26 · 移除旧静态站

已移除本地旧静态站，保留 [Wiki 索引](index.md)、各页 Markdown 源文件和插图。发布副本位于本仓库的 `agent-access-control/` 目录。静态站由用户另行重建。
