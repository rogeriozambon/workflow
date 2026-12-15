# MR/PR body

Use this structure when the repository has no template of its own. Fill every section from the run's evidence, in the project's domain language (`GLOSSARY.md`, when it exists), and keep the prose short.

````markdown
## What changes

<The problem, then the change that solves it, in two or three sentences.>

## How to verify

| Step | Command | Result |
|---|---|---|
| <step> | `<exact command>` | <real output, trimmed> |

## Risk

- **Reversible:** <yes or no, and how to revert>
- **Impact:** <who and what the change reaches>
- **Safe because:** <the one fact the change is safe because of, and how far its proof got: ran, pointed, or unproven; or "not assessed">
- **Waived findings:** <each one with its justification, or "none">

## Spec

<The spec path and the tickets this MR/PR covers.>
````
