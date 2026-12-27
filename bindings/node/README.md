<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Copilot — a local market copilot grounded in real order book, liquidation and funding microstructure" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/ci.svg)](https://github.com/wickra-lib/wickra-copilot/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-copilot)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/npm.svg)](https://www.npmjs.com/package/wickra-copilot)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/license.svg)](https://github.com/wickra-lib/wickra-copilot#license)

# Wickra Copilot — Node.js

---

**A local market copilot: an LLM grounded in real order book, liquidation and funding microstructure — for Node.js. `npm install wickra-copilot` — prebuilt native binary, no system dependencies.**

Put this between your market data and your chat model. It answers *what happened* from the
numbers; the model only has to explain it. Works with any SDK, since what you pass on is
an array of sentences.

## Install

```bash
npm install wickra-copilot     # Node.js 22 or newer; x64 and arm64 on Linux, macOS and Windows
```

### Building from this repository (contributors)

```sh
npm install
npm run build   # napi build --platform --release; regenerates index.js/index.d.ts
npm test
```

## Quick start

```js
const { Copilot } = require("wickra-copilot");

const spec = JSON.stringify({ symbols: ["BTCUSDT"], lookback: 3, facts: ["price_move"] });
const feeds = { BTCUSDT: { symbol: "BTCUSDT", candles: [
  { ts: 1, open: 100, high: 100, low: 100, close: 100, volume: 1 },
  { ts: 2, open: 97, high: 97, low: 97, close: 97, volume: 1 },
  { ts: 3, open: 94, high: 94, low: 94, close: 94, volume: 1 },
] } };

const copilot = new Copilot(spec);
const ctx = JSON.parse(copilot.command(JSON.stringify({ cmd: "build_context", feeds })));
console.log(ctx.facts[0].human); // BTCUSDT dropped -6.00% over the last 3 bars.
```

### Surface

```js
// Only the facts a question is about; the copilot remembers the context it built last
const { tool_calls } = JSON.parse(copilot.command(JSON.stringify({ cmd: "query", question: "why did BTC dump?" })));
// [{ tool: "get_fact", symbol: "BTCUSDT", kind: "price_move" }]
```

`new Copilot` throws on a spec it cannot read, `command` returns
`{ ok: false, error }` instead. `build_context` and the others:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-copilot/blob/main/docs/ARCHITECTURE.md#the-command-protocol).

## Benchmark

About 3.1 µs of native work for one symbol with six facts, so a context per incoming
question costs the event loop nothing worth counting
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-copilot/blob/main/BENCHMARKS.md)).

## Documentation

- **Node.js API page:** <https://copilot.wickra.org/api/node>
- **Example:** [`examples/node/context.js`](https://github.com/wickra-lib/wickra-copilot/blob/main/examples/node/context.js)
- **The six kinds of fact:** [FACTS.md](https://github.com/wickra-lib/wickra-copilot/blob/main/docs/FACTS.md)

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

[napi-rs]: https://napi.rs
