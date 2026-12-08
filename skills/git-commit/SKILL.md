---
name: git-commit
description: "Commit changes with the user's conventions: staging by explicit path and Conventional Commits messages. Use when asked to commit, or when another skill needs to commit its work."
---

# Git Commit

1. **Stage** each file the change touched by its path (`git add <path>...`). Read `git diff --cached` to confirm the commit holds exactly that change.
2. **Write the message** in Conventional Commits: `type(scope): description`, in the imperative, with `!` after the type or scope for a breaking change. Add a body only to explain why. Write it in English unless the user asked for another language.
3. **Check the message** against the patterns of `unslop`.
4. **Commit**, and reply with the hash and the subject.
