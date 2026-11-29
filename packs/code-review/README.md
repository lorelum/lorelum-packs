# Code Review

`code-review@0.1.0` is a lightweight Knowledge Pack for reviewing changes in repository context. Its five Practices cover backend and UI navigation, task completion boundaries, changed tests, and logging. Findings require reachable scenarios, relevant contracts, and concrete consequences.

## Review entry point

Resolve the installed Pack with `lore pack list code-review` and give its [workflow](resource:references/review-workflow.md), the user's request, and the authorized review scope to the designated reviewer. Use the host's existing diff and source tools. Installation does not load the workflow or select a model.

For an explicit request to consult domain guidance, the [delivery helper](resource:scripts/guidance.py) presents concise candidates and returns only the full Markdown body selected by the reviewer. It saves the complete records separately. The host does not invoke it for ordinary or repository-evidence-only review.

## Use

Install from the official Registry. Add either companion to the same Store when its domain is relevant:

```sh
lore pack install code-review@0.1.0
lore pack install backend-engineering@0.1.0
lore pack install frontend-engineering@0.1.0
```

For isolated evaluation, use the same explicit `--store-root` on each command. For React-specific guidance, optionally install `react-web-craft@0.1.1` into that Store.

Use navigation to identify distinct changed behavior paths, then query for the domain decisions that need guidance using the observed mechanism, without a review-stage filter. Check each match against the repository's actual contracts. Adding a domain Practice does not require editing CR navigation.

[Sources](./SOURCES.md) records the references used to write the Practices.
