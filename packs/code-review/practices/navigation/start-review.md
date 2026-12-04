---
id: code-review.navigation.start-review
title: Start a Pull Request or Diff Review
stage: review
severity: info
tech_stack: [code-review]
applies_when: beginning a review of existing code changes, whether broad, focused, or a re-review
anti_patterns:
  - id: code-review.navigation.block-without-impact
    name: Block on a mechanism without establishing its impact
    description: Request changes because a mechanism can fail in principle without showing how it affects a supported use or violates an agreed contract.
    severity: warn
---

Start with the requested review scope, the result users or callers need, and the current contract. Inspect the diff to identify which behaviors changed and use the routes below to decide what to trace. You do not need a suspected defect to start. On re-review, verify the requested fixes against the current diff and check the paths they affected.

For each new state field, gate, or safeguard that matters to the change, ask what reachable failure it prevents, whether an existing guarantee already covers it, and what it costs on the normal or recovery path. Prefer removing a redundant addition when the simpler path still meets the contract and acceptance criteria. Keep protections that cover a real gap.

Before reporting a finding, identify the trigger, changed code, applicable contract, existing protection, and observable consequence. Classify it by the action the evidence supports.

- **Fix in this PR** if the change breaks an agreed outcome or introduces a material, reachable regression. Silently dropping supported input and reporting success breaks that contract even if the common case works.
- **Non-blocking suggestion** for an improvement within scope with a concrete benefit when the current change still meets its contract.
- **Separate follow-up** for a substantiated independent problem outside this change. Report urgent independent problems separately through the appropriate channel.
- **Do not report** a suspicion without relevant evidence or a preference without a consequence. Being able to hit a capacity limit with deliberately oversized input is insufficient to block unless supported workloads or the documented failure behavior are affected. State material limits on what you could verify separately from findings.

Read only the follow-up guidance that matches the diff. Use `lore get` with the exact ID.

- `code-review.navigation.backend` for changed request handling, persistence, background jobs, messaging, or service calls.
- `code-review.navigation.ui` for changed interaction, interface state, or rendering in web, desktop, or terminal UIs.
- `code-review.async.choose-when-work-finishes` when a change moves work across a completion boundary.
- `code-review.logging.check-log-changes` when logging changes affect diagnosis or behavior.
- `code-review.testing.check-test-changes` when tests, mocks, or assertions change and failures must still be detected.

For a specific engineering question whose Practice is unknown, use `lore query` once you have the relevant evidence. If `agentic-coding` is available, use `lore get agentic-coding.planning.organize-work-around-the-solution` for a deeper design and delivery tradeoff, `lore get agentic-coding.implementation.justify-added-checks` for a disputed safeguard, or `lore get agentic-coding.review.validate-findings-before-action` for a disputed finding. Continue with this Practice and repository evidence if optional guidance is unavailable.

For snapshot-bound evidence, review handoff, or the Pack's optional helper, see the [review workflow](resource:references/review-workflow.md).
