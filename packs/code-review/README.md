# Code Review

This checkout contains the unreleased `code-review@0.1.1` candidate. Its six Practices cover the review entry point, backend and UI navigation, task completion boundaries, changed tests, and logging. Findings require reachable scenarios, relevant contracts, and concrete consequences.

## Review entry point

In the `0.1.1` candidate, the installed Catalog points to `lore get code-review.navigation.start-review` whenever the task is to assess existing code changes: a first review, a focused review, or a re-review. Read it before searching for guidance on specific issues. It tells you what evidence to trace, which findings should block, and which follow-up Practice fits the diff. For PR wording alone, use writing guidance; when asked for both, use the review entry for the code assessment.

When delegating, pass the requested review scope and the entry ID or the applicable guidance. The [workflow](resource:references/review-workflow.md) covers scope, repository evidence, and reviewer dispatch.

For an explicit request to consult domain guidance, the [delivery helper](resource:scripts/guidance.py) presents concise candidates and returns only the full Markdown body selected by the reviewer. It saves the complete records separately. The host does not invoke it for ordinary or repository-evidence-only review.

## Use

To try the unreleased `0.1.1` candidate from this checkout, run `lore pack install --path ./packs/code-review --store-root <isolated-store>`. The entry and its five follow-up Practices work with `code-review` alone.

For the published `0.1.0` release, install from the official Registry. Add either companion to the same Store when its domain is relevant:

```sh
lore pack install code-review@0.1.0
lore pack install backend-engineering@0.1.0
lore pack install frontend-engineering@0.1.0
```

For isolated evaluation, use the same explicit `--store-root` on each command. For React-specific guidance, optionally install `react-web-craft@0.1.1` into that Store.

Use navigation to identify distinct changed behavior paths, then query for the domain decisions that need guidance using the observed mechanism, without a review-stage filter. Check each match against the repository's actual contracts. Adding a domain Practice does not require editing CR navigation.

[Sources](./SOURCES.md) records the references used to write the Practices.
