---
name: workflow
description: Run the full branch → grill → spec → tickets → implement → close workflow in one pass. The argument is the topic to grill, the same input you would give to /grill-with-docs.
argument-hint: "The topic or idea to grill and then implement (same input as /grill-with-docs)."
disable-model-invocation: true
metadata:
  adapted: "cursor/plugins@7ec19946f5c1 pstack/skills/in-your-own-words: the Restate step in Plan; pstack/skills/interrogate: the Break step in Close."
---

# Workflow

The engineer plans and decides; the agent branches, implements, reviews, and reports. Every run takes the same steps, each sized to the work.

Invoking this workflow is the engineer's request for every subagent its steps and skills call for: the one that breaks the spec, implementers, reviewers, Break adversaries, and the evaluator. Start them without asking. A review or Break done by the agent that wrote the code doesn't count as one. When the harness supports one-shot timers cancelled on a subagent's reply, set one (3 to 5 minutes) for each subagent you start; if it fires while the subagent is still stalled with no progress, kill it and start a fresh one.

## Definition of done

A run is complete only when all of these exist:

- [ ] the spec written by `to-spec`
- [ ] the spec read by the subagent that breaks it, with the decision on each situation it found written into the spec
- [ ] the ticket files written by `to-tickets`
- [ ] the run report, `report.md` in the run folder
- [ ] (git only) at least one commit per ticket that changes code
- [ ] the evidence of every ticket that changes code, in the run report: its `code-validate` table and (git only) its `code-review` summary line
- [ ] (git only) the Break review of the whole branch, in the run report
- [ ] the final score by the evaluator, pass or fail, in the run report

The final reply states each item as done or missing. With an item missing, the run is not finished.

## 1. Branch

The run works in the checkout the session started in, on a branch of its own.

First, keep the run's documents out of git: add each missing line of `.artifacts/`, `GLOSSARY.md`, `GLOSSARY-MAP.md`, and `**/docs/adr/` to the file `git rev-parse --git-path info/exclude` prints.

Take the first case that holds:

1. **Resumed run.** The current branch is this run's branch: stay on it, with whatever the run left in the tree.
2. **Named branch.** The engineer names the branch to work on: use it.
3. **Fresh branch.** The current branch is not the default branch and has no commits of its own (`git rev-list --count origin/<default>..HEAD` prints 0), such as the branch a worktree was just created with, and nothing shows that it belongs to other work: its name fits the topic, or is one the harness generated for a new worktree. Adopt it, and take the task name from it.
4. **New run.** Anything else: create `agent/<task>` from the remote's default branch, after `git fetch origin`. The task name is a short kebab-case name for the topic plus a short unique suffix, such as `invoice-export-3f9a1`; it also names the run folder.

In cases 3 and 4 the tree must be clean: when `git status --short` lists changes, stop and report them, because they belong to the engineer. In case 4, record the branch the checkout was on, for the report's Cleanup.

**No git.** When the repository has no `.git`, skip the branch, the commits, the rebase, and the publishing. Plan, implementation, and the run report still happen; where the report asks for a commit, write "no commit: no git".

## 2. Plan

The run's documents live in the **main checkout**, the first entry of `git worktree list` (without git, the current directory), even when the run works in a linked worktree: removing that one would delete them. Never stage them, and give their absolute paths to every skill and subagent that uses them.

- **The run folder**, `.artifacts/<task>/`, for this run only: `spec.md`, `tickets/`, and `report.md`.
- **The glossary and the ADRs**, for every run, where `domain-modeling` puts them. When the repo tracks one, use the copy in the checkout the run works in. When a new ADR replaces an ignored one, move the old one into the run folder: git has no copy of it.

1. When the topic points to external material (an issue, a merge request, a document, a link), read it first with the skill that handles that source.
2. **Restate**, in your own words, the goal, the problem, and what would show the change is done. Work from whatever the run started from: the topic alone, or the material it points to. Name what that input leaves out and the plan needs. The step is done when the engineer confirms the restatement or corrects it.
3. Invoke `grill-with-docs` with the topic and the confirmed restatement.
4. Invoke `to-spec` with the run folder. Its one question, on the shape it picked and the seams under test, goes to the engineer.
5. **Break the spec.** Start one read-only subagent with the paths of the spec, the glossary, and the code, and one question: if someone implements this spec to the letter, in what situation does someone lose money or data, or get stuck with no way out? It traces each rule against what the code already does, with a call at the same moment, a call whose answer was lost just before the rule applies, and a change someone made by hand outside the code, and reports at most five concrete situations: the steps, the spec line or the silence behind them, and who loses what. Bring each one to the engineer with a recommendation, and write the decision into the spec.
6. Invoke `to-tickets` with the spec's path and get the engineer's approval of the breakdown. When the spec marks testing decisions as project-wide and the repo's agent instructions (`AGENTS.md`, `CLAUDE.md`, or whichever it has) lack them, include a ticket that adds them there: the spec stays out of the repo, and later reviews still need them. With no such file, the ticket creates `AGENTS.md`. Name in the breakdown every file the ticket creates.

