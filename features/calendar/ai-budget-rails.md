# CAL-2 — AI budget rails on the time axis

> **Derived (deployment copy).** Canonical source of truth: `builder_short_life_os/.../request_gathering/outputs/feature_breakdown/calendar/ai-budget-rails.md` (`resource_id 55a765b2-e3b8-4d8b-9964-fe81824813d7`), which derives from the `tree_of_needs/` needs corpus. Edit the SoT first, then re-derive here.

> Source: planner spec §AI Budget (`d5aaae86`); AI-budget mechanics KG (`af59a2fd`). Day = 5h windows only; weekly pool → Week view (CAL-3).

## Metadata
| Field | Value |
|---|---|
| **Feature ID** | CAL-2 |
| **Feature group** | calendar |
| **Severity** | MAJOR |
| **Status (today)** | THIN (design + mockup approved; not in app) |
| **Estimated effort** | M (2–4w) |
| **Owner (proposed)** | Dawson |
| **Depends on** | CAL-1 (host calendar), short_token_management (live meters) |
| **Unblocks** | PLN-2 (agent-token-aware scheduling) |

## 1. Problem Statement
Agent work is gated by rolling 5-hour token windows that refill only at a clock boundary (a cliff, not rest). Without showing that on the calendar, users launch costly agent tasks into a drained window and the work strands. CAL-2 draws each provider's 5h budget on the day axis next to the plan.

## 2. Goals
- Per-provider (Claude, Codex) 5h budget rail on the day axis: warm=full, cools as agent work runs, dark line = roll-off.
- Per-agent-card draw/fit chip (🤖 N% of 5h · fits / ⚠ strand→roll-off).
- Live used% from real meters; front-load-after-reset cue.

## 3. Non-Goals
- Weekly/7-day pool and "windows left this week" (Week view owns it).

## 4. Personas & User Stories
- **As an agent-operator**, I want to see which 5h window a task lands in and whether it fits, so I front-load costly work after a roll-off.

## 5. Functional Requirements
- **FR-1.** MUST render one 5h-window rail per provider aligned to the day axis with roll-off markers.
- **FR-2.** MUST tag agent-executed cards with a draw/fit chip; MUST flag strand when draw > remaining-in-window.
- **FR-3.** SHOULD show live used% from `short_token_management` meters; MUST NOT show weekly here.

## 6. Non-Functional Requirements
- Solid/crisp (a11y). Live read p95 < 300ms. Degrade to last-known meter if source down (labeled stale).

## 7. Acceptance Criteria
- **AC-1.** *Given* an agent task needing 60% in a window with 42% left, *When* rendered, *Then* its chip reads "⚠ strand → {next roll-off}" and a dashed box appears on that provider's rail.
- **AC-2.** *Given* meters at 58% used, *When* the rail renders, *Then* the active window shows ~42% remaining.

## 8. Data Model
- No new tables; reads `~/.cache/{claude,codex}_token_budget.json` + statusline `rate_limits` via short_token_management.

## 9. API Surface
- `GET /api/budget` (new) → `{provider, window_start, used_pct, weekly_pct}`. CLI: `lifeos budget status`.

## 10. UI / UX
- Far-right rails; per-card 🤖 chip; ▶ launch marker at next roll-off; live readout. No glow.

## 11. AI / ML Considerations
- Cost model maps task → token estimate (from short_token_management). Fallback: average-window weight.

## 12. Integration Points
- short_token_management (`short_ai_os` child); statusline; tmux `codex-usage.py`.

## 13. Dependencies & Sequencing
- After CAL-1. Shared infra: `/api/budget` service.

## 14. Risks & Mitigations
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Meter source drift across vendors | H | M | Structure durable; numbers are a view, labeled approximate |

## 15. Rollout Plan
- Flag `calendar.ai_budget`. Sequence: `/api/budget` → rails → card chips → strand → E2E. Rollback = flag off.
