---
name: workflow
description: Run the full isolate → grill → spec → tickets → implement → close workflow in one pass. The argument is the topic to grill, the same input you would give to /grill-with-docs.
argument-hint: "The topic or idea to grill and then implement (same input as /grill-with-docs)."
disable-model-invocation: true
metadata:
  adapted: "cursor/plugins@7ec19946f5c1 pstack/skills/in-your-own-words: the Restate step in Plan; pstack/skills/interrogate: the Break step in Close."
---

# Workflow

The engineer plans and decides; the agent isolates, implements, reviews, and reports. Every run takes the same steps, each sized to the work.

## Definition of done

A run is complete only when all of these exist:

- [ ] the spec written by `to-spec`
- [ ] the ticket files written by `to-tickets`
- [ ] the run report, `.artifacts/<task>.md`
- [ ] (git only) one commit per ticket that changes code
- [ ] the evidence of every ticket that changes code, in the run report: its `code-validate` table and (git only) its `code-review` summary line
- [ ] (git only) the Break review of the whole branch, in the run report

The final reply states each item as done or missing. With an item missing, the run is not finished.

## 1. Isolate

The worktrees directory is the harness's own, when it has one (`.claude/worktrees/` in Claude Code); otherwise `.worktrees/`. For `.artifacts/` and for the worktrees directory, when `git check-ignore -q <dir>` fails, add the directory to the repo's `.git/info/exclude`: the run report and the worktrees stay out of commits without touching `.gitignore`.

Check `git worktree list` and the current branch. Keep a worktree already dedicated to this task; otherwise create one with `git-worktree` (that worktrees directory, branch prefix `agent/`). Move the session into it with the harness's tool for that, when it has one (`EnterWorktree` with `path` in Claude Code); otherwise run every command from the worktree's path. Stay there for the whole run, planning included. The task name `git-worktree` picks names the worktree, the branch, and the run report.

**No git.** When the repository has no `.git`, or the engineer says to skip isolation, skip the worktree, the commits, the rebase, and the publishing. Plan, implementation, and the run report still happen; where the report asks for a commit, write "no commit: no git".

## 2. Plan

1. When the topic points to external material (an issue, a merge request, a document, a link), read it first with the skill that handles that source.
2. **Restate**, in your own words, the goal, the problem, and what would show the change is done. Work from whatever the run started from: the topic alone, or the material it points to. Name what that input leaves out and the plan needs. The step is done when the engineer confirms the restatement or corrects it.
3. Invoke `grill-with-docs` with the topic and the confirmed restatement.
4. Invoke `to-spec`. Its one question, on the shape it picked and the seams under test, goes to the engineer.
5. Invoke `to-tickets` and get the engineer's approval of the breakdown.

The documents these skills write (spec, tickets, glossary, ADRs) stay uncommitted unless the engineer commits them. Once the tickets are approved, carry on to the end without waiting for input.

## 3. Implement

The spec and the ticket files must exist; if they don't, go back to Plan.

Invoke `implement-spec` with the spec's slug. From here to the end, take every step without asking. Where the spec leaves a point open, take the most conservative reading and record it under "Agent decisions".

## 4. Close

When `implement-spec` reports:

1. **Rebase** onto the remote's default branch with `git-sync`. On a conflict, stop and report.
2. **Break** the whole branch with `code-review`, Break axis only, from the merge base with the default branch, with the spec path. Fix each verified finding through the Ticket unit of `implement-spec`, with the finding's repro as the red test, and name in the commit message the ticket whose code the fix changes. After one fix round, a finding that still reproduces stays unresolved.
3. **Validate** the whole branch with `code-validate`.
4. **Score** with an independent, read-only evaluator subagent. It applies the four criteria in the Criteria section of the `implement-spec` skill's `SKILL.md` (give it the absolute path where the harness installed that skill) to the whole run: it reads the spec, tickets, glossary, ADRs, the run report, the diff, and the commit history, and returns pass or fail per criterion, with evidence. It also audits every waiver: a justification that doesn't hold, or that hides a risk, fails the criterion of its finding.
5. **Act** on the score:

   | Score | Action |
   |---|---|
   | spec adherence, objective, or risk fails | commits only |
   | those three pass, code standards fails | commits + push, with `git-sync` |
   | all four pass | commits + push + draft MR/PR, with `git-pr` |

6. **Report**: complete the run report, then reply with a short summary, the action taken, and the Definition of done checklist.

## Publishing

Reading from the hosting service (merge requests, issues, pipelines) is always allowed. Writing to it happens only through the table in Close. Merging, marking a draft ready, requesting reviewers, force pushes, popping or dropping a stash, and removing the task's worktree or branch belong to the engineer. Before a removal the engineer asks for, list what would be lost (uncommitted files, unpushed commits) and wait for confirmation.

## Stops

A spec contradiction reported by `implement-spec` and a rebase conflict in Close stop all work. A blocked ticket stops only itself and the tickets that depend on it. A stopped run still writes its run report, with the reason.

## Run report

`.artifacts/<task>.md`, written only by the orchestrator and updated whenever a ticket changes state. Leave out any section with nothing to say, except Evidence and Findings: they list every ticket that changes code, with `none` when its review found nothing and `not run` for a step that didn't run.

```
# <task> · <action taken>
branch · worktree · base → final commit · spec path

## Tickets          status, commit, criteria met, notes (fix-forward, conflicts)
## Evidence         code-validate tables: closing run + per ticket
## Findings         per ticket: code-review summary line; fixed, waived (with justification), unresolved
                    Break: verified findings with repro and fix commit, unresolved, dropped count
## Agent decisions  open points of the spec and the reading taken
## Score            four criteria pass/fail with evidence, action taken
## Risks and pending
## Cleanup          commands to remove the worktree and the branch, and what they would delete
```

## Writing

Commit messages, the run report, and the final reply are in English unless the engineer asks for another language. Check the run report against the patterns of `unslop` before finishing.
