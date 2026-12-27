<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Copilot — a local market copilot grounded in real order book, liquidation and funding microstructure" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/ci.svg)](https://github.com/wickra-lib/wickra-copilot/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-copilot)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/npm.svg)](https://www.npmjs.com/package/wickra-copilot-wasm)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/license.svg)](https://github.com/wickra-lib/wickra-copilot#license)

# Wickra Copilot — WASM

---

**A local market copilot: an LLM grounded in real order book, liquidation and funding microstructure — for WASM. `npm install wickra-copilot-wasm` — pure WebAssembly, runs anywhere a modern JS engine does.**

A page can explain a price move without a server of its own: the exchange's WebSocket
fills the feeds, this module finds the facts, and the visitor reads them, with or without
a model behind. There is no key in it that a visitor could copy.

The facts come one symbol after another here, because the module is built without rayon.
The order of the list does not depend on that, and neither does a single byte of it.

## Install

```bash
npm install wickra-copilot-wasm     # wasm-pack's bundler build, for Vite or webpack
```

### Building from this repository (contributors)

```bash
wasm-pack build --target web      # into pkg/, for a page that awaits init() itself
```

## Quick start

```js
import { Copilot, version } from "wickra-copilot-wasm";

const spec = JSON.stringify({ symbols: ["BTCUSDT"], lookback: 3, facts: ["price_move"] });
const feeds = { BTCUSDT: { symbol: "BTCUSDT", candles: [
  { ts: 1, open: 100, high: 100, low: 100, close: 100, volume: 1 },
  { ts: 2, open: 97, high: 97, low: 97, close: 97, volume: 1 },
  { ts: 3, open: 94, high: 94, low: 94, close: 94, volume: 1 },
] } };

const copilot = new Copilot(spec);
const ctx = JSON.parse(copilot.command(JSON.stringify({ cmd: "build_context", feeds })));

console.log(ctx.facts[0].human); // BTCUSDT dropped -6.00% over the last 3 bars.
console.log(version());
```

### API

A spec it cannot read makes the constructor throw. A wrong command does not: look for
`ok: false` in the answer. With `{ cmd: "query", question }` the visitor's own words pick
the facts, and `copilot.free()` gives the memory back. All commands:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-copilot/blob/main/docs/ARCHITECTURE.md#the-command-protocol).

## Benchmark

Natively one symbol costs about 3.1 µs. In a browser it has not been measured; the figures
there are for the parallel build, and this one has a single thread
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-copilot/blob/main/BENCHMARKS.md)).

## Documentation

- **WebAssembly API page:** <https://copilot.wickra.org/api/wasm>
- **A page with the facts in a table:** [`examples/wasm/context.html`](https://github.com/wickra-lib/wickra-copilot/blob/main/examples/wasm/context.html)
- **What the core does not do:** [ARCHITECTURE.md](https://github.com/wickra-lib/wickra-copilot/blob/main/docs/ARCHITECTURE.md#the-llm-boundary)

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-copilot/blob/main/SECURITY.md>.

## Disclaimer

Wickra Copilot is analysis software: it builds a deterministic market context and
relays it to a language model of your choosing. It is provided "as is", without
warranty of any kind. LLM output can be wrong and is **not financial advice**; the
copilot only reports facts and places no orders. Trading carries risk of loss;
review the code and use at your own discretion.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-copilot/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-copilot/blob/main/LICENSE-MIT) at your option.
