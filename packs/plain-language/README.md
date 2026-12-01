# Plain Language · 说人话

- When a reader would have to guess how an action produces the outcome they care about, use [Explain Engineering Work with Concrete Actions](practices/delivery/explain-engineering-work-plainly.md).
- When a reader needs to judge what the work so far establishes, bring together the relevant facts using [Summarize Engineering Work for the Reader's Decision](practices/delivery/summarize-for-the-readers-decision.md).

See the [worked examples](references/engineering-communication.md) and the [中文阅读版](i18n/zh-CN/README.md).

Install the candidate into an isolated Store with `lore pack install --path ./packs/plain-language --store-root <isolated-store>`. List both entries with `lore pack list plain-language --store-root <isolated-store>`, then read the applicable ID with `lore get <id>` using the same Store.

When the conclusion and evidence are already there but come after the work log, use `agentic-coding.delivery.lead-with-engineering-conclusion`. Catalog metadata helps the host discover the two Plain Language entries. The host decides whether to retrieve either one.

**Paired upgrade at release.** Published `agentic-coding@0.9.0` owns the old explanation ID. Installing Plain Language beside that release leaves both explanation IDs available. To receive the explanation once, upgrade Agentic Coding to the release that removes its copy and install Plain Language. Until the pair ships, use the local sources for the split.
