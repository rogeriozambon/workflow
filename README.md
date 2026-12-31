# workflow

Agent skills that take a software change from a topic to a draft merge request. The engineer plans and decides; the agent works on a branch of its own, writes a versioned design doc, builds each slice test-first, reviews and validates it, and publishes only what an independent score allows.

## How it works

`/workflow <topic>` runs four phases:

1. **Branch.** The run starts from a clean checkout and works on its own `agent/<task>` branch, or on the worktree's branch when you start it in one.
2. **Plan, with you.** The agent restates the goal, the problem, and what would show the change is done, and you confirm or correct it. `grilling` interviews you one question at a time, sharpening terms, probing concrete edge-case scenarios, and cross-checking the codebase and existing design docs. `design-doc` drafts a single design doc at `docs/design-docs/YYYY-MM-DD-<slug>.md` (two shapes when crossing a module boundary, testing seams, behavioral contract, edge cases, decisions made without asking, acceptance criteria). A read-only subagent then runs **Break the design** against existing code (anti-quota: zero findings is valid) looking for situations where following the design to the letter loses money or data, violates an invariant, or leaves someone stuck. You review the draft, shape, seams, silent decisions, and any Break findings in one approval checkpoint; the agent applies your decisions and commits the design doc on the branch.
3. **Implement, on its own.** `implement` reads the design doc and decides internally whether to run inline or decompose into vertical slices in subagents sharing the checkout (including updating `AGENTS.md` when project-wide testing rules emerge). Each slice is built with `tdd`, reviewed with `code-review`, validated with `code-validate`, and committed with `git-commit`. `code-validate` shows each acceptance criterion's check going red at least once and, when the repo has a verification skill, drives the criterion on the running app. The orchestrator reviews each subagent's changes before committing them, and a slice is committed only with its review and its validation on record.
4. **Close, on its own.** `git-sync` rebases the branch. `code-review` sends two adversaries to break it and keeps only the failures a rerun reproduces; those that touch data, money, or security, or that normal use reaches, get a fix. `code-validate` checks the whole branch and proves the one fact the change is safe because of, and an independent evaluator subagent scores the run from the design doc, the run's evidence log, the diff, and the commit history. When the score fails on something that can be fixed, the agent fixes it and a new evaluator scores once more. The final score picks the action:

| Score | Action |
|---|---|
| design adherence, objective, or risk fails, on anything a change to the repo could fix | commits only |
| one of them fails, only on what waits for your decision | commits + push + draft MR/PR that opens with each decision to make |
| those three pass, code standards fails | commits + push |
| all four pass | commits + push + draft MR/PR |

The four criteria, defined once in `implement`:

- **Design adherence**: every acceptance criterion met, code matches the behavioral contract, edge cases, and shape, nothing in out of scope, no open contradiction with the design doc.
- **Objective**: the design doc's problem solved end to end; the build and the tests pass, and the evidence shows the behavior.
- **Code standards**: the repo's documented standards and its lint hold; every standards finding is fixed or waived with a sound reason.
- **Risk**: business and engineering risks are stated, none is open except the ones you accepted in the design doc, no waiver hides one, and the change's safety fact is proven or its gap justified.

An acceptance criterion counts as met only when its check ran green and was seen red. Zero findings count only from a review that ran. A slice with no review on record fails design adherence and code standards, and one with no validation also fails objective.

Review findings go through triage: a finding that touches any criterion gets fixed, a security finding is never waived, and a style finding may be waived with a written justification. A failure that a run reproduced is judged by its consequence: it gets fixed when it affects data, money, or security, or when normal use reaches it, and waived otherwise, with who can reach it and what they would see. Every finding ends as fixed, waived, or unresolved.

The design doc (`docs/design-docs/YYYY-MM-DD-<slug>.md`) is the single planning document, versioned on the run's branch so it ships with the MR/PR and serves as architectural memory across runs. No planning files stay out of git inside the repository: while a run executes, raw slice evidence is appended to a temporary log under `/tmp/` outside the repo for the evaluator and compaction safety, then removed when the run finishes cleanly. Project-wide testing rules go into the repo's agent instructions (`AGENTS.md`, `CLAUDE.md`, or whichever it has) as a slice of the run.

Merging, approving, marking a draft ready, force pushes, popping or dropping a stash, deleting the run's branch, and removing a worktree stay with the engineer.

## Skills

