# Executable Story Plan

Use the current Superpowers writing-plans format when available. Add the following information without duplicating shared architecture documents. Default to a capable implementer with no conversation history and limited architectural judgment.

## Header

- Story ID, parent Epic, linked requirement IDs, and one observable outcome.
- Authoritative design path and revision; baseline code revision.
- Index link for current status and immediate predecessors.
- Goal, architecture summary, technology context, and relevant global constraints.
- In scope, out of scope, and actions requiring escalation.

## Story contract

Record the agreed behavior and scope, criteria with observable outcomes, and required inputs and outputs. Name the exact predecessor outputs and link the applicable shared contract revisions. Include relevant signatures, errors, ownership and lifecycle rules only where the implementer needs them. Changes to agreed behavior or acceptance follow the authorization and change rules before implementation proceeds.

## Implementation tasks

For each independently reviewable task:

- List exact files to create, modify, remove, and verify. Name existing symbols; label proposed paths.
- Explain the intended change and exact behavior. Include key pseudocode or implementation snippets wherever prose would leave a design choice unresolved.
- Provide ordered checkbox steps. Fold incidental setup and documentation into the task that needs them.
- Specify meaningful tests/checks, commands, relevant fixtures/environment, and expected results. Test observable behavior and integration risks; do not create tests merely to mirror implementation.
- Identify likely failure cases and their expected handling rather than saying “handle errors.”
- Specify evidence returned to the supervisor and any rollback needs.

Do not require a full implementation dump just to inflate plan detail. Ordinary mechanics can remain concise; contract decisions and tricky algorithms must be explicit. Do not invent files, test runners, credentials, or passing output.

## Acceptance and handoff

Map acceptance criteria to evidence. Give the execution agent the Plan, relevant design/contracts, predecessor evidence, permitted files, constraints, and stop conditions. Require it to report deviations and unresolved blockers.

Resolve implementation-blocking placeholders before handoff. If blocked, record the missing fact, how to obtain it, and the affected work in the index. A material unknown can become a Spike with a question, timebox, method, decision criteria and evidence to return. Accept a Spike once its result, limitations, and effect on waiting Stories are recorded in the governing design or decision. An inconclusive Spike leaves any dependent decision open.

Keep implementation tasks and the evidence record apart from the Story contract in the same plan. Capture consequential deviations, checks run and their results, and links to relevant revisions. Keep current state in the index. At handoff, verify contract consistency, qualifying predecessor evidence, runnable verification, and file ownership. Recheck affected plans after material upstream changes.
