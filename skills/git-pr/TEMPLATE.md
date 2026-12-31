# MR/PR body

Use this structure when the repository has no template of its own. Fill every section from the run's evidence and keep the prose short.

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

## Design

<Link to the design doc in `docs/design-docs/` (when the branch holds it), what was asked for in one or two sentences, and the acceptance criteria this MR/PR covers.>
````
