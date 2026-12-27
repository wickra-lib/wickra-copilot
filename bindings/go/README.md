<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Copilot — a local market copilot grounded in real order book, liquidation and funding microstructure" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/ci.svg)](https://github.com/wickra-lib/wickra-copilot/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-copilot)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-copilot-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/license.svg)](https://github.com/wickra-lib/wickra-copilot#license)

# Wickra Copilot — Go

---

**A local market copilot: an LLM grounded in real order book, liquidation and funding microstructure — for Go. `go get github.com/wickra-lib/wickra-copilot-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

For a bot that has to say why the price fell: hand over candles, book, liquidations,
funding and open interest, and get back what really happened, largest first. The answer to
the user can come from a model or from the sentences alone.

## Install

```bash
go get github.com/wickra-lib/wickra-copilot-go     # needs cgo and a C compiler
```

The module has the core for each platform in it. On Windows ship `wickra_copilot.dll`, from
its `lib/windows_amd64`, together with your bot.

### Building from this repository (contributors)

```bash
cargo build -p wickra-copilot-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_copilot.so bindings/go/lib/linux_amd64/
cd bindings/go && go test ./...           # with the library on the loader path
```

## Quick start

```go
package main

import (
	"encoding/json"
	"fmt"

	copilot "github.com/wickra-lib/wickra-copilot-go"
)

func main() {
	spec := `{"symbols":["BTCUSDT"],"lookback":3,"facts":["price_move"]}`
	c, err := copilot.New(spec)
	if err != nil {
		panic(err)
	}
	defer c.Close()

	feeds := map[string]any{"BTCUSDT": map[string]any{
		"symbol": "BTCUSDT",
		"candles": []map[string]any{
			{"ts": 1, "open": 100.0, "high": 100.0, "low": 100.0, "close": 100.0, "volume": 1.0},
			{"ts": 2, "open": 97.0, "high": 97.0, "low": 97.0, "close": 97.0, "volume": 1.0},
			{"ts": 3, "open": 94.0, "high": 94.0, "low": 94.0, "close": 94.0, "volume": 1.0},
		},
	}}
	build, _ := json.Marshal(map[string]any{"cmd": "build_context", "feeds": feeds})
	out, err := c.Command(string(build))
	if err != nil {
		panic(err)
	}
	fmt.Println(out)
}
```

`New` returns an error for a spec it cannot read. A wrong command gives a nil error and
`{"ok":false,"error":...}` in `out`; the
[six commands](https://github.com/wickra-lib/wickra-copilot/blob/main/docs/ARCHITECTURE.md#the-command-protocol)
are few enough to know by heart.

## Benchmark

A few hundred thousand symbols a second, whether there are ten of them or a thousand: the
facts of one do not depend on another
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-copilot/blob/main/BENCHMARKS.md)).

## Documentation

- **Go API page:** <https://copilot.wickra.org/api/go>
- **Example:** [`examples/go/context.go`](https://github.com/wickra-lib/wickra-copilot/blob/main/examples/go/context.go)
- **Which words of a question lead to which fact:** [TOOL_CALLING.md](https://github.com/wickra-lib/wickra-copilot/blob/main/docs/TOOL_CALLING.md#the-routing-table)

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
