---
name: git-sync
description: "Bring a branch up to date and send it to the remote: fetch, pull, rebase onto the default branch, stash, and push. Use when asked to update, rebase, pull, or push a branch, or when another skill needs one of these."
---

# Git Sync

The default branch is the one `git symbolic-ref --short refs/remotes/origin/HEAD` names, without the `origin/` prefix. When that ref is missing, run `git remote set-head origin --auto` first.

## Update

`git fetch origin`, then `git rebase --autostash origin/<default>`. To follow the branch's own upstream instead, `git pull --rebase --autostash`.

On a conflict, stop and leave the tree as it is. Report the conflicting files and the autostash entry (`git stash list`): the stash belongs to the user.

## Stash

You may create a stash (`git stash push -m "<why>"`). Popping or dropping a stash belongs to the user.

## Push

Push only when the user or the calling skill asks: `git push -u origin <branch>`. A force push, in any form, `--force-with-lease` included, belongs to the user.
