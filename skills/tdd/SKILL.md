---
name: tdd
description: Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions "red-green-refactor", or wants integration tests.
metadata:
  upstream: "mattpocock/skills@3e16bfae7f88 skills/engineering/tdd"
  changes: "Stack-agnostic wording and pseudocode examples; seams agreed in the design doc count as confirmed; reads docs/design-docs/ instead of GLOSSARY.md or ADRs; the red step must fail for the right reason; codebase-design is consulted when available; an unconfirmed seam is reported when no user can confirm it; the red run is kept and reported as evidence."
  adapted: "cursor/plugins@7ec19946f5c1 pstack/skills/tdd: reporting the failing-before run as evidence."
---

# Test-Driven Development

TDD is the red → green loop. This skill is the reference that makes that loop produce tests worth keeping: what a good test is, where tests go, the anti-patterns, and the rules of the loop. Every section applies on every cycle: consult them before and during the loop, not after.

This skill is stack-agnostic. Examples are pseudocode; use the project's own language, test framework, and conventions. Before writing the first test, discover them from the codebase (existing tests, build/test config, CI) and follow them rather than introducing new ones.

When exploring the codebase, read any relevant design docs under `docs/design-docs/` (if the folder exists) so tests and interfaces respect prior architectural decisions.

## What a good test is

Tests verify behavior through public interfaces, not implementation details. Code can change entirely; tests shouldn't. A good test reads like a specification: "user can checkout with valid cart" tells you exactly what capability exists, and it survives refactors because it doesn't care about internal structure.

See [tests.md](tests.md) for examples and [mocking.md](mocking.md) for mocking guidelines.

## Seams: where tests go

A **seam** is the public boundary you test at: the interface where you observe behavior without reaching inside. Tests live at seams, never against internals. What counts as a seam depends on the project: a function, a class, an HTTP endpoint, a CLI command, a message handler, a UI screen.

**Test only at pre-agreed seams.** Before writing any test, write down the seams under test and confirm them with the user. If the design doc already records seams agreed with the user (under Testing Seams), use those and confirm only the ones it doesn't cover. No test is written at an unconfirmed seam. When no user can confirm a seam (for example, you run as a subagent), report it to whoever called you. You can't test everything, so agreeing the seams up front is how testing effort lands on the critical paths and complex logic instead of every edge case.

Ask: "What's the public interface, and which seams should we test?" Give each proposed seam a one-line note on what it catches and what it misses.

When the shape of that interface is itself in question (how deep the module is, where the seam belongs, what the interface should expose), consult the `codebase-design` skill if it is available. It is a reference for the vocabulary (module, interface, depth, seam, adapter, leverage, locality), not a session to run.

## Anti-patterns

- **Implementation-coupled**: test doubles for internal collaborators, tests of private members, or verification through a side channel (querying the database instead of using the interface). The tell: the test breaks when you refactor but behavior hasn't changed.
- **Tautological**: the assertion recomputes the expected value the way the code does (`assert add(a, b) == a + b`, a snapshot derived by hand the same way, a constant asserted equal to itself), so it passes by construction and can never disagree with the code. Expected values must come from an independent source of truth: a known-good literal, a worked example, the design doc.
- **Horizontal slicing**: writing all tests first, then all implementation. Bulk tests verify _imagined_ behavior: you test the _shape_ of things rather than user-facing behavior, the tests go insensitive to real changes, and you commit to test structure before understanding the implementation. Work in **vertical slices** instead: one test → one implementation → repeat, each test a **tracer bullet** that responds to what the last cycle taught you.

## Rules of the loop

- **Red before green.** Write the failing test first, run it, and confirm it fails for the right reason. Keep that **red run**, its command and its failure line, and report it with the result: it is the evidence that the test can fail. Then write only enough code to pass it. Don't anticipate future tests or add speculative features.
- **One slice at a time.** One seam, one test, one minimal implementation per cycle.
- **Refactoring is not part of the loop.** It belongs to the review stage (see the `code-review` skill, if available), not the red → green implementation cycle.
