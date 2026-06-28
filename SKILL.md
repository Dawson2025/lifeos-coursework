---
name: feature-planning
description: >
  Plan LifeOS features as independently-deployable "stories" in docs/features/.
  Use when breaking a large feature into stories, or writing/refining a story
  spec before implementation. Produces markdown that follows docs/features/_TEMPLATE.md.
model: claude-opus-4-8   # smarter model for the PLANNING phase (deeper decomposition than the default coding model)
# Rationale: planning/decomposition benefits from a higher-reasoning model; implementation
# can run on a faster/cheaper model. This skill pins the planning phase to the smarter tier.
allowed-tools: Read, Grep, Glob, Write, Edit, WebSearch
---

# Feature Planning (smarter-model planning phase)

LifeOS plans features **before** building them. This skill drives the planning
phase with a **smarter model** (`claude-opus-4-8` — see frontmatter) because
decomposition, requirement-finding, and risk analysis reward deeper reasoning;
the implementation phase then runs on the normal coding model.

## When to use
- Breaking a large feature into stories (one independently-deployable slice each).
- Authoring or refining a story spec in `docs/features/<feature>/<story>.md`.
- Re-planning when scope, dependencies, or the design spec changes.

## When NOT to use
- Writing implementation code (use the normal coding model).
- Tiny one-line edits.

## Workflow
1. **Read the source of truth** — the planner design spec
   (`resource_id d5aaae86-a646-469b-8f4d-3b0d6a83fa62`) and `docs/features/README.md`.
2. **Identify the feature group** (`calendar/`, `planner/`, `energy-engine/`, …) or create one.
3. **Slice into stories** — each story MUST be independently deployable and testable.
4. **Write each story from the template** — copy `docs/features/_TEMPLATE.md`, fill all
   15 sections; keep it agent-readable (tables, RFC-2119 requirements, Given/When/Then ACs).
5. **Cross-link** — update `docs/features/README.md`'s story table + set Depends-on / Unblocks.
6. **Verify** — every Acceptance Criterion maps to at least one Playwright test in `e2e/`.

## Definition of done (planning)
- Story file exists under `docs/features/<feature>/`, follows the template, all sections filled.
- README index updated. Dependencies/sequencing explicit. No secrets. Honest status labels.

## Conventions
- Solid/crisp UI, no glow/blur (accessibility requirement).
- LifeOS exposes every capability to agents via the `lifeos` CLI and `/api/agent/*` — design API parity into each story (see `AGENTS.md`).
