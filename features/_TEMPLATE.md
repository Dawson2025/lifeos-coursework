# {Feature ID} — {Story Name}

> Implementation plan for one independently-deployable story.
> Source: [docs/features/README.md](./README.md) · LifeOS planner design spec (resource_id `d5aaae86-a646-469b-8f4d-3b0d6a83fa62`).

## Metadata

| Field | Value |
|---|---|
| **Feature ID** | {e.g. CAL-1} |
| **Feature group** | {calendar / planner / energy-engine} |
| **Severity** | BLOCKER \| MAJOR \| MINOR |
| **Status (today)** | MISSING \| PARTIAL \| THIN \| SHIPPED |
| **Estimated effort** | XS (≤1d) \| S (1w) \| M (2–4w) \| L (1–2mo) |
| **Owner (proposed)** | {individual} |
| **Depends on** | {Feature IDs that must ship first} |
| **Unblocks** | {Feature IDs this enables} |

---

## 1. Problem Statement
2–4 sentences: what is missing, who is hurt, what outcome fixing it creates.

## 2. Goals
- 3–5 outcomes the work must achieve.

## 3. Non-Goals
- Explicit out-of-scope items.

## 4. Personas & User Stories
- **As a {role}**, I want to {action} so that {value}.

## 5. Functional Requirements
RFC-2119 MUST/SHOULD/MAY, numbered + testable.
- **FR-1.** The system MUST …

## 6. Non-Functional Requirements
- Performance · Accessibility (WCAG 2.1 AA; solid/crisp, no glow per a11y need) · Reliability · Observability · Maintainability.

## 7. Acceptance Criteria
Given/When/Then, each mapping to ≥1 automated (Playwright) test.
- **AC-1.** *Given* … *When* … *Then* …

## 8. Data Model
- Tables / columns / enums; migrations (`db/migrations/NNN_*.sql`); backfill.

## 9. API Surface
- Routes (path, verb, auth scope); request/response; `lifeos` CLI verbs; `/api/agent/*` parity.

## 10. UI / UX
- Pages/components; flows; empty/loading/error states; responsive; a11y.

## 11. AI / ML Considerations
- Model(s), prompts, eval metric, fallback, cost budget. (Skip if not AI-touching.)

## 12. Integration Points
- External services; internal modules (file paths); events.

## 13. Dependencies & Sequencing
- Ship after / before; shared infra.

## 14. Risks & Mitigations
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|

## 15. Rollout Plan
- Feature flag; migration sequencing; pilot; GA criteria; rollback.
