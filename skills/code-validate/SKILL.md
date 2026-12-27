---
name: code-validate
description: "Produce validation evidence for a change: discover how the repo verifies itself (build, tests, lint), run it, and prove each acceptance criterion with real output. Use before committing a ticket, before publishing a branch, or when asked to validate a change."
metadata:
  adapted: "cursor/plugins@7ec19946f5c1 pstack/skills/tdd: showing each criterion's check red; pstack/skills/create-verification-skill: the live check through a repo verification skill; pstack/skills/blast-radius: the safety fact of a whole branch."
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
- **For a whole branch**: the build, the full test suite, lint, the acceptance criteria of every ticket, and the branch's **safety fact**.

Prove each acceptance criterion with the evidence that shows it: a test, with its name and result, or a command run against the change, with its real output.

Show that each criterion's check can go **red**: the red run kept from test-first work, or a mutation of the code that turns the check red. A check never seen red proves nothing about the criterion; report it as "never red".

Mutate a throwaway copy, and leave the checkout as it is: an interrupted run would leave the mutation there, among uncommitted work. Make the copy with `git worktree add --detach <tmp-dir> HEAD`, in a temporary directory outside the checkout, and bring the uncommitted changes and untracked files into it; when there is no git or `.git` is read-only, copy the working tree into `<tmp-dir>` instead. Whoever makes the copy removes it (`git worktree remove --force <tmp-dir>` or `rm -rf <tmp-dir>`), once the red run is recorded. When the removal fails, name the path under the report's table.

A criterion with behaviour a caller observes (an endpoint, a command, a message, a screen) also gets a **live** check: drive it on the running app with the repo's verification skill, and record what the app returned or stored. Invoke that skill when the harness loaded it; otherwise read its `SKILL.md` and follow it. The test stays as the second proof. Without a verification skill, the live check is "not executed: no verification skill".

The safety fact is the one fact the change is safe because of, such as "the new column is nullable, so the version still running keeps writing rows". Look for it where a search for callers stops: configuration, serialized payloads, database columns, feature flags, consumers in other services. Prove it with a script or test that runs the real code, and report how far the proof got: "ran", with the script and its output; "pointed", with a `file:line`; or "unproven", with the reason.

A step that needs an external service, a credential, or anything outside the checkout is described, marked "not executed", and given the reason. Every result comes from a real run.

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
| safety fact: <the fact> | `<script or test>` | ran: <real output, trimmed> |

End with one line: all green, or what failed, wasn't executed, or was never red.
