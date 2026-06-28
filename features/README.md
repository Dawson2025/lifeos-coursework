# LifeOS — Feature Breakdown (`docs/features/`)

> **This folder is a DERIVED deployment copy.** Canonical source of truth lives in the builder entity: `builder_short_life_os/.../request_gathering/outputs/feature_breakdown/` (which derives from `tree_of_needs/`). Improve the SoT first, then re-derive here.


Feature breakdown & project planning for the LifeOS greenfield project (Applied AI, CSE 290R — Lab 10.1).

**Structure**
- Each **subfolder** is a larger *feature* to be implemented.
- Each **markdown file** inside is a *story* — an independently deployable slice — following [`_TEMPLATE.md`](./_TEMPLATE.md).
- The first stories set the **pattern**; AI agents extend the pattern to plan the rest.

Planning is produced with a **smarter model** configured in the repo's [`SKILL.md`](../../SKILL.md) (planning phase only).

## Features & stories

### `calendar/` — the unified day/week calendar
| Story | ID | Status |
|---|---|---|
| [Split-day calendar (energy ‖ tasks ‖ AI budget)](./calendar/split-day-calendar.md) | CAL-1 | PARTIAL |
| [AI budget rails on the time axis](./calendar/ai-budget-rails.md) | CAL-2 | THIN |
| [Week multi-view (vertical / horizontal / days-as-rows)](./calendar/week-multiview.md) | CAL-3 | PARTIAL |

### `planner/` — triage & scheduling
| Story | ID | Status |
|---|---|---|
| [Staging board (importance ‖ time-lock triage)](./planner/staging-board.md) | PLN-1 | PARTIAL |
| [Prioritization → triage → schedule pipeline](./planner/prioritization-pipeline.md) | PLN-2 | MISSING |

### `energy-engine/` — capability supply & forecast
| Story | ID | Status |
|---|---|---|
| [Capability forecast (substrate → derived, baseline vs actual)](./energy-engine/capability-forecast.md) | ENG-1 | MISSING |

> Design source of truth: planner visual-language spec `resource_id d5aaae86-a646-469b-8f4d-3b0d6a83fa62`
> (in `builder_short_life_os` stage_1_04_design). Screenshots: [`docs/screenshots/`](../screenshots/).
