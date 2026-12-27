<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Copilot — a local market copilot grounded in real order book, liquidation and funding microstructure" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/ci.svg)](https://github.com/wickra-lib/wickra-copilot/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-copilot)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/license.svg)](https://github.com/wickra-lib/wickra-copilot#license)

# Wickra Copilot — R

---

**A local market copilot: an LLM grounded in real order book, liquidation and funding microstructure — for R. `install.packages("wickracopilot", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

A daily market note in R Markdown writes itself up to the comment: this package supplies
the statements about price, book, liquidations and funding as text, computed and not
generated.

## Install

```r
install.packages("wickracopilot", repos = "https://wickra-lib.r-universe.dev")
```

### Requirements

R 4.1 or later and a C compiler, on Windows Rtools. The core of the same version is
downloaded during the installation.

### Building from this repository (contributors)

In `bindings/r`. `WKCOPILOT_INC` and `WKCOPILOT_LIB` name the folders of the header and of
the core you built; with them nothing is downloaded:

```sh
cargo build -p wickra-copilot-c --release
WKCOPILOT_INC=../c/include WKCOPILOT_LIB=../../target/release R CMD INSTALL .
Rscript tests/run_tests.R     # target/release on LD_LIBRARY_PATH, DYLD_LIBRARY_PATH or PATH
```

## Quick start

```r
library(wickracopilot)

spec <- '{"symbols":["BTCUSDT"],"lookback":3,"facts":["price_move"]}'
copilot <- wkcopilot_new(spec)

feeds <- paste0(
  '{"cmd":"build_context","feeds":{"BTCUSDT":{"symbol":"BTCUSDT","candles":[',
  '{"ts":1,"open":100,"high":100,"low":100,"close":100,"volume":1},',
  '{"ts":2,"open":97,"high":97,"low":97,"close":97,"volume":1},',
  '{"ts":3,"open":94,"high":94,"low":94,"close":94,"volume":1}]}}}'
)
cat(wkcopilot_command(copilot, feeds), "\n")
cat(wkcopilot_version(), "\n")
```

### API

Those three functions are the package. `wkcopilot_new` stops on a spec it cannot read; a
wrong command comes back as `{"ok":false,"error":...}`. R frees the copilot when nothing
refers to it any more. What else a command can be:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-copilot/blob/main/docs/ARCHITECTURE.md#the-command-protocol).

## Benchmark

About 35 µs in the core for ten symbols and all six facts
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-copilot/blob/main/BENCHMARKS.md)).

## Documentation

- **R API page:** <https://copilot.wickra.org/api/r>
- **Example:** [`examples/r/context.R`](https://github.com/wickra-lib/wickra-copilot/blob/main/examples/r/context.R)
- **Formulas behind the sentences:** [FACTS.md](https://github.com/wickra-lib/wickra-copilot/blob/main/docs/FACTS.md#the-six-kinds)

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
