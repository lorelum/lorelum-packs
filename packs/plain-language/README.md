# Plain Language · 说人话

- When a reader would have to guess how an action produces the outcome they care about, use [Explain Engineering Work with Concrete Actions](practices/delivery/explain-engineering-work-plainly.md).
- When a reader needs to judge what the work so far establishes, bring together the relevant facts using [Summarize Engineering Work for the Reader's Decision](practices/delivery/summarize-for-the-readers-decision.md).

See the [worked examples](references/engineering-communication.md) and the [中文阅读版](i18n/zh-CN/README.md).

Install from the official Registry with `lore pack install plain-language@0.1.0`. List both entries with `lore pack list plain-language`, then read the applicable ID with `lore get <id>`.

When the conclusion and evidence are already there but come after the work log, use `agentic-coding.delivery.lead-with-engineering-conclusion`. Catalog metadata helps the host discover the two Plain Language entries. The host decides whether to retrieve either one.

**Upgrading from Agentic Coding 0.9.0.** Run `lore pack update agentic-coding@0.9.1` and `lore pack install plain-language@0.1.0` to receive the explanation under its new Plain Language ID.
