<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Copilot — a local market copilot grounded in real order book, liquidation and funding microstructure" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/ci.svg)](https://github.com/wickra-lib/wickra-copilot/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-copilot)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/release.svg)](https://github.com/wickra-lib/wickra-copilot/releases/latest)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/license.svg)](https://github.com/wickra-lib/wickra-copilot#license)

# Wickra Copilot — C / C++

---

**A local market copilot: an LLM grounded in real order book, liquidation and funding microstructure — for C / C++. `cargo build -p wickra-copilot-c --release` — a prebuilt shared/static library plus a generated `wickra_copilot.h`, no system dependencies.**

Turn order book, liquidations and funding into sentences that are true, for a prompt you
send yourself. This library opens no connection and takes no API key; the model is your
program's business.

## Install

```bash
# wickra-copilot-c-<target>.tar.gz with both headers, shared and static library:
#   https://github.com/wickra-lib/wickra-copilot/releases
# or from a checkout, into target/release/:
cargo build -p wickra-copilot-c --release
```

## Quick start

[`examples/c/context.c`](https://github.com/wickra-lib/wickra-copilot/blob/main/examples/c/context.c) lets the core notice a fall from 100 to 94:

```c
/* A minimal C example: build a market context through the wickra-copilot C ABI. */
#include <stdio.h>
#include <stdlib.h>

#include "wickra_copilot.h"

static const char *SPEC =
    "{\"symbols\":[\"BTCUSDT\"],\"lookback\":3,\"facts\":[\"price_move\"]}";

/* A three-bar BTC dump (100 -> 94) fed inline as a build_context command. */
static const char *BUILD =
    "{\"cmd\":\"build_context\",\"feeds\":{\"BTCUSDT\":{\"symbol\":\"BTCUSDT\","
    "\"candles\":["
    "{\"ts\":1,\"open\":100,\"high\":100,\"low\":100,\"close\":100,\"volume\":1},"
    "{\"ts\":2,\"open\":97,\"high\":97,\"low\":97,\"close\":97,\"volume\":1},"
    "{\"ts\":3,\"open\":94,\"high\":94,\"low\":94,\"close\":94,\"volume\":1}]}}}";

/* Length-out protocol: learn the length, then read into a caller buffer.
   Returns a malloc'd NUL-terminated string the caller must free, or NULL. */
static char *run(WickraCopilot *copilot, const char *cmd) {
    int len = wickra_copilot_command(copilot, cmd, NULL, 0);
    if (len < 0) {
        fprintf(stderr, "command failed: code %d\n", len);
        return NULL;
    }
    char *buf = (char *)malloc((size_t)len + 1);
    if (!buf) {
        return NULL;
    }
    wickra_copilot_command(copilot, cmd, buf, (size_t)len + 1);
    return buf;
}

int main(void) {
    WickraCopilot *copilot = wickra_copilot_new(SPEC);
    if (!copilot) {
        fprintf(stderr, "failed to build copilot\n");
        return 1;
    }

    char *context = run(copilot, BUILD);
    if (!context) {
        wickra_copilot_free(copilot);
        return 1;
    }

    printf("wickra-copilot %s\n", wickra_copilot_version());
    printf("context: %s\n", context);

    free(context);
    wickra_copilot_free(copilot);
    return 0;
}
```

### Surface

```c
#include "wickra_copilot.h"

WickraCopilot *wickra_copilot_new(const char *spec_json);
void           wickra_copilot_free(WickraCopilot *handle);
int32_t        wickra_copilot_command(WickraCopilot *handle,
                                     const char *cmd_json,
                                     char *out, size_t cap);
const char    *wickra_copilot_version(void);
```

`wickra_copilot_new` answers `NULL` to a spec it cannot read; `"{}"` makes a copilot
without one, for `set_spec` later. `wickra_copilot_free(NULL)` does nothing, and the
version string is not to be freed. The text of an answer is fetched in two steps:

```c
int32_t len = wickra_copilot_command(c, cmd, NULL, 0);      /* without the NUL */
char *facts = malloc((size_t)len + 1);
wickra_copilot_command(c, cmd, facts, (size_t)len + 1);     /* a buffer of that size at once saves the first call */
/* len < 0: -1 a null pointer, -2 cmd is not UTF-8, -3 a panic was caught */
```

The context is built once for both steps: the handle keeps an answer that was asked for
but not collected, and hands it out when the same command comes again. A spec or command
that is wrong is reported inside the JSON, as `{"ok":false,"error":...}`. Which commands
there are and what they return:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-copilot/blob/main/docs/ARCHITECTURE.md#the-command-protocol).

### C++

`wickra_copilot.hpp` needs C++17 and nothing to link beyond the C library.
`wickra::Copilot` frees its handle by itself and its `command` returns a `std::string`; a
negative code is thrown as `wickra::CopilotError`, while `{"ok":false,...}` stays an
ordinary answer.
[`context.cpp`](https://github.com/wickra-lib/wickra-copilot/blob/main/examples/c/context.cpp)
shows it.

### Header generation

```sh
# after a change to the ABI; CI holds the committed header against a new one
cbindgen --config cbindgen.toml --crate wickra-copilot-c --output include/wickra_copilot.h
```

## Benchmark

All six facts of one symbol take the core about 3.1 µs, those of a hundred symbols about
0.27 ms: [BENCHMARKS.md](https://github.com/wickra-lib/wickra-copilot/blob/main/BENCHMARKS.md).

## Documentation

- **C and C++ API page:** <https://copilot.wickra.org/api/c>
- **Examples:** [`context.c` and `context.cpp`](https://github.com/wickra-lib/wickra-copilot/tree/main/examples/c)
- **From which value on something is a fact:** [FACTS.md](https://github.com/wickra-lib/wickra-copilot/blob/main/docs/FACTS.md#thresholds-at-a-glance)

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

[cbindgen]: https://github.com/mozilla/cbindgen
