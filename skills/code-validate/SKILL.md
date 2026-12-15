---
name: code-validate
description: "Produce validation evidence for a change: discover how the repo verifies itself (build, tests, lint), run it, and prove each acceptance criterion with real output. Use before committing a ticket, before publishing a branch, or when asked to validate a change."
metadata:
  adapted: "cursor/plugins@7ec19946f5c1 pstack/skills/tdd: showing each criterion's check red; pstack/skills/create-verification-skill: the live check through a repo verification skill."
---

# Code Validate

## 1. Discover

Find how this repo verifies itself. Do it once per run and reuse the result:

- **What must pass** comes from the CI configuration (`.gitlab-ci.yml`, `.github/workflows/`, or whatever the repo uses). Its jobs are what the team enforces.
- **How to run it locally** comes from the repo's docs (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `README`) and its stack files (`Makefile`, `package.json`, `pyproject.toml`, `go.mod`, `pom.xml`, and the like).
- With no CI and no docs, the stack files alone.
- **How to drive the running app** comes from the repo's verification skill, when it has one: a folder named `verify-<app>` holding a `SKILL.md` that launches the app, checks its health, drives it, captures evidence, and cleans up. Find it by that name anywhere in the repo, tracked or ignored, whatever skills directory the team's harness reads. With more than one, use the one for the app the change touches.

Done when you hold the commands for the build, the tests, and lint, plus type checking where the repo has it and the verification skill when the repo has one, or know which of them the repo lacks.

## 2. Run

- **For a ticket**: the build, the tests relevant to the ticket, lint on its files, then each of its acceptance criteria.
- **For a whole branch**: the build, the full test suite, lint, and the acceptance criteria of every ticket.

Prove each acceptance criterion with the evidence that shows it: a test, with its name and result, or a command run against the change, with its real output.

Show that each criterion's check can go **red**: the red run kept from test-first work, or a mutation of the code that turns the check red, reverted before you go on. A check never seen red proves nothing about the criterion; report it as "never red".

A criterion with behaviour a caller observes (an endpoint, a command, a message, a screen) also gets a **live** check: drive it on the running app with the repo's verification skill, and record what the app returned or stored. Invoke that skill when the harness loaded it; otherwise read its `SKILL.md` and follow it. The test stays as the second proof. Without a verification skill, the live check is "not executed: no verification skill".

A step that needs an external service, a credential, or anything outside the worktree is described, marked "not executed", and given the reason. Every result comes from a real run.

## 3. Report

Reply with one table, and write no files:

| Step | Command | Result |
|---|---|---|
| build | `<command>` | ok (exit 0) |
| tests | `<command>` | 128 passed |
| lint | `<command>` | ok |
| criterion 1: <text> | `<test or command>` | <real output, trimmed>; red: <failure line> |
| criterion 1, live | `verify-<app>`: <what was driven> | <what the app returned or stored> |
| criterion 2: <text> | not executed | needs <service> |

End with one line: all green, or what failed, wasn't executed, or was never red.