| Phase | Skill | Role | Origin |
|---|---|---|---|
| Entry | `workflow` | runs the four phases | local + pstack + agentic-docs-templates passages |
| Plan | `grilling` | asks one question at a time with a recommended answer, sharpening terms and probing scenarios against the repo | Matt Pocock, fork |
| Plan | `design-doc` | synthesizes the interview into a versioned design doc under `docs/design-docs/` | local + pstack + agentic-docs-templates passages |
| Implement | `implement` | implements the design doc inline or via internal vertical slices; defines the four criteria | Matt Pocock, fork + pstack passages |
| Implement | `tdd` | builds each slice test-first at the agreed seams | Matt Pocock, fork + pstack passage |
| Implement | `codebase-design` | seam and deep-module vocabulary that `tdd` consults | Matt Pocock, fork |
| Implement, Close | `code-review` | per slice, standards and design; on the whole branch, break | Matt Pocock, fork + pstack passage |
| Implement, Close | `code-validate` | finds and runs the repo's build, tests, and lint; produces the evidence | local + pstack passages |
| Implement | `git-commit` | one Conventional Commits commit per slice | local |
| Close | `git-sync` | rebase onto the default branch; push when the score allows | local |
| Close | `git-pr` | draft MR/PR through `glab` or `gh` | local + pstack passage |
| Writing | `unslop` | checks the design doc, MR/PR body, and final reply for AI tells | local |
| Optional | `git-worktree` | creates a worktree to run `/workflow` in; you invoke it (see Usage) | local |
| Optional | `create-verification-skill` | generates the repo's `verify-<app>` skill, which `code-validate` drives for the live check; you invoke it (see Usage) | pstack, fork |
| Optional | `maintain-verification-skill` | audits a `verify-<app>` skill against the app and ships proven corrections; you invoke it (see Usage) | pstack, fork |
| Optional | `research` | has a background agent answer a question from primary sources and save the findings as a Markdown file | Matt Pocock, unchanged |
| Optional | `retro` | looks back on a session and suggests improvements to the agent's environment; you invoke it | Matt Pocock, fork |
| Optional | `writing-for-agents` | reference for writing skills and agent instruction files; `retro` consults it | Matt Pocock, fork |
| Optional | `correct` | finds the mistakes agents repeat in a repo and makes each one impossible, or adds a check that catches it; you invoke it | pstack, unchanged |

The Matt Pocock forks drop upstream issue-tracker coupling and adapt `implement` to work directly from a single versioned design doc under `docs/design-docs/`. The two verification skills, forked from pstack, verify deterministic flows (scripts, mock stubs, a scenario matrix) instead of user journeys. Each fork records its upstream commit and its changes in the `metadata` field of its `SKILL.md`. Passages adapted from [pstack](https://github.com/cursor/plugins/tree/main/pstack) and [agentic-docs-templates](https://github.com/Sukitly/agentic-docs-templates) are recorded under `metadata.adapted`.

## Install

Copy the skills into your harness's skills directory:

| Harness | Skills directory |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` (or `~/.codex/skills/`) |
| Cursor | `~/.cursor/skills/` |
| Antigravity | `~/.gemini/config/skills/` |
| Pi | `~/.pi/agent/skills/` (or `~/.agents/skills/`) |
| Hermes Agent | `~/.hermes/skills/` |

```bash
cp -r skills/* <skills-directory>/
```

This overwrites skills with the same names, so back up the directory first.

Requirements:

- an agent harness that loads skills and runs subagents, such as Claude Code, Codex, Cursor, Antigravity, Pi, or Hermes Agent
- git 2.30 or later
- `glab` (GitLab) or `gh` (GitHub), signed in, to open merge requests or pull requests

## Usage

Only you can start a run: `/workflow` is not model-invoked.

### When to use it

Every run goes through the whole plan, a review by separate agents, the break, and the score, whatever the size of the change. Choose by what a mistake would cost, not by the number of lines: ten lines in a refund deserve a run.

For a change that is small and easy to undo, call the skills you need on their own, such as `tdd`, `code-review`, and `git-pr`.

### On your checkout

This is the default. One run per checkout at a time.

1. Commit or stash your own changes. A run starts only from a clean working tree, and stops and reports when it finds changes.
2. Run `/workflow <topic>`. The run creates `agent/<task>` from the default branch and works there. When it ends, your checkout is still on that branch, so you can review the work in place.
3. The final reply's Cleanup section has the commands to return to your branch and delete the run's branch.

### In a worktree

Use a worktree to run more than one `/workflow` on the same repository at once, or to keep working in your checkout while a run goes on.

1. Run `/git-worktree <task>`. It creates a worktree and its `agent/<task>` branch from the default branch.
2. Start a new agent session inside the worktree's directory, and run `/workflow <topic>` there. The run adopts the worktree's branch.
3. The final reply's Cleanup section has the commands to remove the worktree and delete its branch.

A worktree is a fresh directory, so dependencies and build caches start cold and your IDE indexes it again. Worktrees don't isolate ports or databases: two runs that start the same app need different ports.

### Verification skill

`code-validate` drives each acceptance criterion on the running app when the repo has a `verify-<app>` skill. Both skills below run outside `/workflow`, in the repo you want to verify.

1. Run `/create-verification-skill` once per app. You pick the scope and answer the decisions; the agent surveys the flows, writes the scripts and mock stubs, and runs them end to end before handing the skill over. A later run with another scope extends the same `verify-<app>`.
2. Run `/maintain-verification-skill` when the app changes. It checks every script against the source, runs every script live, and opens at most one PR of proven corrections.

## Extending

To read a new kind of input, such as a GitLab issue or a Confluence page, create a skill whose description names that source. Before the grill, the workflow reads any external material the topic points to with the skill that handles that source. No other change is needed.

Two rules keep the skills free of conflicts: each skill works on its own and never mentions the workflow, and when the workflow needs a different behavior, the skill defines it as an option the workflow chooses.

## Repository layout

`skills/` holds one folder per skill, laid out as installed in a harness's skills directory.

## License

MIT, see [LICENSE](LICENSE). The skills derived from other projects keep their MIT notices in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
