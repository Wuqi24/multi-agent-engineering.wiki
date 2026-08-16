[[简体中文](Workflow.zh-CN.md)] | [English](Workflow.md)

# Workflow

## Five Gates

| Gate | Name | Goal | Key Constraint |
|---|---|---|---|
| Phase 0 | Audit | Read-only audit; current state & risks | No code changes |
| Phase 1 | Invariant | Freeze architecture boundaries as verifiable constraints | Test protection, no refactor |
| Phase 2 | Design | Design first; produce an approved plan | No implementation before approval |
| Phase 3 | Implementation | Minimal changes within frozen boundaries | No scope creep |
| Phase 4 | Regression | Independently restore / verify the baseline | No product behavior changes |

Incomplete input auto-HOLDs; Gates cannot be skipped.

## Scaling

| Path | Flow | When |
|---|---|---|
| Spike | P0 → P2 → P3 | Small experiment, single file, no long-term maintenance |
| Bounded | P0 → P1 → P2 → P3 | Small feature, localized change |
| Architectural | P0 → P4 (full) | Data model / identity / core boundary changes |

Scaling only reduces the number of phases, never the Gate checks. Spike is not a permanent bypass — upgrade when entering implementation, long-term maintenance, or architectural change.
