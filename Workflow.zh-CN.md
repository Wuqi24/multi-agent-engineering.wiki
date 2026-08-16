[[English](Workflow.md)] | [简体中文](Workflow.zh-CN.md)

# 工作流

## 五道 Gate

| Gate | 名称 | 目标 | 关键约束 |
|---|---|---|---|
| Phase 0 | Audit | 只读审计，产出现状与风险 | 不修改代码 |
| Phase 1 | Invariant | 把架构边界固化为可验证约束 | 测试保护，不重构 |
| Phase 2 | Design | 设计先行，产出批准方案 | 未批准不实施 |
| Phase 3 | Implementation | 最小修改，守住冻结边界 | 不做范围外改动 |
| Phase 4 | Regression | 独立恢复/验证基线 | 不改产品行为 |

Input 不完整时 Gate 自动 HOLD；Gate 不可跳过。

## 规模缩放

| 路径 | 流程 | 适用 |
|---|---|---|
| Spike | P0 → P2 → P3 | 小实验、单文件、无长期维护 |
| Bounded | P0 → P1 → P2 → P3 | 小功能、局部修改 |
| Architectural | P0 → P4（完整） | 数据模型/身份/核心边界变化 |

缩放只减少流程数量，不取消 Gate 判断；Spike 不是永久绕过，进入实施/维护/架构变化时必须升级。
