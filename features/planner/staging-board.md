# PLN-1 — Staging board (importance ‖ time-lock triage)

> **Derived (deployment copy).** Canonical source of truth: `builder_short_life_os/.../request_gathering/outputs/feature_breakdown/planner/staging-board.md` (`resource_id af6d1e32-ebe1-49e2-88cd-f7da5d5880d1`), which derives from the `tree_of_needs/` needs corpus. Edit the SoT first, then re-derive here.

> Source: planner spec `d5aaae86` (board); tree-of-needs `need_04_see_todays_priority_list`, `need_05_see_consequence_score`, `need_07_filter_by_tier`, `need_14_importance_first_construction`.

## Metadata
| Field | Value |
|---|---|
| **Feature ID** | PLN-1 |
| **Feature group** | planner |
| **Status (today)** | PARTIAL (consequence chips + tier filter shipped; full board designed) |
| **Severity** | MAJOR |
| **Estimated effort** | M |
| **Owner (proposed)** | Dawson |
| **Depends on** | — |
| **Unblocks** | PLN-2 (pipeline feeds the board) |

## 1. Problem Statement
Users build schedules urgency-first and bury what actually matters. The staging board triages the backlog importance-first: an importance rail on top, a time-lock (scheduling-rigidity) ladder on the bottom, so you decide *what* and *how-fixed* before dropping items on the calendar.

## 2. Goals
- Importance-first ordering with a visible consequence score per item.
- Time-lock tiering (fixed / day / week / flexible) as a first-class axis.
- Tier filter; drag toward the calendar to schedule.

## 3. Non-Goals
- Automatic scheduling decisions (PLN-2).

## 4. Personas & User Stories
- **As a LifeOS user**, I want today's items grouped by tier with a consequence score so I act on what matters (existing `need_04`, `need_05` user stories: US-01..03).
- **As a user**, I want to filter by tier to focus (existing `need_07`).

## 5. Functional Requirements
- **FR-1.** MUST list items grouped by tier with a consequence score chip.
- **FR-2.** MUST support tier-filter chips toggling visibility via URL state.
- **FR-3.** SHOULD show a time-lock ladder; MAY support drag-to-calendar.

## 6. Non-Functional Requirements
- Solid/crisp; heatmap importance ramp (blue→red). Filter toggle < 150ms. URL-stateful (shareable/back-button safe).

## 7. Acceptance Criteria
- **AC-1.** *Given* /schedule, *When* I click a tier chip, *Then* that tier hides and a "Clear filters" link appears (existing behavior — keep).
- **AC-2.** *Given* an item with no explicit consequence, *When* shown, *Then* the tier-default score renders marked "indicative".

## 8. Data Model
- Reuses `events` (tier, consequence fields). No new tables.

## 9. API Surface
- `GET /schedule?hide=<tier>` (exists). CLI: `lifeos plan --days N`.

## 10. UI / UX
- Importance rail (top), time-lock ladder (bottom), tier sections, filter chips, Clear-filters.

## 11. AI / ML Considerations
- Consequence/priority scoring (evidence-weighted; see PLN-2). Fallback: tier default (labeled indicative).

## 12. Integration Points
- `apps/web/src/lifeos_web/routes/schedule.py`, `templates/calendar/schedule.html`.

## 13. Dependencies & Sequencing
- Standalone; PLN-2 consumes it.

## 14. Risks & Mitigations
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Importance scores feel arbitrary | M | M | Evidence-weighted scoring + show the inputs |

## 15. Rollout Plan
- Shipped incrementally behind `/schedule`; full board behind `planner.board`. Rollback = chips-only view.
