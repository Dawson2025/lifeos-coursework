# CAL-1 — Split-day calendar (energy ‖ tasks ‖ AI budget)

> **Derived (deployment copy).** Canonical source of truth: `builder_short_life_os/.../request_gathering/outputs/feature_breakdown/calendar/split-day-calendar.md` (`resource_id d5610307-24a4-44d7-878e-1f6c2ac29f96`), which derives from the `tree_of_needs/` needs corpus. Edit the SoT first, then re-derive here.

> Source: planner design spec `resource_id d5aaae86-a646-469b-8f4d-3b0d6a83fa62`; tree-of-needs `need_06_see_energy_aware_assignment`, `need_15_time_block_granularity`. Screenshots: [`docs/screenshots/day.png`](../../screenshots/day.png).

## Metadata
| Field | Value |
|---|---|
| **Feature ID** | CAL-1 |
| **Feature group** | calendar |
| **Severity** | BLOCKER |
| **Status (today)** | PARTIAL (day/week grids shipped; energy + AI rails are design-approved, build pending) |
| **Estimated effort** | M (2–4w) |
| **Owner (proposed)** | Dawson |
| **Depends on** | ENG-1 (capability forecast feeds the energy rails) |
| **Unblocks** | CAL-2 (AI budget rails), PLN-2 (schedule view of the pipeline) |

## 1. Problem Statement
A plain calendar shows *when* things are but not whether you'll have the *capacity* to do them. Users schedule deep work into energy troughs and agent work into drained budget windows, then miss both. The split-day calendar puts human capability, the task plan, and AI budget on one shared 24h axis so fit is visible at a glance.

## 2. Goals
- One day view that overlays energy/capability, the task plan, and AI budget on a shared time axis.
- Each overlay independently toggleable so complexity is dial-able.
- Plan-vs-actual visible (tracked time beside planned).
- Reuse the existing calendar partial; do not fork a parallel page.

## 3. Non-Goals
- Weekly AI budget pool (lives in the Week view, CAL-3).
- Auto-scheduling (that's PLN-2).

## 4. Personas & User Stories
- **As a self-learner**, I want deep-work tasks to sit where my analytic energy is hottest so I finish them.
- **As an agent-operator**, I want agent tasks placed where the 5h budget can pay for them so they don't strand.
- Existing: `need_06/02_user_stories` (energy-aware assignment), `need_15` (time-block granularity).

## 5. Functional Requirements
- **FR-1.** The day view MUST render a shared 24h axis with a left energy/capability region and a right task region.
- **FR-2.** It MUST overlay toggleable layers: AI budget, Time-lock, Recovery, Substrate, Forecast.
- **FR-3.** It MUST show an actual-tracked rail beside the planned tasks (reads `time_log`).
- **FR-4.** It SHOULD support zoom (interval density) and rail show/hide.

## 6. Non-Functional Requirements
- Accessibility: solid/crisp, NO glow/blur (astigmatism requirement); WCAG 2.1 AA.
- Performance: render ≤16ms/frame at Normal zoom; no layout thrash on toggle.
- Reliability: an empty day reads as "nothing tracked yet", not a broken view.

## 7. Acceptance Criteria
- **AC-1.** *Given* the day view, *When* I toggle "AI budget" off, *Then* the AI rails + chips hide and the layout reflows with no console error.
- **AC-2.** *Given* a tracked session today, *When* the day renders, *Then* it appears on the actual rail aligned to its real start/end.
- **AC-3.** *Given* a deep-work task in an energy trough, *When* rendered, *Then* its demand rail visibly mismatches the capacity rail beside it.

## 8. Data Model
- Reuses `events` + `time_log` stores (no new tables). Energy/forecast curves are derived (ENG-1), not persisted yet.

## 9. API Surface
- `GET /calendar/day/{date}` (exists) extended with overlay state via query params.
- `lifeos` CLI + `/api/agent/*` parity for reading the day plan (see `AGENTS.md`).

## 10. UI / UX
- Left: day-parts energy bands + measured/derived capability rails (ENG-1).
- Center: planned cards (solid) + recommended ghosts + demand bars.
- Right: AI budget rails (CAL-2). Toolbar: Zoom · Time/Rails · per-overlay toggles.
- Empty/loading/error states for each region.

## 11. AI / ML Considerations
- Energy/forecast curves from the circadian model (ENG-1). AI budget reads live meters; no model inference in the view itself.

## 12. Integration Points
- `apps/web/src/lifeos_web/templates/calendar/_day_grid.html`, `routes/calendar.py`, `time_log.py`.
- Design canon: `builder_short_life_os` stage_1_04_design.

## 13. Dependencies & Sequencing
- After ENG-1 (curves) + CAL-2 (budget rails). Shared infra: none new.

## 14. Risks & Mitigations
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Overlay overload → unreadable | M | M | Each overlay toggleable; sensible defaults |
| Re-drawing instead of reusing partial drops zoom/now-line | M | H | Extend the existing partial, don't fork |

## 15. Rollout Plan
- Flag `calendar.split_day` (default off → on after dogfood). Sequence: ENG-1 curves → CAL-2 rails → wire overlays → E2E. Rollback = flag off (base grid remains).
