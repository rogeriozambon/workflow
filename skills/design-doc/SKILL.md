---
name: design-doc
description: "Turn the current conversation into a versioned design doc under docs/design-docs/: no interview, just synthesis of what you've already discussed."
metadata:
  adapted: "cursor/plugins@7ec19946f5c1 pstack/skills/architect: the two-shapes step before choosing testing seams; Sukitly/agentic-docs-templates docs/templates/design-doc.md and AGENTS.md: Behavioral Contract, Edge Cases & Error Handling, Alternatives Considered, Decisions Made Without Asking, and the anti-quota rule."
---

Turn the current conversation context and codebase understanding into a single, versioned design doc. Do not interview the user; synthesize what you already know.

## Process

1. **Explore the repo**, if you haven't already, to understand the current code. Read any existing design docs under `docs/design-docs/` relevant to the area you're touching so this design respects prior architectural choices.

2. **Pick the shape.** When the change crosses a module boundary, sketch two different **shapes** for it: types, signatures, and module boundaries. Pick the one where each piece of state has one owner, each task has one way to do it, and callers need to know least. A change inside one module has one shape already; go to step 3.

3. **Pick the testing seams**, on the chosen shape. Prefer existing seams to new ones, at the highest level possible. Fewer seams across the codebase is better; one is ideal. Mark as **project-wide** any testing rule that holds for the whole repository, not only this change.

4. **Write the design doc** in English (unless the user explicitly asks for another language), using the template below, and save it to `docs/design-docs/YYYY-MM-DD-<slug>.md` (today's date and a short kebab-case `<slug>`), or to the path the caller passed. Create `docs/design-docs/` if needed; if the file already exists, ask before overwriting.

   - **Anti-quota rule:** include only what genuinely applies. Omit optional sections (`Edge Cases & Error Handling`, `Alternatives Considered`, `Sequence`) when they have nothing real to say. Never invent fake alternatives, edge cases, or steps to fill a table.
   - **Check testability before saving:** hold every Acceptance Criterion and Edge Case against `## Testing Seams`. Each one must be provable with only what those seams and testing rules let a test assert on; where one isn't, fix the seam, the rule, or the criterion.
   - **Avoid volatile details:** skip specific file paths and long code snippets that go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline only the decision-rich part and note briefly that it came from a prototype.

5. **Confirm with the user.** Present the design doc and ask in one pass to confirm the chosen shape, the testing seams, any `## Sequence` or `AGENTS.md` updates, and every row under `## Decisions Made Without Asking`. Any row marked `⚠️ smallest change` stops until the user explicitly confirms or redirects it.

   **Draft mode (caller option):** when a caller asks for a draft only, save the file and return its path without asking the user yet, so the caller can run its own review before a single confirmation pass.

## Template

```markdown
# <Title>

> **Date:** YYYY-MM-DD
> **Scope:** <affected modules or domains>

## Problem & Goal

The problem from the user's or system's perspective and the target outcome (2–4 lines).

## Behavioral Contract

### Preconditions

- What must hold before invoking this behavior.

### Postconditions

- **P1:** On success, system state change.
- **P2:** On success, return value or observable output.
- **P3:** On failure, system state (rollback, no partial writes) and error behavior.

### Invariants

- Conditions that must hold throughout the entire operation.

## Edge Cases & Error Handling

<!-- Optional: omit if trivial. Cover concrete failure modes, boundary inputs, concurrency, and caller-facing errors. -->

| ID | Scenario / Trigger | Expected Behavior / Caller Response |
|---|---|---|
| B1 | ... | ... |

## Design & Shape

- The shape picked in step 2, and why the other shape lost (when two were sketched).
- Modules built or modified, interfaces, state ownership, schema changes, and external contracts.
- Technical clarifications and accepted risks (if any).

## Alternatives Considered

<!-- Optional: omit if no real competing alternative was considered. -->

| Alternative | Why rejected |
|---|---|
| ... | ... |

## Testing Seams

- What makes a good test here (external behavior at seams, not implementation details).
- The seams under test, with what each catches and misses.
- Prior art in the codebase (similar tests to follow).
- Mark any rule that is **project-wide** (applies beyond this change).

## Out of Scope

What this change explicitly does not do.

## Decisions Made Without Asking

<!-- Non-trivial choices made while drafting without asking the user. Write "None." if all non-trivial choices were aligned. Any ⚠️ row must stop for user confirmation. -->

| # | Decision | Choice | Rationale (✅ right abstraction / ⚠️ smallest change) | Confirm? |
|---|---|---|---|---|
| 1 | ... | ... | ✅ ... | Yes |

## Sequence

<!-- Optional: include ONLY when execution order carries risk (prefactoring, expand–contract wide refactor, irreversible migration) or when a project-wide testing rule requires creating/updating AGENTS.md or CLAUDE.md. -->

1. ...

## Acceptance Criteria

<!-- Static numbered contract (no mutable checkboxes). Map each criterion to contract IDs where applicable. -->

1. **AC1:** ... *(P1)*
2. **AC2:** ... *(B1, B2)*
```
