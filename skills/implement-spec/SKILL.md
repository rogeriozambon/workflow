---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code: run the tickets as a task graph, inline or in subagents, one reviewed and validated commit per ticket."
metadata:
  upstream: "mattpocock/skills@3e16bfae7f88 skills/engineering/implement-spec"
  changes: "Local fork, formerly named implement. No issue tracker, draft PR, or merger subagent: tickets live in docs/specs/<slug>/ and integrate into the current branch by cherry-pick; model-invocable; inline or subagent by size; per-ticket review triaged by four criteria, code-validate before each commit, git-commit; blocked tickets, fix-forward and spec contradictions handled; subagents report back instead of writing files; subagent worktrees created with git when the harness doesn't create them; the orchestrator reviews each subagent's commit before integrating it, and a commit reaches the integration branch only with its code-review summary line and code-validate table; subagents get the skills directory."
  adapted: "cursor/plugins@7ec19946f5c1 pstack/skills/blast-radius: the safety fact in the Risk criterion; pstack/skills/interrogate: a reproduced Break finding is never waived."
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec. They live in `docs/specs/<slug>/` (`spec.md` and `tickets/`); if you weren't told which feature, ask.

The goal is the entire spec implemented on a single **integration branch**, one reviewed and validated commit per ticket. A ticket's **evidence** is its `code-review` summary line and its `code-validate` table, both for its final commit. A commit reaches the integration branch only with its evidence.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

## Steps

1. Read the spec and tickets to understand the task graph. Note their absolute paths: when they are uncommitted, a subagent's worktree doesn't have them.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. The **integration branch** is the current branch. On the repository's default branch, isolate first with `git-worktree`. Run the discovery step of `code-validate` once and keep the commands it finds.

