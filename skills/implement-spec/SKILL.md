---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code: run the tickets as a task graph, inline or in subagents, one reviewed and validated commit per ticket."
metadata:
  upstream: "mattpocock/skills@3e16bfae7f88 skills/engineering/implement-spec"
  changes: "Local fork, formerly named implement. No issue tracker, draft PR, or merger subagent: tickets live in a folder the caller names, docs/specs/<slug>/ by default, and run one at a time on the current branch; model-invocable; inline or subagent by size, a subagent sharing the checkout and leaving its changes uncommitted; per-ticket review triaged by four criteria, with a disposition for every finding and no re-review of a fix to comments or local names; code-validate before each commit, git-commit; the orchestrator reviews a subagent's changes and commits them only with their code-review summary line and code-validate table; blocked tickets stashed, a finding only on code standards not blocking its ticket, fix-forward and spec contradictions handled; subagents report back instead of writing files; subagents get the skills directory."
  adapted: "cursor/plugins@7ec19946f5c1 pstack/skills/blast-radius: the safety fact in the Risk criterion; pstack/skills/interrogate: the rule on reproduced failures, changed to judge them by consequence."
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec. They live in the folder you were given, or in `docs/specs/<slug>/` (`spec.md` and `tickets/`); if you weren't told which feature, ask.

The goal is the entire spec implemented on the current branch, one reviewed and validated commit per ticket, one ticket at a time. A ticket's **evidence** is its `code-review` summary line and its `code-validate` table, both for the content it commits. A ticket is committed only with its evidence.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

## Steps

1. Read the spec and tickets to understand the task graph. Note their absolute paths for the briefs, with those of the glossary and ADRs when the project has them.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Work on the current branch. On the repository's default branch, create a branch for the spec first (`git switch -c <branch>`). Run the discovery step of `code-validate` once and keep the commands it finds.

