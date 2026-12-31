---
name: implement
description: "Implement a design doc in code: execute inline or as internal vertical slices in subagents, one reviewed and validated commit per slice."
metadata:
  upstream: "mattpocock/skills@3e16bfae7f88 skills/engineering/implement-spec"
  changes: "Local fork adapted from implement-spec to implement a single versioned design doc (docs/design-docs/) with no tickets folder, glossary, or ADRs. Plans execution internally as a single inline pass or an in-memory task graph of vertical tracer-bullet slices (including expand-contract wide refactors and AGENTS.md updates for project-wide testing rules); runs slices one at a time on the current branch, inline or in fresh-context subagents sharing the checkout; per-slice review triaged by four criteria (Design adherence, Objective, Code standards, Risk) and code-validate before each commit; supports an optional caller-provided evidence log path outside the repo; blocked slices stashed, fix-forward and design contradictions handled; leaves the design doc free of commit checkboxes."
  adapted: "cursor/plugins@7ec19946f5c1 pstack/skills/blast-radius: the safety fact in the Risk criterion; pstack/skills/interrogate: the rule on reproduced failures, changed to judge them by consequence."
---

You have been provided a design doc describing a change to implement. Look at the path the caller passed, or under `docs/design-docs/`; if ambiguous, ask.

The goal is the entire design doc implemented on the current branch, one reviewed and validated commit per slice, one slice at a time. A slice's **evidence** is its `code-review` summary line and its `code-validate` table, both for the content it commits. A slice is committed only with its evidence.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the design doc, research notes, and previous commits. Don't duplicate information already available via pointers.

## Steps

1. Read the design doc in full (and any prior docs in `docs/design-docs/` it references). Note its absolute path for subagent briefs.

2. (optional) Use an **exploration subagent** to conduct any broad codebase or external-doc exploration required. Save its markdown notes in a directory outside the repo, accessible by all future subagents, so implementer subagents stay focused on implementation.

3. Work on the current branch. On the repository's default branch, create a branch for the change first (`git switch -c <branch>`). Run the discovery step of `code-validate` once and keep the commands it finds.

4. **Plan execution internally** (do not pause to ask the user about slicing granularity):

   - **Single inline pass** when the change fits comfortably in one context window and re-verifies cheaply (typically 1–3 files in one module, with no `## Sequence` constraints): work through the `Acceptance Criteria` in vertical TDD cycles and commit each logical slice through the Slice unit below.
   - **Internal slice graph (in memory)** when the change spans multiple modules or layers, touches many files, or the design doc includes `## Sequence`: decompose the `Acceptance Criteria` into narrow, end-to-end **tracer-bullet vertical slices**, each declaring its blocking edges:
     - Each slice cuts a narrow but complete path through every layer it touches, tests included, verifiable on its own and sized to fit in one fresh context window.
     - Put any prefactoring first ("make the change easy, then make the easy change").
     - **Wide refactors** (one mechanical change whose blast radius fans across the codebase so no vertical slice can land green alone): sequence as **expand–contract**. First expand (add the new form beside the old so nothing breaks); then migrate call sites in batches sized by blast radius, each blocked by expand, staying green batch to batch; finally contract (delete the old form once no caller remains, blocked by every migrate batch). When batches can't stay green alone, note the final integration slice where green is verified.
     - **Project-wide testing rules**: when `## Testing Seams` marks testing rules as project-wide and the repo's agent instructions (`AGENTS.md`, `CLAUDE.md`, or whichever it has) lack them, include a document slice that adds them there (creating `AGENTS.md` if none exists).

5. Run the frontier one slice at a time, in dependency order, through the **Slice unit** below, inline or in an **implementer subagent**, by size:

   - **Inline** for a slice small enough to hold in one context and re-verify cheaply: typically a single file or a change of a few dozen lines. The implementer runs the whole unit and commits.
   - **Subagent** when the slice spans multiple files or modules. Start it with a fresh context window, in the same checkout, and wait for it before the next slice starts. Its brief holds the absolute path of the design doc, the slice's scope and assigned `AC` IDs (plus any dependency context), the branch and its tip commit, any rule the caller set for committed files, the validation commands, the absolute path of the directory where the harness installed the skills (this skill's folder and its siblings), and a pointer to the `Slice unit` and `Criteria` sections of this `SKILL.md`.

   Small slices run inline: a fresh context per tiny slice costs more than the slice.

6. When a subagent reports, review its changes and commit them. To send a slice back, continue its implementer when the harness can, or start a new one with the original brief and the findings.

   1. **Check** that its report carries the `code-validate` table of the changes it leaves. When it doesn't, send the slice back to run Validate; after one attempt, the slice is blocked.
   2. **Review** the uncommitted changes with `code-review`, limited to the files the slice changed, with the design doc path. Triage each finding by the Criteria below. When any must be fixed, send the slice back with them: its implementer fixes them, runs Validate again, and reports. Re-review only the files a fix touched; after two fix rounds, record what remains as unresolved.
   3. **Commit** the slice's files with `git-commit`. Leave the design doc untouched by commit checkboxes.

   **Evidence log (caller option):** when the caller passes an evidence log path outside the repo, append each slice's structured block (slice scope and `AC`s, status, commit, `code-review` summary line, `code-validate` table, findings with dispositions, fix-forward notes, and open points decided) right after the slice finishes so long runs survive context compaction.

7. Then take the next slice of the **frontier**: a committed slice may unblock new ones.

8. When a user decision changes behavior that the design doc describes, edit the affected sections of the design doc (in its own commit) before the next slice starts. The design doc stays the **single source of truth** for what the code does.

