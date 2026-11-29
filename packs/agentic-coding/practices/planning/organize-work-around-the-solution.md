---
anti_patterns:
  - description: The agent restates the goal, arranges process, or restricts supported behavior without choosing and advancing an approach that actually accomplishes the task.
    id: agentic-coding.planning.process-instead-of-solution
    name: Process instead of a working solution
    severity: warn
applies_when: the requested outcome is clear, but a proposed shortcut, prerequisite, abstraction, adjacent cleanup, internal metric, or process could compromise delivery; also when a diagnostic edit changes normal behavior or delegation substitutes fixed decisions for a working solution
id: agentic-coding.planning.organize-work-around-the-solution
severity: warn
stage: planning
tech_stack:
  - agentic-coding
title: Organize Work Around a Working Solution
---

## When to apply

Use this when you know what the user needs but still have to decide how to make it work, where to
solve a difficulty, or what to do after seeing a result. A risk list, a process, or a convenient
partial result must not replace that decision. The same applies to analysis and delegated work, not
just coding.

## Guidance

1. **Choose by what the user can actually do.** Follow the relevant use path: can the user start with
   their existing data and configuration, get the expected result, and keep or recover their work
   after a failure? Consider upgrade or exit when the change affects it. Do not make users do work
   the system can do for them, hide failure to save a step, or bypass authorization or safeguards
   against irreversible loss. If missing information does not affect correctness, proceed without
   it. If it affects one step, continue any independent work that remains authorized.
2. **Start from the most direct complete implementation.** Reuse existing capabilities and conventions.
   Keep the owner of each rule clear. Before adding a layer, persistent state, another execution path,
   or a dependency, name the current requirement the direct approach misses, the boundary it cannot
   protect, or the concrete burden the addition removes and for whom. Weigh that against what people
   will have to maintain, verify, and operate. A green test suite or a familiar pattern is not a reason
   to add complexity. A smaller diff is not a reason to leave a required responsibility undone.
3. **Protect the actual gap.** If an existing guarantee covers this operation's object, timing, and
   scope, reuse it. Otherwise, fill the gap at the boundary that owns the guarantee. A reachable
   failure with serious consequences can justify protection before any incident. A merely imaginable
   failure does not justify a gate. Isolate affected items when the rest can continue safely; keep
   the existing recovery path when it can expose the failure and let the user proceed.
4. **Change neighboring code only when it affects this delivery.** Trace callers and contracts if
   the change can alter existing behavior. Keep what callers still rely on, and remove obsolete
   code only after any required behavior has a new home. Refactor alongside the change when it
   removes duplication or a concrete regression or maintenance cost introduced by this work.
   Leave unrelated code alone. Raise serious independent findings separately.
5. **Check for both excess and omissions before handoff.** What would break, or who would pay more,
   if an addition were removed? If there is no concrete loss, remove it. Does a shortcut still deliver
   the agreed result, or does it transfer work or risk to users or maintainers? Restore anything
   needed to deliver the result. Use the facts already available; where uncertainty could change
   the choice, verify the behavior that distinguishes the options.

Take the next step once the relevant facts settle the choice. Make a small, exact edit directly;
answer an analysis request with the decision. Do not add a report, approval, or test merely to show
that you followed this Practice.

When delegating, pass along the agreed constraints and acceptance criteria. Leave open design
choices to the recipient when those choices are within their responsibility.

When a diagnostic experiment requires an edit that deliberately changes normal behavior, treat that
edit as part of the experiment. Capture the diagnostic result, undo the temporary edit and its
temporary state, then run the normal path again. Leave the experiment in place only if the user asks
to keep it or the current task still depends on it. Report what you induced and whether the normal
path was restored. An independently required check stays in place.

## Anti-pattern

A gateway must estimate tokens per minute (TPM) for ordinary request content. The agent adopts a
text-type allowlist because it makes the estimator easy to explain and test. Normal thinking and
tool-call content falls outside the list and contributes nothing. The agent documents the filter,
adds passing tests for the listed types, and reports a completed estimator without resolving the
undercounting that defeats its purpose.

## Why

Knowing the goal is not the same as having a way to achieve it. Work can look orderly and carefully
protected while leaving the decisive problem untouched. A useful approach solves that problem
without removing the behavior the user needed.

## Exceptions and boundaries

Make an exact approved edit without extra planning or asking for approval again. When the way
forward is genuinely unknown, explore the facts that can change the choice, rather than trying to
collect everything. Required safeguards remain requirements; this rule does not let you bypass them.

`ground-user-goal` identifies the needed result. This Practice helps choose and advance a way to
deliver it. Use `choose-smallest-sufficient-design` for a detailed comparison of viable designs,
`justify-added-checks` for the need and cost of a specific proposed safeguard, and
`run-subtractive-review-before-commit` when reviewing a complete diff for unnecessary additions.

## Example

A gateway's TPM estimate must cover ordinary request content, including thinking text and tool-call
arguments, while excluding known file payloads. The accepted method is a byte-based estimate, not an
exact tokenizer. A proposed allowlist counts only familiar text blocks, so a normal request with
tool-call arguments is underestimated even though the filter's tests pass.

The agent rejects that filter as insufficient. It applies the agreed estimate to the remaining
request content after excluding the identified file payloads, rather than treating unfamiliar
content types as empty. Within the task's verification scope, it checks that normal thinking and
tool-call content contributes to the estimate and that the known file payload exclusion still holds.
Existing request validation, authorization, and resource limits remain intact. The agent reports
what the estimate covers and its approximation limits; it does not claim exact token counts or
disable supported request content to make the implementation pass.

A report export can read the existing data without an optional category, so missing category
does not block the export. If the same export can also run as a scheduled job that bypasses
the interactive route, the route's authorization no longer covers every caller. Keep the
category optional and enforce access where both paths read the report.
