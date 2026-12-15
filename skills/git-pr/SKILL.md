---
name: git-pr
description: "Open a merge request (GitLab) or pull request (GitHub) as a draft and write its body, or read an MR/PR's comments, diff, and pipeline. Use when asked to open, describe, or check an MR/PR, or when another skill needs one opened."
metadata:
  adapted: "cursor/plugins@7ec19946f5c1 pstack/skills/blast-radius: the Safe because line in TEMPLATE.md."
---

# Git PR

## Host

Read the host from `git remote get-url origin`:

- a host name containing `gitlab`: GitLab, with `glab`;
- a host name containing `github`: GitHub, with `gh`;
- any other host: run `glab repo view`, then `gh repo view`; the one that prints the project names the host.

When the CLI is missing or not signed in, stop before opening and say which one is needed. The branch can still be pushed with `git-sync`.

## Open a draft

Open only when the user or the calling skill asks. Push the branch first with `git-sync`.

1. **Title**: the change in one line, shaped like a Conventional Commits subject.
2. **Body**: the repo's own template when it has one (GitLab: `.gitlab/merge_request_templates/`, `Default.md` first; GitHub: `.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE/`, or the same name under `docs/` or the root). Otherwise, [TEMPLATE.md](TEMPLATE.md). Fill it with real evidence, with no placeholder left. Write it to a temporary file outside the repo.
3. **Create** it as a draft against the default branch:
   - GitLab: `glab mr create --draft --title "<title>" --description "$(cat <body-file>)" --source-branch <branch> --target-branch <default> --yes`
   - GitHub: `gh pr create --draft --title "<title>" --body-file <body-file> --base <default> --head <branch>`

   Flags vary across CLI versions. When one is rejected, read the command's `--help` and adapt.
4. Reply with the MR/PR link.

## Read

Always allowed: the MR/PR, its comments, its diff, and its pipeline or checks. GitLab: `glab mr view <id> --comments`, `glab mr diff <id>`, `glab ci status`. GitHub: `gh pr view <id> --comments`, `gh pr diff <id>`, `gh pr checks <id>`.

## Left to the user

Merging, approving, marking the draft ready, requesting reviewers, closing, commenting, and labelling happen only when the user asks.