4. Run each frontier ticket through the **ticket unit** below, inline or in an **implementer subagent**, by size:

   - **Inline** for a ticket small enough to hold in one context and re-verify cheaply: typically a single file or a change of a few dozen lines. It commits straight onto the integration branch.
   - **Subagent** when the ticket spans multiple files or modules, or when independent tickets should progress in parallel. Give it its own worktree: when the harness creates one for a subagent (`isolation: "worktree"` in Claude Code), use that; otherwise create it from the integration branch's tip with `git worktree add <dir> -b <branch> <tip>`, in a directory outside the checkout or gitignored, and tell the subagent to work only inside it. Start it with a fresh context window, in the background where possible. Its brief holds the worktree's absolute path, the absolute paths of the spec and its ticket, the integration branch and its tip commit, the validation commands, the absolute path of the directory where the harness installed the skills (this skill's folder and its siblings), and a pointer to the Ticket unit and Criteria sections of this skill's `SKILL.md`.

   Tickets that touch the same files run one after another. Small ones go to **one** implementer subagent, in dependency order: a fresh context per tiny ticket costs more than the ticket.

5. When a subagent's ticket is done, review it and integrate it. To send a ticket back, continue its implementer when the harness can, or start a new one on the same worktree.

   1. **Check** that its report carries the `code-validate` table of the commit it delivers. When it doesn't, send the ticket back to run Validate; after one attempt, the ticket is blocked.
   2. **Review** the commit with `code-review`: fixed point its parent, end point the commit, and the spec path. Triage each finding by the Criteria below. When any must be fixed, send the ticket back with them: its implementer fixes them, runs Validate again, folds the fixes into the ticket's commit, catches up, and reports. Re-review only the files a fix touched; after two fix rounds, record what remains as unresolved.
   3. **Integrate**: cherry-pick the commit onto the integration branch. On a conflict, send the ticket back to rebase onto the new tip and resolve it; after one attempt, the ticket is blocked. Then tick `- [x]` in the ticket file for each criterion the ticket's report backs.

6. If this changes the **frontier** of available tickets, start the tickets it opens.

7. When a user decision changes behaviour that the spec or a ticket describes, edit the affected spec sections and tickets in that same turn, before the next ticket starts. The spec stays the **single source of truth** for what the code does.

8. When the frontier is empty, remove the worktrees and branches of the subagents whose commits are integrated. Keep a blocked ticket's worktree and name it in the report.

9. Report in your reply, with no progress files: for each ticket, its status (complete, partial, blocked, not started), commit, criteria met and unmet, its evidence, the findings fixed, waived (with justification) and unresolved, any earlier ticket it changed, and the open points of the spec you decided and how.

## Ticket unit

The implementer, inline or a subagent, runs these in order. Run each skill named here in full: invoke it, or, when you can't, read its `SKILL.md` in the skills directory and follow it.

1. **Base** (subagent): confirm the worktree starts at the integration branch tip. If it doesn't, move its branch there with `git switch -C <its branch> <tip>`; the worktree holds no work yet.
2. **Build** with `tdd`, at the seams the spec lists. A seam the spec doesn't cover blocks the ticket.
3. **Review** (inline) with `code-review`, passing the spec path and the exact files the ticket will commit. Triage each finding by the Criteria below. Re-review only the files a fix touched; after two fix rounds, record what remains as unresolved. The orchestrator reviews a subagent's commit instead (step 5).
4. **Validate** with `code-validate`, for this ticket. When a step fails, go back to Build.
5. **Verify** each acceptance criterion against the evidence.
6. **Commit** with `git-commit` once Validate is green on the files you commit and, inline, Review has run on them. A ticket whose deliverable is a document (spec, glossary, ADR) produces no commit: verify it against the document instead.
7. **Catch up** (subagent): rebase onto the integration branch's current tip, resolve any conflict, and run Validate again if anything changed.
8. **Report** as in step 9, to whoever started the ticket.

**Fix-forward.** When a ticket must change code an earlier ticket delivered, make the change in the current commit, update the earlier ticket's tests in the same commit, and name the earlier ticket in the commit message. Earlier commits stay as they are.

**Blocked ticket.** The tests stay red, a must-fix finding stays unresolved, a seam is missing, the evidence stays missing, or an integration conflict stays unresolved. Skip the ticket and every ticket that depends on it, and continue with the rest of the frontier.

**Spec contradiction.** A change that contradicts the spec or a ticket (the contract itself is in question) stops all work. Report it; the user decides which side is right.

**Shared resources.** Worktrees isolate files, not ports or databases. With tickets running in parallel, confirm a dev-server port answers your own process before trusting it, and keep schema experiments off shared databases.

## Criteria

Four criteria judge each review finding during triage, and a whole run when someone scores it:

- **Spec adherence**: the code does what the spec and its tickets say. Every acceptance criterion is met, nothing falls outside the scope, and no contradiction is open.
- **Objective**: the problem in the spec's Problem Statement is solved end to end. The build and the tests pass, and the validation evidence shows the behaviour.
- **Code standards**: the repo's documented standards and its lint hold, and every standards finding is fixed or validly waived.
- **Risk**: the business and engineering risks are stated (can the change be reversed? how far does its impact reach?), none is left open, and every waiver carries no risk. Scoring a whole run, the safety fact from `code-validate` is stated with how far its proof got; an unproven one needs a reason that holds, as a waiver does.

**Triage.** Fix a finding when it bears on any criterion. A breach of a documented standard bears on code standards; a baseline smell from `code-review` is a judgement call and doesn't. Waive a finding only when it bears on no criterion and it is a matter of style, or its fix costs more than it is worth; record which of the two holds and why the waiver carries no risk. A security finding is never waived: fix it, or block the ticket and escalate the finding to the user. A Break finding that a rerun reproduced is never waived either: it bears on objective, and one left unresolved fails it.

**No evidence, no pass.** When a whole run is scored, a ticket that changed code needs its evidence. Without its `code-review` summary line it fails spec adherence and code standards; without its `code-validate` table it fails spec adherence, objective, and code standards. A review that never ran has no findings, and that is not a clean review.
