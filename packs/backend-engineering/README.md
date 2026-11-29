# Backend Engineering

`backend-engineering@0.1.0` covers design, implementation, and review decisions. Use the repository's contracts and actual callers to decide which guidance applies.

Install from the official Registry with `lore pack install backend-engineering@0.1.0`. Query using the actual operation, shared resource, guard, and uncertainty, then read an applicable result with `lore get`.

## Practices

| Decision | Practice |
| --- | --- |
| Identify the owner of a task and how it stops, reports errors, and joins | [Own task lifetimes](practices/async/own-task-lifetimes.md) |
| Establish what a lock or gate protects and when it releases | [Justify locks and gates](practices/concurrency/justify-locks-and-gates.md) |
| Keep retries and crashes from losing or repeating required effects | [Align effects and acknowledgements](practices/delivery/align-effects-and-acknowledgements.md) |
| Capture usage and settle each provider attempt without double charging | [Account for each attempt](practices/llm/account-for-each-attempt.md) |
| Keep optional failures and delays from controlling the primary result | [Isolate optional work](practices/side-effects/isolate-optional-work.md) |
| Prevent obsolete results from overwriting current state | [Guard current-generation writes](practices/state/guard-current-generation-writes.md) |

See [Sources and synthesis](references/SOURCES.md) for the applicable versions and limits of product-specific guidance.