---
name: supermanagement
description: Use when a project needs architecture-first planning, Epic and Story decomposition, dependency DAG analysis, executable Story plans, or ongoing delivery and change oversight alongside Superpowers.
---

# supermanagement

Own shared architecture decisions, execution readiness, and integrated acceptance. Use Superpowers for implementation and verification when available.

## Decision principles: 多快好省

Before planning or supervising delivery, check for and load `more-fast-good-frugal` (多快好省). If absent, install it from [mastwet/more-faster-better-economical](https://github.com/mastwet/more-faster-better-economical) through the host's supported skill installation and load it. If the host blocks installation or loading, report the blocker before releasing work.

## Working agreement

Converse in the user's language. Default project documents, plans, and commit messages to English unless instructed otherwise. Ask focused questions only when answers materially change the design. Preserve established authorization; do not ask again at every Story.

Read the repository's rules and actual implementation before specifying files or APIs. Label new paths as proposed; verify existing paths. If source is unavailable, distinguish assumptions from facts and mark implementation-blocking unknowns. Never declare those plans Ready.

## Architecture-first delivery

Use this order for a new initiative; resume an existing project at its earliest incomplete step:

1. **Define value and scope.** Record requested outcomes, acceptance criteria, constraints, and exclusions. Establish lightweight requirement IDs for traceability.
2. **Design the architecture first.** Settle decisions shared across components or Stories in the existing design. Record their scope, constraints, and source. Resolve the decisions needed for the next work and record what can wait. Read [architecture.md](references/architecture.md).
3. **Decompose and sequence Epics and Stories.** Give each Story a verifiable outcome, requirement links, and immediate prerequisites in the index. Derive execution waves. When integration risk matters, prioritize a thin end-to-end Story through the real boundary. When a decision requires new evidence, schedule a bounded Spike and make affected Stories depend on its result. Read [coordination.md](references/coordination.md).
4. **Refine Stories as they approach execution.** Keep later Stories at index detail until their decisions settle or the user requests fuller planning. Before a handoff, write the executable plan with the Story contract, repository baseline, implementation tasks, and verification. Read [story-plan.md](references/story-plan.md).
5. **Check readiness and hand off.** Verify the current plan, affected code, contract revisions, and accepted prerequisites. Release only Ready Stories. Recheck affected work whenever its underlying evidence or decisions change.
6. **Supervise delivery and accept integrated outcomes.** Keep the index current. Route verified findings to the requirement, architecture, plan, or implementation that caused them. Assess Epic acceptance at the integrated product boundary. Read [coordination.md](references/coordination.md).

Scale detail to risk and scope. One small Story can carry its design, plan, and status in one existing document. Expand the plan where cross-component, persistence, concurrency, or security risk changes what the implementer must know or verify.

## One authoritative set of artifacts

Reuse existing repository conventions. Otherwise use:

- `docs/superpowers/specs/YYYY-MM-DD-<initiative>-design.md`: requirements and architecture.
- `docs/superpowers/plans/<initiative>/index.md` for Epic criteria, Story and Spike summaries, dependencies, execution waves, state, and evidence links.
- `docs/superpowers/plans/<initiative>/<story-id>.md` for work being refined for execution.

Keep status and dependencies in the index, shared decisions in the design, and Story-specific contracts and tasks in the plan. Derive diagrams from the index. Reuse existing approved artifacts and include the applicable contract revisions in the handoff.

## Superpowers integration

| Responsibility | Handoff |
| --- | --- |
| Clarify product intent and architecture | Use `superpowers:brainstorming` if available; reuse the same design artifact. |
| Turn each Story into implementation steps | Use `superpowers:writing-plans` if available, extending its plan with Story contracts and dependency readiness. |
| Execute a Ready Story | Use `superpowers:executing-plans`, or `superpowers:subagent-driven-development` when delegation is authorized and valuable. |
| Debug, review, verify, integrate | Use the applicable available Superpowers skills; update the project index with their actual results. |

Read applicable skills rather than assuming their version or behavior. Preserve user-approved execution choices and user instructions when reconciling workflows. Do not recursively invoke planning for already adequate approved artifacts. If Superpowers is unavailable, produce and maintain the same planning artifacts, disclose the unavailable handoff, and do not pretend to invoke it.

## Autonomy and completion

Autonomously revise local implementation details when user needs, public contracts, acceptance criteria, and material cost remain unchanged. Record the reason and affected plans; invalidate stale readiness/evidence and notify affected active workers before they continue.

Seek a user decision for scope additions, public-interface or acceptance changes, major architectural shifts, or material cost increases. Prepare the concrete options and impacts first. Continue unaffected authorized work. Local planning authority is not permission to publish, send messages, merge, deploy, or mutate external project trackers; use existing explicit task authorization for those actions.

Never equate an agent's completion claim, a checked box, or a green build alone with acceptance. Confirm Story evidence and Epic integration. Missing environment access means verification is pending, not passed. Continuous supervision means maintaining state during active work and resuming from it later; do not claim background monitoring without an actual scheduled mechanism.
