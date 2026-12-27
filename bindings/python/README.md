<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Copilot — a local market copilot grounded in real order book, liquidation and funding microstructure" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/ci.svg)](https://github.com/wickra-lib/wickra-copilot/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-copilot)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/pypi.svg)](https://pypi.org/project/wickra-copilot/)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/license.svg)](https://github.com/wickra-lib/wickra-copilot#license)

# Wickra Copilot — Python

---

**A local market copilot: an LLM grounded in real order book, liquidation and funding microstructure — for Python. `pip install wickra-copilot` — prebuilt wheels for Linux, macOS and Windows, nothing to compile.**

A model asked why Bitcoin fell will invent a reason. Asked the same with this context in
the prompt, it has the fall, the liquidations and the funding in figures. The package makes
the context; which model reads it, and with whose key, is up to you.

## Install

```bash
pip install wickra-copilot     # CPython 3.9 or newer, no dependencies
```

### Building from this repository (contributors)

```sh
maturin develop --release   # inside a virtualenv
pytest
```

## Quick start

```python
import json
from wickra_copilot import Copilot

spec = json.dumps({
    "symbols": ["BTCUSDT"],
    "lookback": 3,
    "facts": ["price_move"],
})

feeds = {"BTCUSDT": {"symbol": "BTCUSDT", "candles": [
    {"ts": 1, "open": 100.0, "high": 100.0, "low": 100.0, "close": 100.0, "volume": 1.0},
    {"ts": 2, "open": 97.0, "high": 97.0, "low": 97.0, "close": 97.0, "volume": 1.0},
    {"ts": 3, "open": 94.0, "high": 94.0, "low": 94.0, "close": 94.0, "volume": 1.0},
]}}

copilot = Copilot(spec)
context = json.loads(copilot.command(json.dumps({"cmd": "build_context", "feeds": feeds})))
print(context["facts"][0]["human"])  # BTCUSDT dropped -6.00% over the last 3 bars.
```

### Surface

For a prompt, join the sentences:

```python
prompt = "Answer only from these facts:\n" + "\n".join(f["human"] for f in context["facts"])
```

`Copilot("{}")` starts without a spec; one that cannot be read raises `ValueError`. A
wrong command raises nothing and gives `{"ok": False, "error": ...}`. All commands, with
`query` for the facts a question is about, are in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-copilot/blob/main/docs/ARCHITECTURE.md#the-command-protocol).

## Benchmark

The six facts of a hundred symbols are ready in about 0.27 ms, of a thousand in about
2.5 ms ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-copilot/blob/main/BENCHMARKS.md)).

## Documentation

- **Python API page:** <https://copilot.wickra.org/api/python>
- **Example:** [`examples/python/context.py`](https://github.com/wickra-lib/wickra-copilot/blob/main/examples/python/context.py)
- **Recipes:** [Cookbook.md](https://github.com/wickra-lib/wickra-copilot/blob/main/docs/Cookbook.md)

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

[PyO3]: https://pyo3.rs
[maturin]: https://www.maturin.rs
