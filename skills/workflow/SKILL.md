---
name: workflow
description: Run the full branch → grill → design-doc → implement → close workflow in one pass. The argument is the topic to grill, the same input you would give to /grilling.
argument-hint: "The topic or idea to grill and then implement (same input as /grilling)."
disable-model-invocation: true
metadata:
  adapted: "cursor/plugins@7ec19946f5c1 pstack/skills/in-your-own-words: the Restate step in Plan; pstack/skills/interrogate: the Break step in Close; Sukitly/agentic-docs-templates AGENTS.md: anti-quota rule in Break the design and banning doc-anchor comments in code."
---

# Workflow

The engineer plans and decides; the agent branches, designs, implements, reviews, and reports. Every run takes the same steps, each sized to the work.

Invoking this workflow is the engineer's request for every subagent its steps and skills call for: the one that breaks the design, implementers, reviewers, Break adversaries, and the evaluator. Start them without asking. A review or Break done by the agent that wrote the code doesn't count as one. When the harness supports one-shot timers cancelled on a subagent's reply, set one (3 to 5 minutes) for each subagent you start; if it fires while the subagent is still stalled with no progress, kill it and start a fresh one.

## Definition of done

A run is complete only when all of these exist:

- [ ] the design doc written by `design-doc`, checked by Break the design, approved by the engineer, and (git only) committed on the branch
- [ ] (git only) at least one commit per slice that changes code
- [ ] the evidence of every slice that changes code, recorded for the evaluator: its `code-validate` table and (git only) its `code-review` summary line
- [ ] (git only) the Break review of the whole branch
- [ ] the final score by the evaluator, pass or fail
- [ ] the final reply with summary, evidence, score, action taken, and Cleanup commands

The final reply states each item as done or missing. With an item missing, the run is not finished.

## 1. Branch

The run works in the checkout the session started in, on a branch of its own.

Take the first case that holds:

1. **Resumed run.** The current branch is this run's branch: stay on it, with whatever the run left in the tree.
2. **Named branch.** The engineer names the branch to work on: use it.
3. **Fresh branch.** The current branch is not the default branch and has no commits of its own (`git rev-list --count origin/<default>..HEAD` prints 0), such as the branch a worktree was just created with, and nothing shows that it belongs to other work: its name fits the topic, or is one the harness generated for a new worktree. Adopt it.
4. **New run.** Anything else: create `agent/<task>` from the remote's default branch, after `git fetch origin`. The task name is a short kebab-case name for the topic plus a short unique suffix, such as `invoice-export-3f9a1`.

In cases 3 and 4 the tree must be clean: when `git status --short` lists changes, stop and report them, because they belong to the engineer. In case 4, record the branch the checkout was on, for Cleanup.

**No git.** When the repository has no `.git`, skip the branch, the commits, the rebase, and the publishing. Plan, implementation, and scoring still happen; where a record asks for a commit, write "no commit: no git".

## 2. Plan

The design doc is the single planning document, versioned on the run's branch at `docs/design-docs/YYYY-MM-DD-<slug>.md` (in the current checkout or linked worktree). No planning files stay out of git inside the repository.

1. When the topic points to external material (an issue, a merge request, a document, a link), read it first with the skill that handles that source.
2. **Restate**, in your own words, the goal, the problem, and what would show the change is done. Work from whatever the run started from: the topic alone, or the material it points to. Name what that input leaves out and the plan needs. The step is done when the engineer confirms the restatement or corrects it.
3. Invoke `grilling` with the topic and the confirmed restatement.
4. Invoke `design-doc` in **draft mode** so it writes `docs/design-docs/YYYY-MM-DD-<slug>.md` without asking the engineer yet. Check the draft against the patterns of `unslop`.
5. **Break the design.** Start one read-only subagent with the paths of the draft design doc and the code, and one question: if someone implements this design doc to the letter, in what concrete situation does someone lose money or data, violate an invariant, or get stuck with no way out? It traces each rule against what the code already does, for a call at the same moment, a call whose answer was lost just before the rule applies, and a change someone made by hand outside the code. **Anti-quota:** report only concrete paths not already covered by `Edge Cases & Error Handling`, at most five situations, with the steps, the design doc line or silence behind them, and who loses what. Zero findings is a valid result.
6. **Approve once.** Present the draft design doc to the engineer in a single checkpoint: highlight the chosen shape, the testing seams, any `## Sequence` or `AGENTS.md` updates, every row in `## Decisions Made Without Asking` (stopping on any `⚠️ smallest change`), and each Break finding with a recommendation. Write every accepted decision into the design doc.
7. **Commit the design doc** on the branch with `git-commit` (`docs: add design doc for <slug>`). (Without git, keep the file on disk.)

Once the design doc is committed, carry on to the end without waiting for input.

## 3. Implement

The design doc must exist and (with git) be committed on the branch; if it doesn't, go back to Plan.

Keep an ephemeral raw **evidence log** outside the repository at `/tmp/workflow-<repo>-<branch-slug>.md` (where `<repo>` is the repository directory basename and `<branch-slug>` is the branch name with `/` replaced by `-`; without git, use the current directory basename and topic slug). A resumed run reconnects to the same path automatically. Initialize it (if missing) with the branch, base commit, and design doc path.

Invoke `implement` with:

