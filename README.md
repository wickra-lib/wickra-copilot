<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Copilot — a local market copilot grounded in real order book, liquidation and funding microstructure" width="100%"></a>
</p>

[![Built on Wickra](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/built-on.svg)](https://github.com/wickra-lib/wickra)
[![Status](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/status.svg)](https://github.com/wickra-lib/wickra-copilot)
[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/ci.svg)](https://github.com/wickra-lib/wickra-copilot/actions/workflows/ci.yml)
[![CodeQL](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/codeql.svg)](https://github.com/wickra-lib/wickra-copilot/actions/workflows/codeql.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-copilot)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/release.svg)](https://github.com/wickra-lib/wickra-copilot/releases/latest)
[![crates.io](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/crates.svg)](https://crates.io/crates/wickra-copilot)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/pypi.svg)](https://pypi.org/project/wickra-copilot/)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/npm.svg)](https://www.npmjs.com/package/wickra-copilot)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/nuget.svg)](https://www.nuget.org/packages/Wickra.Copilot)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-copilot)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-copilot-go)
[![R-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/license.svg)](#license)
[![OpenSSF Scorecard](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/scorecard.svg)](https://scorecard.dev/viewer/?uri=github.com/wickra-lib/wickra-copilot)
[![OpenSSF Best Practices](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/best-practices.svg)](https://www.bestpractices.dev/projects/18850)
[![Build provenance](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/provenance.svg)](https://github.com/wickra-lib/wickra-copilot/attestations)
[![Docs](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/docs.svg)](https://copilot.wickra.org)
[![Verified across 10 languages](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/verified.svg)](golden/)
[![Live demo](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/live-demo.svg)](https://live.wickra.org)

---

**A local market copilot: an LLM grounded in real order book, liquidation and funding microstructure — the trading assistant that cannot hallucinate the facts.**

How a context is built in your language is on **[copilot.wickra.org](https://copilot.wickra.org)**, what each fact measures in [`docs/FACTS.md`](docs/FACTS.md). For indicators beyond the six facts see [docs.wickra.org](https://docs.wickra.org/Indicators-Overview).

Wickra Copilot is one data-driven core, [`wickra-copilot-core`](crates/copilot-core): a
serde `ContextSpec` is folded over real microstructure feeds ([`wickra-core`](https://github.com/wickra-lib/wickra)
+ [`wickra-exchange`](https://github.com/wickra-lib/wickra-exchange)) into a
`MarketContext` — a list of hard, numeric **facts**: price moves, order-book
imbalance, liquidation clusters, funding flips, open-interest changes and
volatility spikes. Each fact carries its own one-line human sentence. That
context is the grounding you hand to an LLM: ask *"Why did BTC just dump?"* and
the answer is anchored to the **real order book, liquidations and funding — not
vibes.**

Because the context is **data, not code**, the exact same `MarketContext` crosses
the C ABI and WASM unchanged — and stays byte-for-byte identical between the
parallel (rayon) and sequential (the WASM fallback) builds. The core is exposed
as a **JSON-over-C-ABI data API** (`Copilot::command`) in **Rust, Python,
Node.js, WASM, C, C++, C#, Go, Java and R**, with a reference CLI.

- **Deterministic core** — the `MarketContext` fact list is the only golden-tested
  surface; it is identical across all ten languages and both build profiles.
- **Separate LLM adapter** — the network call lives in a distinct crate
  ([`wickra-copilot-llm`](crates/copilot-llm)); it never crosses the C ABI. The
  deterministic core has no network, no key, no I/O.
- **Local tool, your own key** — not a hosted service and not a SaaS. It runs
  locally and calls an LLM endpoint with **your** API key, read from the
  environment. Ollama runs fully offline; OpenAI / Claude / Gemini use your own
  key over their endpoints. No vendor lock-in.
- **Read-only** — it reads market data and asks questions; it never places orders.

```text
kind                symbol          value  human
LiquidationCluster  BTCUSDT  3968000.0000  BTCUSDT saw 3968000.00 notional liquidated (long-dominated).
PriceMove           BTCUSDT       -6.4374  BTCUSDT dropped -6.44% over the last 20 bars.
OiChange            BTCUSDT       -4.0000  BTCUSDT open interest fell -4.00% over the window.
OrderbookImbalance  BTCUSDT       -0.4444  BTCUSDT order book is ask-heavy (imbalance -0.44).
FundingFlip         BTCUSDT       -0.0002  BTCUSDT funding flipped to negative (-0.0002).
5 fact(s), 1 symbol(s) scanned
```

That is the whole context for the crash in [`golden/feeds`](golden/feeds), as the
[quickstart](#quickstart) prints it.

## Status

**0.2.4 — the current release.** The deterministic core, the separate LLM
adapter, the CLI, all ten language bindings, the byte-exact golden corpus,
property + fuzz tests, benchmarks and one runnable example per language are in
place. The command line tool alone comes with `cargo install wickra-copilot`. What
comes next is in [ROADMAP.md](ROADMAP.md).

## Documentation

- [Architecture](ARCHITECTURE.md) — the deterministic core, the fact boundary, the LLM adapter, the binding surface.
- [Facts](docs/FACTS.md) — the six kinds, their formulas and from which value on each is reported.
- [Grounding](docs/GROUNDING.md) and [tool calling](docs/TOOL_CALLING.md) — how a question is matched with facts before a model sees either.
- [Cookbook](docs/Cookbook.md) — recipes for the command line and for a binding.

## Quickstart

```bash
# The command line tool wants the spec under the key "spec":
echo "{\"spec\":$(cat golden/specs/dump.json)}" > dump.json

# The facts as a table; with --format json the same bytes every binding returns:
cargo run -p wickra-copilot -- context --spec dump.json --feeds golden/feeds

# Build the context and ask a local LLM to explain it (Ollama, no API key):
cargo run -p wickra-copilot -- ask --spec dump.json --feeds golden/feeds \
  --question "Why did BTC just dump?" --provider ollama
```

`--spec` is a file `{"spec": <ContextSpec>}`, JSON or TOML; feeds are read either from `--feeds <dir>` (one
`<SYMBOL>.json` `FeedSnapshot` per symbol) or as one JSON object from `--stdin`.
The `context` subcommand is fully deterministic and offline; `ask` adds the LLM
adapter on top.

## ContextSpec / facts

A spec is a JSON (or TOML) document: the `symbols` to inspect, a `lookback`
window in bars, an optional `timeframe`, and the `facts` to derive. The builder
walks each symbol's feed, derives the requested facts, rounds every magnitude to
`1e-8`, and returns them sorted by magnitude (descending), then kind, symbol and
timestamp (ascending) — a total order, so the output is stable everywhere.

```json
{
  "symbols": ["BTCUSDT"],
  "lookback": 20,
  "timeframe": "1m",
  "facts": ["price_move", "orderbook_imbalance", "liquidation_cluster", "funding_flip", "oi_change", "volatility_spike"]
}
```

- **Fact kinds**: `price_move`, `orderbook_imbalance`, `liquidation_cluster`, `funding_flip`, `oi_change`, `volatility_spike`.
- **Fact** — `Fact { kind, symbol, value, magnitude, ts, human }`; `value` is
  signed, `magnitude` is its ranking key, and `human` is a ready-made sentence
  (e.g. `"BTCUSDT dropped -6.44% over the last 20 bars."`). The context is
  `MarketContext { facts, symbols, lookback }`, so it explains itself before any
  LLM sees it.

## Grounding, and why it is deterministic

The `MarketContext` is computed, not generated: it is a pure function of the
spec and the feeds. `command` drives a `Copilot` handle — `set_spec`,
`build_context`, `query`, `reset`, `version` — and `build_context` goes through
one shared code path whether facts are derived in parallel (rayon) or
sequentially. Facts sort by a total order (`f64::total_cmp` on magnitude, never a
partial float compare), so the JSON is **byte-identical** across all ten
languages and both build profiles. The LLM can be wrong about *interpretation*,
but it can never invent the numbers — they are pinned by the golden corpus.

## LLM adapter — choose your provider, keep your key

The network call is a separate, swappable crate, [`wickra-copilot-llm`](crates/copilot-llm),
consumed by the CLI's `ask` subcommand. It ships four provider presets plus a
`custom` one:

- **Ollama** (default) — fully local, no API key.
- **OpenAI**, **Claude**, **Gemini** — your own key, read from the environment
  (`WICKRA_COPILOT_API_KEY`, with `WICKRA_COPILOT_BASE_URL` / `_MODEL` overrides).

The adapter is read-only and never crosses the C ABI: language bindings surface
only the deterministic core. There is no SaaS, no telemetry, and your key stays
on your machine. See [docs/LLM_ADAPTER.md](docs/LLM_ADAPTER.md).

## Use in any language

What the command line tool prints with `--format json`, a binding returns as a string. In
Python the three bars of a fall become one sentence:

```python
import json
from wickra_copilot import Copilot

spec = json.dumps({"symbols": ["BTCUSDT"], "lookback": 3, "facts": ["price_move"]})
feeds = {"BTCUSDT": {"symbol": "BTCUSDT", "candles": [
    {"ts": 1, "open": 100, "high": 100, "low": 100, "close": 100, "volume": 1},
    {"ts": 2, "open": 97,  "high": 97,  "low": 97,  "close": 97,  "volume": 1},
    {"ts": 3, "open": 94,  "high": 94,  "low": 94,  "close": 94,  "volume": 1}]}}

copilot = Copilot(spec)
context = json.loads(copilot.command(json.dumps({"cmd": "build_context", "feeds": feeds})))
# context is a JSON MarketContext: {"facts":[{"kind":"price_move","symbol":"BTCUSDT",...}],...}
```

Install lines and a first program for your language: [Python](bindings/python/README.md),
[Node.js](bindings/node/README.md), [WebAssembly](bindings/wasm/README.md),
[C and C++](bindings/c/README.md), [C#](bindings/csharp/README.md),
[Go](bindings/go/README.md), [Java](bindings/java/README.md), [R](bindings/r/README.md); in
Rust it is `cargo add wickra-copilot-core`. The `ask` part, with its key and its network,
exists in Rust alone, as the command line tool and the crate `wickra-copilot-llm`.

## Project layout

```
crates/copilot-core    the deterministic core (ContextSpec, facts, MarketContext, command_json)
crates/copilot-llm     the separate LLM adapter (providers, prompt) — never crosses the C ABI
crates/copilot-cli     the CLI (bin: wickra-copilot; context + ask subcommands)
crates/copilot-bench   criterion benchmarks
bindings/{python,node,wasm,c,go,csharp,java,r}   the ten-language surface
golden/                a deterministic feed universe, specs, and byte-exact expected contexts
fuzz/                  cargo-fuzz targets (spec_parse, feed_parse, build_context, query)
examples/              one runnable "build a context" example per language, plus examples/ask (LLM demo)
```

## Building everything from source

```bash
cargo build --workspace
cargo test  --workspace --all-features
cargo test  --workspace --no-default-features   # sequential build path
cargo clippy --workspace --all-targets --all-features -- -D warnings
```

C, C++, C#, Go, Java and R need `cargo build -p wickra-copilot-c --release` before their
own build; the commands are in each binding's README.

## Testing

Run the suites with the commands in
[Building everything from source](#building-everything-from-source).

- **`wickra-copilot-core`** — unit tests per fact derivation, the context
  fold, the parallel-versus-sequential parity, property tests over the feed
  universe and the command envelope, and the operating-mode check (`facts` is
  an alias of `build_context`; `query` answers the same against a stored and
  an inline context). The golden fixtures in `golden/` are the anchor: the
  same `(spec, feeds)` pair must build the same context bytes here as in every
  binding.
- **`wickra-copilot-llm`** — offline only: the rendered prompt bytes and the
  API-key redaction. The model's answer is never part of any test.
- **Every binding** builds the five contexts of [`golden/`](golden) to the byte and
  answers a `query` alike from a stored and from an inline context: Python with
  pytest (and a plain runner on 3.9), Node with `node --test`, WASM through
  the nodejs build, C and C++ through `ctest`, C# with `dotnet test`, Go with
  `go test`, Java with JUnit, and R with the shipped `tests/smoke.R` plus the
  repository's `run_tests.R`.
- **Examples** — CI runs them and looks for their version and their fact, but parses
  the web page without opening it. `examples/ask` is only compiled there, since it
  talks to a model.
- **Fuzz** — `fuzz/` holds libFuzzer targets over spec parsing, feed parsing,
  the command envelope and the query; CI runs each for a short smoke.

## Requirements

- To build everything: **Rust 1.87**, or 1.88 with the Node.js binding.
- Per binding: Python 3.9, Node.js 22, Go 1.23, Java 22, R 4.1 or .NET 8, or later;
  for the C and C++ examples a C11 / C++17 compiler with CMake 3.15.
- For `ask`, a provider that answers: a local Ollama server, or an API key for
  OpenAI / Claude / Gemini.

## Benchmarks

All six facts for one symbol take about 3.1 µs, for a thousand symbols about 2.5 ms. What
`ask` costs beyond that is the model's own time. How it was measured:
[BENCHMARKS.md](BENCHMARKS.md).

## Ecosystem

The feeds are plain JSON, so any recorder can fill them. The shape follows
[**wickra-exchange**](https://github.com/wickra-lib/wickra-exchange), which reads trades,
order books, funding, open interest and liquidations from ten exchanges. The volatility
fact takes its standard deviation from the registry of
[**wickra-backtest**](https://github.com/wickra-lib/wickra-backtest).

Two neighbours look at the same data without a language model:

- [**wickra-radar**](https://github.com/wickra-lib/wickra-radar) — raises an alert when a
  funding rate flips or open interest jumps, instead of waiting for your question.
- [**wickra-xray**](https://github.com/wickra-lib/wickra-xray) — shows footprint, book and
  liquidations as pictures.

The other projects are listed at [github.com/wickra-lib](https://github.com/wickra-lib).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
Commits are signed and in English; open a PR against `main`.

## Security

See [SECURITY.md](SECURITY.md) and [THREAT_MODEL.md](THREAT_MODEL.md). Report
vulnerabilities privately — never in a public issue.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or
  <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option. Use it, fork it, modify it, redistribute it — commercially or
not — file issues, send pull requests; all welcome.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.

## Disclaimer

Wickra Copilot is analysis software: it builds a deterministic market context and
relays it to a language model of your choosing. It is provided "as is", without
warranty of any kind. LLM output can be wrong and is **not financial advice**; the
copilot only reports facts and places no orders. Trading carries risk of loss;
review the code and use at your own discretion.

---

<p align="center">
  <a href="https://github.com/wickra-lib/wickra-copilot">
    <img alt="GitHub stars" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/stars.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-copilot/network/members">
    <img alt="GitHub forks" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/forks.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-copilot/issues">
    <img alt="GitHub issues" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/issues.svg">
  </a>
</p>

<p align="center">
  Built on <a href="https://github.com/wickra-lib/wickra">Wickra</a>. If it saved you time, the cheapest way to say thanks is to ⭐ the repo.
</p>

<p align="center">
  <img alt="wickra-copilot star history" width="640"
       src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/star-history.svg">
</p>
