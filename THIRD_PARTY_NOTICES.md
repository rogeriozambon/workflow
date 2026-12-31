# Third-party notices

Parts of this repository derive from the MIT-licensed work below, in two ways, both recorded in the `metadata` field of each skill's `SKILL.md`:

- A **fork** copies a whole skill. It records its upstream path and commit under `upstream`, and what changed under `changes`.
- An **adapted passage** rewrites one mechanism of another project's skill inside a skill of this repository. It is recorded under `adapted`, with the commit (or file path) and source.

## mattpocock/skills

Source: https://github.com/mattpocock/skills

Skills derived from it: `grilling`, `implement`, `tdd`, `codebase-design`, `code-review`, `research`, `retro`, `writing-for-agents`.

```
MIT License

Copyright (c) 2026 Matt Pocock

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## cursor/plugins: pstack

Source: https://github.com/cursor/plugins/tree/main/pstack

Skills derived from it: `create-verification-skill` and `maintain-verification-skill`, at commit `7ec19946f5c1`; `correct`, at commit `e5136d82418d`.

Passages adapted from it, at commit `7ec19946f5c1`:

- `workflow`: the Restate step in Plan (from `in-your-own-words`); the Break step in Close (from `interrogate`)
- `design-doc`: the shapes step (from `architect`)
- `tdd`: keeping the red run as evidence (from `tdd`)
- `code-validate`: the red check (from `tdd`); the live check (from `create-verification-skill`); the safety fact (from `blast-radius`)
- `code-review`: the Break axis (from `interrogate`)
- `implement`: the safety fact in the Risk criterion (from `blast-radius`); the rule on reproduced failures (from `interrogate`), changed to judge them by consequence
- `git-pr`: the "Safe because" line in `TEMPLATE.md` (from `blast-radius`)

```
MIT License

Copyright (c) 2026 Lauren Tan

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Sukitly/agentic-docs-templates

Source: https://github.com/Sukitly/agentic-docs-templates

Passages adapted from it:

- `design-doc`: Behavioral Contract, Edge Cases & Error Handling, Alternatives Considered, Decisions Made Without Asking, and the anti-quota rule (from `docs/templates/design-doc.md` and `AGENTS.md`)
- `workflow`: the anti-quota rule in Break the design and banning doc-anchor comments in code (from `AGENTS.md`)

```
MIT License

Copyright (c) 2026 Shuqian

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