4. Run the frontier one ticket at a time, in dependency order, through the **ticket unit** below, inline or in an **implementer subagent**, by size:

   - **Inline** for a ticket small enough to hold in one context and re-verify cheaply: typically a single file or a change of a few dozen lines. The implementer runs the whole unit and commits.
   - **Subagent** when the ticket spans multiple files or modules. Start it with a fresh context window, in the same checkout, and wait for it before the next ticket starts. Its brief holds the absolute paths of the spec, its ticket, and the glossary and ADRs, the branch and its tip commit, any rule the caller set for the files it commits, the validation commands, the absolute path of the directory where the harness installed the skills (this skill's folder and its siblings), and a pointer to the Ticket unit and Criteria sections of this skill's `SKILL.md`.

   Small tickets run inline: a fresh context per tiny ticket costs more than the ticket.

5. When a subagent reports, review its changes and commit them. To send a ticket back, continue its implementer when the harness can, or start a new one with the original brief and the findings.

   1. **Check** that its report carries the `code-validate` table of the changes it leaves. When it doesn't, send the ticket back to run Validate; after one attempt, the ticket is blocked.
   2. **Review** the uncommitted changes with `code-review`, limited to the files the ticket changed, with the spec path. Triage each finding by the Criteria below. When any must be fixed, send the ticket back with them: its implementer fixes them, runs Validate again, and reports. Re-review only the files a fix touched; after two fix rounds, record what remains as unresolved.
   3. **Commit** the ticket's files with `git-commit`. Then tick `- [x]` in the ticket file for each criterion the ticket's report backs.

6. Then take the next ticket of the **frontier**: a committed ticket may open new ones.

7. When a user decision changes behaviour that the spec or a ticket describes, edit the affected spec sections and tickets in that same turn, before the next ticket starts. The spec stays the **single source of truth** for what the code does.

8. Report in your reply, with no progress files: for each ticket, its status (complete, partial, blocked, not started), commit, criteria met and unmet, its evidence, the findings fixed, waived (with justification) and unresolved, any earlier ticket it changed, and the open points of the spec you decided and how.

## Ticket unit

The implementer, inline or a subagent, runs these in order. Run each skill named here in full: invoke it, or, when you can't, read its `SKILL.md` in the skills directory and follow it.

1. **Build** with `tdd`, at the seams the spec lists. A seam the spec doesn't cover blocks the ticket.
2. **Review** (inline) with `code-review`, passing the spec path and the exact files the ticket will commit. Triage each finding by the Criteria below. Re-review only the files a fix touched; after two fix rounds, record what remains as unresolved. The orchestrator reviews a subagent's changes instead (step 5).
3. **Validate** with `code-validate`, for this ticket. When a step fails, go back to Build.
4. **Verify** each acceptance criterion against the evidence, by "Criterion met" in the Criteria below.
5. **Commit** (inline) with `git-commit` once Validate is green on the files you commit and Review has run on them. A subagent leaves its changes uncommitted for the orchestrator (step 5). A ticket whose deliverable is a document is verified against the document instead of through Build and Validate. A planning document (spec, glossary, ADR) produces no commit; a document the repo keeps, such as `AGENTS.md`, gets one.
6. **Report** as in step 8, with the files the ticket changed, to whoever started the ticket.

**Fix-forward.** When a ticket must change code an earlier ticket delivered, make the change in the current commit, update the earlier ticket's tests in the same commit, and name the earlier ticket in the commit message. Earlier commits stay as they are. A fix made after the last ticket is a commit of its own, so its ticket ends with more than one.

**Blocked ticket.** The tests stay red, a must-fix finding on spec adherence, objective, or risk stays unresolved, a seam is missing, or the evidence stays missing. One that bears only on code standards doesn't block: commit the ticket with it recorded as unresolved. Set its changes aside with `git stash push --include-untracked -m "blocked ticket <NN>" -- <the ticket's files>` and name the stash in the report, so the next ticket starts from the last commit. Skip the ticket and every ticket that depends on it, and continue with the rest of the frontier.

**Spec contradiction.** Two lines of the spec or its tickets that can't both hold, or a change that contradicts one of them, stop all work: the contract itself is in question. An open point is one the spec is silent on, not one it answers twice. Report the contradiction; the user decides which side is right.

**Shared resources.** The engineer's own app or database may run beside the tickets. Confirm a dev-server port answers your own process before trusting it, and keep schema experiments off shared databases.

## Criteria

Four criteria judge each review finding during triage, and a whole run when someone scores it:

- **Spec adherence**: the code does what the spec and its tickets say. Every acceptance criterion is met, nothing falls outside the scope, and no contradiction is open.
- **Objective**: the problem in the spec's Problem Statement is solved end to end. The build and the tests pass, and the validation evidence shows the behaviour.
- **Code standards**: the repo's documented standards and its lint hold, and every standards finding is fixed or validly waived.
- **Risk**: the business and engineering risks are stated (can the change be reversed? how far does its impact reach?), none is left open, and every waiver carries no risk. Scoring a whole run, the safety fact from `code-validate` is stated with how far its proof got; an unproven one needs a reason that holds, as a waiver does. A risk that the spec records as accepted by the user is not open; check that the code stays within what was accepted.

**Triage.** Fix a finding when it bears on any criterion. A breach of a documented standard bears on code standards; a baseline smell from `code-review` is a judgement call and doesn't. Waive a finding only when it bears on no criterion and it is a matter of style, or its fix costs more than it is worth; record which of the two holds and why the waiver carries no risk. A security finding is never waived: fix it, or block the ticket and escalate the finding to the user. A fix changes only what its finding needs: behaviour the spec doesn't ask for is a new finding, not a fix. A fix that changes only comments or local names needs no re-review once Validate is green.

**Reproduced failures.** A failure that a run reproduced is judged by its consequence instead. Fix it when it corrupts or loses data, moves money wrongly, or opens a security hole, however rare it is, or when normal use reaches it: it then bears on objective, and one left unresolved fails it. Any other may be waived: record who can reach it and what they would see. That the spec doesn't mention it is not a reason to waive it.

**Disposition.** Every finding ends as fixed, waived, or unresolved, whoever reported it, and one with no disposition counts as unresolved. Those are the only three. A Break candidate that its rerun didn't reproduce, or whose output is what a spec line asks for, isn't a finding: list it as dropped, with the reason. A reviewer's scope note is a finding too: when the behaviour contradicts the spec, it bears on spec adherence. A reproduced failure that won't be fixed is a waiver, with its reason, whatever else it is called.

**Reasons.** The reason for a waiver, a drop, or an agent decision says how far its proof got, as the safety fact does: ran, pointed, or unproven. An unproven reason can't set aside a reproduced failure, or anything that touches data, money, or security.

**Criterion met.** An acceptance criterion is met when its check ran green and was seen red; a missing live check alone doesn't fail it. One whose only proof is "not executed" or "never red" is not met. Proof that can exist only after the branch is pushed, such as its first CI run, is the exception: the criterion is met when the same commands pass locally, and the report lists it as pending. A document's criterion is met when the document says what it asks for.

**No evidence, no pass.** When a whole run is scored, a ticket that changed code needs its evidence. Without its `code-review` summary line it fails spec adherence and code standards; without its `code-validate` table it fails spec adherence, objective, and code standards. A review that never ran has no findings, and that is not a clean review.
