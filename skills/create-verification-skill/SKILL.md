---
name: create-verification-skill
description: "Generate a project-local skill that proves a repo's flows end-to-end: scripts, mock stubs and a scenario matrix."
disable-model-invocation: true
metadata:
  upstream: "cursor/plugins@7ec19946f5c1 pstack/skills/create-verification-skill"
  changes: "Deterministic flows instead of user journeys: drives entry points (handlers, consumers, jobs) with shell scripts, mock stubs and a scenario matrix in place of the feature map; adds a quirk survey, mock discovery, and a grill of six decisions with the human, who also picks the scope; production changes ship with tests; the proof runs every script and accepts a failure only as a limitation the human confirms; one verify-<app> per app, extended by later runs; harness-neutral skills directory."
---

# Create a deterministic verification skill

Generate `verify-<app>/` in the skills directory the target repo's harness reads (`.claude/skills/` in Claude Code), or extend it when the app already has one: scripts that drive each of the app's **flows** deterministically against mock stubs and prove their observable effects with captured **evidence**. Derive every name, path, stack and convention from the target repo; the examples below illustrate shape only.

**Interview the repo**: answer from the codebase, and bring the human only the [decisions](#decisions), the quirk confirmations, and what the code cannot tell.

## Method

1. **Scope.** Ask the human what to cover: a package, a domain, specific flows, "the new consumers", "the whole service". When they want a proposal, scan the repo and offer the verifiable surface for them to choose from. When the app already has a `verify-<app>`, read its menu first, so the scope builds on the flows it already covers. The surface is every **entry point** the app exposes, discovered from the code: request handlers, message/event consumers, scheduled jobs, webhooks, CLI commands, or whatever else it has. A **flow** is a trigger → processing → observable effect path, through one entry point or a chain of them (an endpoint that produces a message a consumer then processes). Done when the human has chosen the scope and confirmed the flows and entry points in it.

2. **Survey.** For each flow, record trigger → processing → observable effect at every entry point it crosses (DB row, log line, produced message, response, outbound call), plus the **quirks** a grep misses:
   - error mapping (does a downstream 4xx/5xx surface as a single 500 via a catch-all?);
   - feature-flag gating and its default value;
   - strict comparisons that NPE or exclude today (`reference_day < today`, `isAfter(null)`);
   - unreachable failure cases (a schema rejects malformed input upstream; an inner try/catch swallows the error);
   - fixed credentials/requests that defeat per-scenario magic values (an auth endpoint with config credentials);
   - resilience quirks (a circuit breaker/retry that opens on one failure and stays open long enough to make back-to-back failure scenarios flaky: order those scenarios last, or document the limitation).

   Done when every flow has its trigger → processing → effect row and a quirk list (empty is an answer). Quirks stay suspects until step 5.

3. **Mocks.** Scan for where the repo keeps its mocks and their format: Mockoon (`routes`/`responses`/`proxyMode`), Wiremock (`mappings`/`request`/`response`), or another. Ask the human when the code cannot tell. Done when every downstream a flow calls has a known mock tool, location and format.

4. **Skeleton.** Write the [generated skill](#generated-skill), or extend the existing one with new scripts, matrix rows and menu entries, pre-filled with the surveyed facts (inputs, endpoints, DB tables, fixture fields, schemas) and the quirks. Done when every surveyed fact sits in a file and every open [decision](#decisions) is a `TODO` marker.

5. **Grill.** Walk the [decisions](#decisions) one at a time, then the quirk suspects: propose a default from the survey; the human confirms or overrides. Done when every decision and every quirk has the human's answer.

6. **Fill.** Complete the scripts and stubs from the answers: magic values, debug-log messages, the scenario matrix, depth-A assertions. Extend the mocks until every scenario in the matrix is reachable. When a code change alters behavior (a new path, branch or business rule), add a unit/integration test for it: the `verify-*.sh` scripts are evidence, outside coverage. Debug-log-only, rename and config changes ship without a test. Done when `grep -r TODO` over the generated skill and its stubs comes back empty.

7. **Prove.** Run the generated skill end-to-end against the real local environment, outside the generator's sandbox: launch, doctor, run every script once, tear down, and check the evidence survives teardown. Fix what fails; a failure that resists fixing goes to the human, who decides whether it is a **limitation** (marked as such in the scenario matrix). Done when every `FAIL` line in the evidence belongs to a limitation and the evidence outlives teardown; a generated skill that was never executed is a draft, not a deliverable.

## Generated skill

One `verify-<app>` per app, which step 4 writes or extends, and the contract `/maintain-verification-skill` later audits:

- `SKILL.md`, with frontmatter `name: verify-<app>` and a `description` naming the app and when to reach for it, so the harness registers the skill. The body holds **launch** (dependencies, mocks, app, and the launch model: one long-lived instance driven serially for servers, a fresh session per run for short-lived processes), **doctor** (the health check before every drive), **menu** (each script, what it covers, its invocation), the **evidence** location, and **teardown**.
- `README.md`: the **scenario matrix** per script: scenario, trigger, asserted effect, and the limitation note where the human confirmed one.
- `scripts/verify-<name>.sh`: executable, one per grouping decision, named by the naming decision, shaped by the [script template](references/script-template.md).
- Mock stubs, in the repo's own mock location from step 3.

## Decisions

Ask in this order, each with a default from the survey, or from the existing `verify-<app>` when extending it.

1. **Grouping**: one script per flow (end-to-end across the entry points it chains), per entry point, or per domain; propose the fit from the survey. Further overrides: split by downstream, merge small domains, one script with an internal menu.
2. **Naming**: each script's `<name>`, from the domain/flow names the survey found in the target.
3. **Failure contract**: default by the flow's nature:
   - asynchronous (message/event-driven): skip → debug log + no effect; retry → error log + absent effect, asserted at the first error log (the dead-letter queue stays out of the run);
   - synchronous (request/response): status + log + absent side effect;
   - downstream failure → the status/behavior the surveyed error handler actually produces (often a single 500).
4. **Depth A**: where a flow produces a message, assert the full payload: consume with the registry/schema and check every field the flow derives from the input by value, and generated ones (timestamps, IDs) by format. Confirm which topics are in scope; PII/derived topics may be out.
5. **Debug logs**: give each silent skip/no-effect path a debug log so it becomes assertable (a deliberate code change). Confirm the package/class and the message.
6. **Failure coverage**: exhaustive (every endpoint × status) or representative (one per error decoder/client). Confirm the magic values and their trigger field (body/header/param).
