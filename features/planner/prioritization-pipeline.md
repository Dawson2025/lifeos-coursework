# PLN-2 — Prioritization → triage → schedule pipeline

> **Derived (deployment copy).** Canonical source of truth: `builder_short_life_os/.../request_gathering/outputs/feature_breakdown/planner/prioritization-pipeline.md` (`resource_id 7836b1f2-58ce-4479-8662-ae891b8f53da`), which derives from the `tree_of_needs/` needs corpus. Edit the SoT first, then re-derive here.

> Source: planner pipeline design `resource_id 3f540498`; tree-of-needs `19_prioritization_intelligence` (`need_53_root_cause_leverage`, `need_54_life_domain_fairness_cfs`, `need_55_higher_order_engagement`), `14_importance_first`.

## Metadata
| Field | Value |
|---|---|
| **Feature ID** | PLN-2 |
| **Feature group** | planner |
| **Status (today)** | MISSING (design + mockup done; awaiting build approval, task #135) |
| **Severity** | BLOCKER |
| **Estimated effort** | L (1–2mo) |
| **Owner (proposed)** | Dawson |
| **Depends on** | PLN-1, ENG-1, CAL-1/2 |
| **Unblocks** | autonomous replanning |

## 1. Problem Statement
Deciding what to do is three jobs done badly when merged: scoring (what matters), triage (do/drop/defer at a cut-line), and scheduling (place it where capability + budget fit). LifeOS needs an explicit pipeline so each stage is inspectable and tunable.

## 2. Goals
- Score → cut-line (do-or-drop) → energy-fit scheduling, each a discrete inspectable stage.
- Co-scheduling via Wickens Multiple-Resource Theory (don't stack two analytic tasks).
- Evidence-weighted weights (impact × reliability from the KG), not preference.
- Agent-token-budget aware (uses CAL-2) and cross-domain fairness.

## 3. Non-Goals
- Fully autonomous commits without user review (later wave).

## 4. Personas & User Stories
- **As a user**, I want a do-or-drop cut-line so I stop over-committing (`need_55`).
- **As a user**, I want fair coverage across life domains, not just the loudest (`need_54`).

## 5. Functional Requirements
- **FR-1.** MUST produce a ranked score per item with the contributing factors exposed.
- **FR-2.** MUST apply a cut-line and label items do / drop / defer.
- **FR-3.** MUST place survivors against capability (ENG-1) and AI budget (CAL-2), avoiding MRT conflicts.
- **FR-4.** Weights MUST derive from KG impact × evidence-reliability (not hand-set preference).

## 6. Non-Functional Requirements
- Explainability: every decision traceable to inputs. Re-plan p95 < 2s for a day. Idempotent.

## 7. Acceptance Criteria
- **AC-1.** *Given* an overloaded day, *When* the pipeline runs, *Then* items below the cut-line are marked "drop" with the reason.
- **AC-2.** *Given* two analytic tasks, *When* scheduled, *Then* they are not co-placed in the same peak (MRT conflict avoided).

## 8. Data Model
- `priority_score`, `cut_decision` derived; weights table sourced from KG; no PII.

## 9. API Surface
- `POST /api/agent/plan` → ranked + scheduled plan. CLI: `lifeos plan`. Parity required.

## 10. UI / UX
- Pipeline view: score column → cut-line → calendar-plan; dual-actor swimlanes (human/agent).

## 11. AI / ML Considerations
- Smarter model for the planning/decomposition phase (see `SKILL.md`). Eval: does the schedule respect energy-fit + budget + MRT. Fallback: tier-default ordering.

## 12. Integration Points
- learning_memory KG (weights), short_token_management (budget), ENG-1 (capability), SchoolOS cross-class strip.

## 13. Dependencies & Sequencing
- After PLN-1 + ENG-1 + CAL-2. Shared infra: KG read path.

## 14. Risks & Mitigations
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Black-box decisions erode trust | H | H | Expose factors; every decision traceable |
| Weight miscalibration | M | M | Evidence-weighted + learned tuning (`need_56`) |

## 15. Rollout Plan
- Flag `planner.pipeline`. Sequence: scoring → cut-line → scheduler → co-scheduling → E2E. Pilot on Dawson. Rollback = manual board (PLN-1).
