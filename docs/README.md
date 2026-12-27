# Documentation

Installing a package and building a first context is explained at
**[copilot.wickra.org](https://copilot.wickra.org)**. Here is what the core promises, page
by page:

- [`FACTS.md`](FACTS.md) — the six facts: formula, threshold and the sentence each one
  produces
- [`GROUNDING.md`](GROUNDING.md) — why the same feeds always give the same list, and why
  that list is sometimes empty
- [`TOOL_CALLING.md`](TOOL_CALLING.md) — how the words of a question select facts
- [`LLM_ADAPTER.md`](LLM_ADAPTER.md) — providers, API keys and the prompt; only the
  command line tool uses this part
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — the crates, and the commands of a `Copilot`
- [`Cookbook.md`](Cookbook.md) — recipes to copy

## Editing the docs

The sentences in `FACTS.md` are pinned: a changed word changes the contexts in
[`golden/`](../golden), and with them what every binding is tested against. Change text,
code and golden files in one pull request. The website has its own repository,
[wickra-copilot-site](https://github.com/wickra-lib/wickra-copilot-site).
