# ENG-1 — Capability forecast (substrate → derived, baseline vs actual)

> **Derived (deployment copy).** Canonical source of truth: `builder_short_life_os/.../request_gathering/outputs/feature_breakdown/energy-engine/capability-forecast.md` (`resource_id cf361335-313a-4b44-bb2a-0d0ce7314991`), which derives from the `tree_of_needs/` needs corpus. Edit the SoT first, then re-derive here.

> Source: planner spec `d5aaae86`; capability-supply + substrate design; tree-of-needs `19_integrate_flow_energy_recovery`, `11_chronobiology_flow` (`need_21_chronotype_peak_band`, `need_22_flow_budget_4_tier`, `need_23_allostatic_load`).

## Metadata
| Field | Value |
|---|---|
| **Feature ID** | ENG-1 |
| **Feature group** | energy-engine |
| **Status (today)** | MISSING (modeled in mockups; not in app) |
| **Severity** | MAJOR |
| **Estimated effort** | L |
| **Owner (proposed)** | Dawson |
| **Depends on** | time tracking (debt input) |
| **Unblocks** | CAL-1 energy rails, PLN-2 energy-fit |

## 1. Problem Statement
Scheduling against a flat "energy" guess is wrong; real capability is a circadian baseline minus accumulated debt, and it's *derived* from measured substrates (sleep-pressure, core-temp). LifeOS needs a forecastable capability model so the calendar shows where you'll actually be, not a static curve.

## 2. Goals
- Two-tier model: measured substrates (S, core-temp, alertness, sleep-propensity) → derived capabilities (analytic/creative/physical).
- Actual = baseline − unrecovered debt; project the rest of the day from the remaining plan.
- Surface confidence (measured = solid; derived = lower confidence).

## 3. Non-Goals
- Biometric device integration (later; self-report/time-tracking first).

## 4. Personas & User Stories
- **As a user**, I want to see my projected capability for the rest of the day so I schedule deep work where it'll actually be high (`need_21`, `need_19`).

## 5. Functional Requirements
- **FR-1.** MUST compute per-area baseline (circadian) and actual (baseline − decaying debt from demanding bouts).
- **FR-2.** MUST project actual past NOW from the remaining plan (forecast).
- **FR-3.** SHOULD expose substrate tier separately from derived tier with confidence.

## 6. Non-Functional Requirements
- Deterministic given inputs; explainable (debt traceable to bouts). Compute < 50ms/day.

## 7. Acceptance Criteria
- **AC-1.** *Given* a heavy analytic block, *When* the forecast computes, *Then* analytic actual dips below baseline after it and recovers over time.
- **AC-2.** *Given* NOW, *When* rendered, *Then* cells past NOW are marked projected, and a "back-to-baseline ~HH:MM" estimate is shown.

## 8. Data Model
- Curves derived from `time_log` (debt) + circadian anchors (wake/sleep). Optional `capability_snapshot` cache later.

## 9. API Surface
- `GET /api/capability/{date}` → baseline/actual/projected per area. CLI: `lifeos energy forecast`.

## 10. UI / UX
- Left-rail tiers on the calendar (CAL-1); rest-of-day readout. Solid/crisp.

## 11. AI / ML Considerations
- Model: analytic gaussian today → three-process (Process C/S) later (task #166). Eval: forecast vs tracked outcomes.

## 12. Integration Points
- `time_log`, chronotype profile, CAL-1 rails, PLN-2 energy-fit.

## 13. Dependencies & Sequencing
- After time tracking. Before CAL-1 energy rails + PLN-2.

## 14. Risks & Mitigations
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Over-precise curve implies false certainty | M | M | Show confidence; derived tier marked lower-confidence |

## 15. Rollout Plan
- Flag `energy.forecast`. Sequence: baseline → debt → projection → confidence → E2E. Rollback = static day-parts bands.