Once the tickets are approved, carry on to the end without waiting for input.

## 3. Implement

The spec and the ticket files must exist; if they don't, go back to Plan.

Invoke `implement-spec` with the run folder and this rule for the files it commits, which goes into every implementer's brief: never cite the run's documents that stay out of git. From here to the end, take every step without asking. Where the spec leaves a point open, take the most conservative reading and record it under "Agent decisions".

## 4. Close

A **fix round** in Close is the fix, one review of it by separate agents, and the corrections that review calls for. There is one after the Break and one after the first score, in place of the Ticket unit's two; what still needs fixing then is unresolved.

When `implement-spec` reports:

1. **Rebase** onto the remote's default branch with `git-sync`. On a conflict, stop and report.
2. **Break** the whole branch with `code-review`, Break axis only, from the merge base with the default branch, with the spec path. Triage each verified finding by the Criteria section of `implement-spec`. Fix the ones that must be fixed through its Ticket unit, with the finding's repro as the red test, and name in the commit message the ticket whose code the fix changes.
3. **Validate** the whole branch with `code-validate`.
4. **Complete the record.** Write the closing results into the run report, in a command of its own, then read the file back. For the current tip it must hold every ticket's evidence and findings, the Break findings with the evidence of their fixes, the closing `code-validate` table with the safety fact, and whether the change can be reversed. Start the evaluator only then.
5. **Score** with an independent, read-only evaluator subagent. It applies the four criteria in the Criteria section of the `implement-spec` skill's `SKILL.md` (give it the absolute path where the harness installed that skill) to the whole run: it reads the spec, tickets, glossary, ADRs, the run report, the diff, and the commit history, and returns pass or fail per criterion, with evidence. Tell it to judge only by that section, because the rest of the file instructs the implementer. Besides that, give it paths and commits only: anything that explains the run belongs in the run report. It also audits every waiver: a justification that doesn't hold, or that hides a risk, fails the criterion of its finding.
6. **Settle** the evaluator's findings: triage each one like a review finding, whatever the score, and record its disposition. When a criterion failed or a finding must be fixed, fix it through the Ticket unit, repeat steps 3 and 4, and score once more with a new evaluator. The second score is final: what it finds goes into the report without another round. When nothing the evaluator named can be fixed, the first score stands.
7. **Act** on the final score:

   | Score | Action |
   |---|---|
   | spec adherence, objective, or risk fails, on anything a change to this repo could fix | commits only |
   | one of them fails, only on what waits for the engineer's decision | commits + push + draft MR/PR, with `git-pr`, its body opening with each decision to make and who loses what |
   | those three pass, code standards fails | commits + push, with `git-sync` |
   | all four pass | commits + push + draft MR/PR, with `git-pr` |

8. **Report**: add the final score and the action to the run report, then reply with a short summary, the action taken, and the Definition of done checklist.

## Publishing

Reading from the hosting service (merge requests, issues, pipelines) is always allowed. Writing to it happens only through the table in Close. Merging, marking a draft ready, requesting reviewers, force pushes, popping or dropping a stash, deleting the run's branch, and removing the worktree a run works in belong to the engineer. Before a removal the engineer asks for, list what would be lost (uncommitted files, unpushed commits) and wait for confirmation.

## Stops

A spec contradiction reported by `implement-spec` and a rebase conflict in Close stop all work. A blocked ticket stops only itself and the tickets that depend on it. A stopped run still writes its run report, with the reason.

## Run report

`report.md` in the run folder, written only by the orchestrator and updated whenever a ticket changes state. Leave out any section with nothing to say, except Evidence and Findings: they list every ticket that changes code, with `none` when its review found nothing and `not run` for a step that didn't run.

```
# <task> · <action taken>
branch · base → final commit · spec path
Planning documents (spec, tickets, glossary, ADRs) stay out of git on purpose.

## Tickets          status, commit, criteria met, notes (fix-forward, conflicts)
## Evidence         code-validate tables: closing run + per ticket
## Findings         per ticket: code-review summary line; fixed, waived (with justification), unresolved
                    Break: verified findings with repro and fix commit, waived, unresolved,
                    dropped (count and reasons)
                    evaluator: each finding with its disposition
## Agent decisions  open points of the spec and the reading taken; each change to the spec or a ticket
                    after the approval, with what it said before
## Score            each score: four criteria pass/fail with evidence; action taken
## Risks and pending
## Cleanup          commands to return to the recorded branch and delete the run's branch; in a
                    linked worktree (`git rev-parse --git-dir` differs from `--git-common-dir`),
                    to remove the worktree and delete its branch; and what each would delete. Uncommitted
                    edits to a tracked glossary or ADR: the next run stops on them
```

## Writing

Commit messages, the run report, and the final reply are in English unless the engineer asks for another language. Check the run report against the patterns of `unslop` before finishing.
