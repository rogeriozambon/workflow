---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
metadata:
  upstream: "mattpocock/skills@3e16bfae7f88 skills/productivity/grilling"
  changes: "Keeps the earlier one-question-at-a-time interview (upstream asks questions in rounds); folds in conversational domain-sharpening habits (precise terms, concrete edge-case scenarios, code and design-doc cross-checks) without creating glossary or ADR files."
---

Interview me relentlessly about every aspect of this until we reach a shared understanding. Walk down each branch of the decision tree, resolving dependencies between decisions one-by-one. For each question, provide your recommended answer.

Ask the questions one at a time, waiting for feedback on each question before continuing. Asking multiple questions at once is bewildering.

If a *fact* can be found by exploring the environment (filesystem, tools, etc.), look it up rather than asking me. The *decisions*, though, are mine — put each one to me and wait for my answer.

During the interview:

- **Sharpen fuzzy language.** When I use vague or overloaded terms, propose a precise canonical term and confirm it.
- **Probe with concrete scenarios.** Stress-test boundaries and edge cases with concrete examples rather than settling for abstract agreement.
- **Cross-check against the repo.** Verify what I state against the existing code and relevant design docs under `docs/design-docs/`. Surface any contradiction immediately.

ATTENTION: DO NOT take any action regarding this until I confirm we have reached a shared understanding.
