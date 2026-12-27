---
name: to-spec
description: "Turn the current conversation into a spec and save it to the repository: no interview, just synthesis of what you've already discussed."
metadata:
  upstream: "mattpocock/skills@3e16bfae7f88 skills/engineering/to-spec"
  changes: "Saves to a folder the caller names, docs/specs/<slug>/ by default, instead of publishing to an issue tracker; model-invocable so /workflow can call it; uses GLOSSARY.md only if it exists; the shape and seams question is the only question; user stories sized to the change; Testing Decisions lists the agreed seams and marks the project-wide decisions; each test case is checked against the testing rules before saving."
  adapted: "cursor/plugins@7ec19946f5c1 pstack/skills/architect: the shapes step, sketching two and picking one before the seams."
---

This skill takes the current conversation context and codebase understanding and produces a spec. Do NOT interview the user; just synthesize what you already know.

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already. If the project has a `GLOSSARY.md`, use its vocabulary throughout the spec, and respect any ADRs in the area you're touching.

2. When the change crosses a module boundary, sketch two different **shapes** for it: types, signatures, and module boundaries. Pick the one where each piece of state has one owner, each task has one way to do it, and callers need to know least. A change that stays inside one module has one shape already; go to step 3.

3. Sketch out the seams at which you're going to test the feature, on the shape you picked. Existing seams should be preferred to new ones. Use the highest seam possible. If new seams are needed, propose them at the highest point you can. The fewer seams across the codebase, the better - the ideal number is one.

Check with the user, in one question, that the shape and these seams match their expectations. This is the only question you ask; everything else is synthesis.

4. Write the spec using the template below and save it as `spec.md` in the folder the caller names, or in `docs/specs/<slug>/` when none is named, where `<slug>` is the kebab-case name of the feature. Create the directory if needed; if the file already exists, ask before overwriting. Save only; don't publish it anywhere else.

Before saving, hold every case under Testing Decisions against the rules beside it: each case must be provable with only what those rules let a test assert on. Where one isn't, fix the rule or the case.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A numbered list of user stories, one per behaviour the change touches: as many as the change has, never padded. A one-behaviour fix has one or two. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The shape picked in step 2, and why the other shape lost
- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test (only test external behavior, not implementation details)
- The seams under test, as agreed with the user in step 3
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)

Mark as "project-wide" each decision that holds for the whole project, not only for this change.

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>
