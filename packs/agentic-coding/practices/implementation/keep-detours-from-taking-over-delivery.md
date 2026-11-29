---
id: agentic-coding.implementation.keep-detours-from-taking-over-delivery
title: Keep Detours from Taking Over Delivery
stage: implementation
severity: warn
tech_stack: [agentic-coding]
applies_when: the requested work is unfinished and a warning, failed check, or earlier workaround is about to become a new prerequisite, or a normal path is blocked by a condition possibly introduced during the task
anti_patterns:
  - id: agentic-coding.implementation.detour-becomes-prerequisite
    name: Turn a side investigation into a delivery prerequisite
    description: The agent hardens or keeps investigating a side path after its result no longer affects the agreed outcome, leaving the requested work unfinished.
    severity: warn
---

## When to apply

The requested work is still unfinished, and a warning, failed check, or earlier workaround is
about to become a prerequisite. Use the same judgment when a normal path is blocked and a change
made during the task may be responsible.

## Guidance

1. **Keep the agreed finish condition.** Identify the next unfinished step in the user's request.
   Before widening the investigation or adding a guard, name the required behavior that would fail,
   the promise that would break, or the acceptance result that would become misleading if you
   proceeded. If the impact is uncertain, check the fact that would change the next action.
   Resume the requested work when the issue has no material effect.
2. **Find the source of the blocker.** If your changes may be involved, compare the affected path
   with its last working state and find why the condition was added. If a diagnostic or precaution
   introduced during the task blocks the path and serves no independent requirement, undo the
   obstructing change and rerun the original path. Keep safeguards that still protect a real boundary.
3. **Finish the original acceptance check.** Once the path works, pursue remaining questions only
   if their answers could change delivery or risk. In the ordinary progress update, name the change
   and its effect, which user action worked on the rerun, and what remains unfinished.

## Anti-pattern

While adding CSV export for existing local snapshots, the agent investigates a preview failure and
adds a cache-readiness check to the shared reader. Export later fails on a clean installation.
The agent treats readiness as a product requirement and changes cache setup. Export runs with a
marker present, so it reports that the startup problem is fixed. Users with a local snapshot and
no preview cache still cannot export.

## Why

Once a precaution is in shared code, its error can look like an existing product constraint.
Tracing the condition to the change that introduced it helps distinguish a temporary workaround
from a real requirement. Rerunning the original acceptance path shows whether the user can finish
the task.

## Exceptions and boundaries

Follow explicit changes to the user's goal or priority. A real dependency can justify interrupting
the affected step. A 503 QPS peak at a soft target of 500 leaves a throughput comparison usable
when the quota is 2,000, no requests were rejected, and raising the target did not change throughput.
If the same peak exceeds the actual quota and drops records, adjust the experimental rate, verify
the new sample, and resume the comparison.

Use `replan-on-material-drift` when new evidence changes the agreed scope or risk. Use
`organize-work-around-the-solution` to choose a complete approach or to clean up an experiment
whose temporary changes are already known.

## Example

In the export task, the agent checks the recent edits and finds that the cache gate came from
the preview investigation. Export needs only a supported local snapshot. The agent removes the
cache gate from the export path, keeps the snapshot-format check, and runs export without the
marker. It opens the generated CSV to verify the requested columns and row order. The progress
update identifies the earlier gate as the cause and says which clean-install behavior was verified.