- the design doc path,
- the evidence log path (`/tmp/workflow-<repo>-<branch-slug>.md`), so each slice appends its evidence as it finishes, and
- these rules for committed files, which go into every implementer's brief: never cite the temporary evidence log, and never write design-doc section anchors (such as `P1`, `B2`, `§3`, or `@design`) in code or test comments (comments explain why the code is written that way, not which doc section to look up).

From here to the end, take every step without asking. Where the design doc leaves a point open, take the most conservative reading and record it under "Agent decisions" in the evidence log.

## 4. Close

A **fix round** in Close is the fix, one review of it by separate agents, and the corrections that review calls for. There is one after the Break and one after the first score, in place of the Slice unit's two; what still needs fixing then is unresolved.

When `implement` reports:

1. **Rebase** onto the remote's default branch with `git-sync`. On a conflict, stop and report, keeping the evidence log in `/tmp/` and naming its path.
2. **Break** the whole branch with `code-review`, Break axis only, from the merge base with the default branch, with the design doc path. Triage each verified finding by the Criteria section of `implement`. Fix the ones that must be fixed through its Slice unit, with the finding's repro as the red test, and name in the commit message the slice or commit whose code the fix changes.
3. **Validate** the whole branch with `code-validate`.
4. **Complete the evidence log.** Append the closing results to `/tmp/workflow-<repo>-<branch-slug>.md` in a command of its own, then read the file back. For the current tip it must hold every slice's evidence and findings, the Break findings with repros and fix commits (plus dropped counts and reasons), the closing `code-validate` table with the safety fact, whether the change can be reversed, and all agent decisions (including any mid-run edits to the design doc). Start the evaluator only then.
5. **Score** with an independent, read-only evaluator subagent. It applies the four criteria in the Criteria section of the `implement` skill's `SKILL.md` (give it the absolute path where the harness installed that skill) to the whole run: it reads the design doc, the evidence log file, the diff, and the commit history, and returns pass or fail per criterion, with evidence. Tell it to judge only by that section, because the rest of the file instructs the implementer. Besides that, give it paths and commits only: anything that explains the run belongs in the evidence log. It also audits every waiver: a justification that doesn't hold, or that hides a risk, fails the criterion of its finding.
6. **Settle** the evaluator's findings: triage each one like a review finding, whatever the score, and record its disposition in the evidence log. When a criterion failed or a finding must be fixed, fix it through the Slice unit, repeat steps 3 and 4, and score once more with a new evaluator. The second score is final: what it finds goes into the evidence log without another round. When nothing the evaluator named can be fixed, the first score stands.
7. **Act** on the final score:

   | Score | Action |
   |---|---|
   | design adherence, objective, or risk fails, on anything a change to this repo could fix | commits only |
   | one of them fails, only on what waits for the engineer's decision | commits + push + draft MR/PR, with `git-pr`, its body opening with each decision to make and who loses what |
   | those three pass, code standards fails | commits + push, with `git-sync` |
   | all four pass | commits + push + draft MR/PR, with `git-pr` |

   When opening an MR/PR, check its body against the patterns of `unslop` before creating it.

8. **Finish and reply**: remove the temporary evidence log in `/tmp/` once the run completes cleanly. Reply with a concise summary covering: the design doc path, slices and commits, closing `code-validate` table and safety fact, findings (fixed, waived with justification, unresolved), agent decisions, final score and action taken (with MR/PR link if opened), the Definition of done checklist, and Cleanup commands.

## Publishing

Reading from the hosting service (merge requests, issues, pipelines) is always allowed. Writing to it happens only through the table in Close. Merging, marking a draft ready, requesting reviewers, force pushes, popping or dropping a stash, deleting the run's branch, and removing the worktree a run works in belong to the engineer. Before a removal the engineer asks for, list what would be lost (uncommitted files, unpushed commits) and wait for confirmation.

## Stops

A design contradiction reported by `implement` and a rebase conflict in Close stop all work. A blocked slice stops only itself and the slices that depend on it. On any stop, keep the temporary evidence log in `/tmp/` with the stop reason recorded and name its path in your reply.

## Evidence log

`/tmp/workflow-<repo>-<branch-slug>.md`, written outside the repository as raw machine-readable input for the evaluator and compaction safety (no polish or `unslop` needed). Append as each slice completes and at Close:

```
# <branch>
base → tip · design doc path

## Slices           scope and ACs, status, commit, criteria met, notes (fix-forward, stashes)
## Evidence         code-validate tables: per slice + closing run (with safety fact)
## Findings         per slice: code-review summary line; fixed, waived (with justification), unresolved
                    Break: verified findings with repro and fix commit, waived, unresolved,
                    dropped (count and reasons)
                    evaluator: each finding with its disposition
## Agent decisions  open points of the design doc and the reading taken; any mid-run edit to the
                    design doc, with what it said before
## Score            each score: four criteria pass/fail with evidence; action taken
## Risks and pending  reversibility, impact, open or accepted risks
```

## Cleanup

Include exact cleanup commands in the final reply:

- On a normal checkout: commands to return to the recorded branch and delete the run's branch, and what each would delete.
- In a linked worktree (`git rev-parse --git-dir` differs from `--git-common-dir`): commands to remove the worktree and delete its branch, and what each would delete.

## Writing

Commit messages, the design doc, the MR/PR body, and the final reply are in English unless the engineer asks for another language. Check the design doc, MR/PR body, and final reply against the patterns of `unslop` before finishing.
