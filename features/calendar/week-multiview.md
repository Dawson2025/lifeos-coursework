# CAL-3 — Week multi-view (vertical / horizontal / days-as-rows)

> **Derived (deployment copy).** Canonical source of truth: `builder_short_life_os/.../request_gathering/outputs/feature_breakdown/calendar/week-multiview.md` (`resource_id 091c840f-11bf-434b-9d16-17c9eb48843d`), which derives from the `tree_of_needs/` needs corpus. Edit the SoT first, then re-derive here.

> Source: planner spec `d5aaae86` (week canonical = vertical scroll); tree-of-needs `need_34_year_horizon_view`, `need_35_multi_year_horizons`, `need_36_global_navigation`.

## Metadata
| Field | Value |
|---|---|
| **Feature ID** | CAL-3 |
| **Feature group** | calendar |
| **Status (today)** | PARTIAL (week grid shipped; budget sub-views designed) |
| **Severity** | MAJOR |
| **Estimated effort** | M |
| **Owner (proposed)** | Dawson |
| **Depends on** | CAL-1 |
| **Unblocks** | horizon views (month/year) |

## 1. Problem Statement
The weekly AI-budget pool and capability rhythm only make sense across a whole week, and different users read a week differently (time vertical vs. days-as-rows). One week page should offer multiple layouts instead of forcing one.

## 2. Goals
- One Week page, sub-view chooser: Vertical scroll (default) / Horizontal / Days-as-rows.
- Week owns the weekly AI-budget pool (the running integral of 5h draws).
- Capability rhythm repeats per day; weekly pool carries across days.

## 3. Non-Goals
- Per-task 5h detail (that's the Day view).

## 4. Personas & User Stories
- **As a planner**, I want to see which days this week spend the weekly budget, so I rebalance before the reset.

## 5. Functional Requirements
- **FR-1.** MUST offer 3 sub-views switchable without full reload (HTMX).
- **FR-2.** MUST render the weekly budget pool as a running integral with per-day notches.
- **FR-3.** SHOULD show the weekly-exhausted region (blue + stripe) when the pool runs dry.

## 6. Non-Functional Requirements
- Solid/crisp. Sub-view switch < 200ms. Keyboard navigable.

## 7. Acceptance Criteria
- **AC-1.** *Given* the Week page, *When* I pick "Days-as-rows", *Then* days stack as rows with each day's budget spend visible, no reload.
- **AC-2.** *Given* the weekly pool exhausts Thursday, *When* rendered, *Then* Fri–Sat show the striped "weekly gone" state.

## 8. Data Model
- Reuses events + budget meters; weekly aggregation derived.

## 9. API Surface
- `GET /calendar/week/{date}?layout=vertical|horizontal|rows`. CLI parity for week digest.

## 10. UI / UX
- Sub-view chooser in the calendar subbar; single vertical weekly spine (vertical layout).

## 11. AI / ML Considerations
- None beyond budget aggregation.

## 12. Integration Points
- `routes/calendar.py` (week builder), `_week_grid.html`.

## 13. Dependencies & Sequencing
- After CAL-1/CAL-2.

## 14. Risks & Mitigations
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Three layouts = maintenance | M | M | Share one data builder; layouts are templates only |

## 15. Rollout Plan
- Flag `calendar.week_multiview`. Sequence: data builder → vertical → horizontal → rows → E2E. Rollback = vertical only.