9. Report in your reply, with no progress files in the repo: for each slice, its status (complete, partial, blocked, not started), commit, `AC`s met and unmet, its evidence, the findings fixed, waived (with justification) and unresolved, any earlier slice it changed, and the open points of the design doc you decided and how.

## Slice unit

The implementer, inline or a subagent, runs these in order. Run each skill named here in full: invoke it, or, when you can't, read its `SKILL.md` in the skills directory and follow it.

1. **Build** with `tdd`, at the seams listed in `## Testing Seams` of the design doc. A required seam the design doc doesn't cover blocks the slice.
2. **Review** (inline) with `code-review`, passing the design doc path and the exact files the slice will commit. Triage each finding by the Criteria below. Re-review only the files a fix touched; after two fix rounds, record what remains as unresolved. The orchestrator reviews a subagent's changes instead (step 6).
3. **Validate** with `code-validate`, for this slice's assigned `AC`s. When a step fails, go back to Build.
4. **Verify** each assigned acceptance criterion against the evidence, by "Criterion met" in the Criteria below.
5. **Commit** (inline) with `git-commit` once Validate is green on the files you commit and Review has run on them. A subagent leaves its changes uncommitted for the orchestrator (step 6). A slice whose deliverable is a document (such as updating `AGENTS.md`) is verified against the document instead of through Build and Validate.
6. **Report** as in step 9, with the files the slice changed, to whoever started the slice.

**Fix-forward.** When a slice must change code an earlier slice delivered, make the change in the current commit, update the earlier slice's tests in the same commit, and name the earlier slice or commit in the commit message. Earlier commits stay as they are. A fix made after the last slice is a commit of its own.

**Blocked slice.** The tests stay red, a must-fix finding on design adherence, objective, or risk stays unresolved, a seam is missing, or the evidence stays missing. One that bears only on code standards doesn't block: commit the slice with it recorded as unresolved. Set its changes aside with `git stash push --include-untracked -m "blocked slice <NN>" -- <the slice's files>` and name the stash in the report, so the next slice starts from the last commit. Skip the slice and every slice that depends on it, and continue with the rest of the frontier.

**Design contradiction.** Two lines of the design doc that can't both hold, or a change that contradicts one of them, stop all work: the contract itself is in question. An open point is one the design doc is silent on, not one it answers twice. Report the contradiction; the user decides which side is right.

**Shared resources.** The engineer's own app or database may run beside the slices. Confirm a dev-server port answers your own process before trusting it, and keep schema experiments off shared databases.

## Criteria

Four criteria judge each review finding during triage, and a whole run when someone scores it:

- **Design adherence**: the code matches the design doc's Behavioral Contract, Edge Cases & Error Handling, and Design & Shape. Every acceptance criterion is met, nothing falls in Out of Scope, and no contradiction is open.
- **Objective**: the problem in the design doc's Problem & Goal is solved end to end. The build and the tests pass, and the validation evidence shows the behavior.
- **Code standards**: the repo's documented standards and its lint hold, and every standards finding is fixed or validly waived.
- **Risk**: the business and engineering risks are stated (can the change be reversed? how far does its impact reach?), none is left open, and every waiver carries no risk. Scoring a whole run, the safety fact from `code-validate` is stated with how far its proof got; an unproven one needs a reason that holds, as a waiver does. A risk that the design doc records as accepted by the user is not open; check that the code stays within what was accepted.

**Triage.** Fix a finding when it bears on any criterion. A breach of a documented standard bears on code standards; a baseline smell from `code-review` is a judgement call and doesn't. Waive a finding only when it bears on no criterion and it is a matter of style, or its fix costs more than it is worth; record which of the two holds and why the waiver carries no risk. A security finding is never waived: fix it, or block the slice and escalate the finding to the user. A fix changes only what its finding needs: behavior the design doc doesn't ask for is a new finding, not a fix. A fix that changes only comments, docs, or local names needs no re-review once Validate is green.

**Reproduced failures.** A failure that a run reproduced is judged by its consequence instead. Fix it when it corrupts or loses data, moves money wrongly, or opens a security hole, however rare it is, or when normal use reaches it: it then bears on objective, and one left unresolved fails it. Any other may be waived: record who can reach it and what they would see. That the design doc doesn't mention it is not a reason to waive it.

**Disposition.** Every finding ends as fixed, waived, or unresolved, whoever reported it, and one with no disposition counts as unresolved. Those are the only three. A Break candidate that its rerun didn't reproduce, or whose output is what a design doc line asks for, isn't a finding: list it as dropped, with the reason. A reviewer's scope note is a finding too: when the behavior contradicts the design doc, it bears on design adherence. A reproduced failure that won't be fixed is a waiver, with its reason, whatever else it is called.

**Reasons.** The reason for a waiver, a drop, or an agent decision says how far its proof got, as the safety fact does: ran, pointed, or unproven. An unproven reason can't set aside a reproduced failure, or anything that touches data, money, or security.

**Criterion met.** An acceptance criterion is met when its check ran green and was seen red; a missing live check alone doesn't fail it. One whose only proof is "not executed" or "never red" is not met. Proof that can exist only after the branch is pushed, such as its first CI run, is the exception: the criterion is met when the same commands pass locally, and the report lists it as pending. A document's criterion is met when the document says what it asks for.

**No evidence, no pass.** When a whole run is scored, a slice that changed code needs its evidence. Without its `code-review` summary line it fails design adherence and code standards; without its `code-validate` table it fails design adherence, objective, and code standards. A review that never ran has no findings, and that is not a clean review.
