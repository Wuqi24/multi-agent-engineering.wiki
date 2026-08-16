# 五道 Gate

| Gate | 名称 | 目标 | 关键约束 |
|---|---|---|---|
| Phase 0 | Audit | 只读审计，产出现状与风险 | 不修改代码 |
| Phase 1 | Invariant | 把架构边界固化为可验证约束 | 测试保护，不重构 |
| Phase 2 | Design | 设计先行，产出批准方案 | 未批准不实施 |
| Phase 3 | Implementation | 最小修改，守住冻结边界 | 不做范围外改动 |
| Phase 4 | Regression | 独立恢复/验证基线 | 不改产品行为 |

Input 不完整时 Gate 自动 HOLD；Gate 不可跳过。
