<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Copilot — a local market copilot grounded in real order book, liquidation and funding microstructure" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/ci.svg)](https://github.com/wickra-lib/wickra-copilot/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-copilot)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/nuget.svg)](https://www.nuget.org/packages/Wickra.Copilot)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/license.svg)](https://github.com/wickra-lib/wickra-copilot#license)

# Wickra Copilot — C#

---

**A local market copilot: an LLM grounded in real order book, liquidation and funding microstructure — for C#. `dotnet add package Wickra.Copilot` — prebuilt native library, no system dependencies.**

Give the chat model in your .NET application something to stand on: measured statements
about a market, sorted by weight, each with a sentence ready for the prompt. Calling the
model stays with you; the package has no network code.

## Install

```bash
dotnet add package Wickra.Copilot     # .NET 8 or later
```

### Requirements

The .NET 8 SDK. The native part for each platform is in the package.

### Building from this repository (contributors)

```sh
cargo build -p wickra-copilot-c --release     # found in the workspace's target/release
dotnet test bindings/csharp
```

## Quick start

```csharp
using Wickra.Copilot;

const string spec = "{\"symbols\":[\"BTCUSDT\"],\"lookback\":3,\"facts\":[\"price_move\"]}";
using var copilot = new Copilot(spec);

const string feeds = "{\"cmd\":\"build_context\",\"feeds\":{\"BTCUSDT\":{\"symbol\":\"BTCUSDT\",\"candles\":["
    + "{\"ts\":1,\"open\":100,\"high\":100,\"low\":100,\"close\":100,\"volume\":1},"
    + "{\"ts\":2,\"open\":97,\"high\":97,\"low\":97,\"close\":97,\"volume\":1},"
    + "{\"ts\":3,\"open\":94,\"high\":94,\"low\":94,\"close\":94,\"volume\":1}]}}}";

Console.WriteLine(copilot.Command(feeds));
Console.WriteLine(Copilot.Version());
```

### API

The constructor throws `ArgumentException` on a spec it cannot read. `Command` does not
throw on a wrong command, it returns `{"ok":false,"error":...}`. Besides `build_context`
there is `query`, which picks the facts a question is about, and four small ones:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-copilot/blob/main/docs/ARCHITECTURE.md#the-command-protocol).

## Benchmark

The core folds a universe of ten symbols in about 35 µs, a thousand in about 2.5 ms. Next
to the seconds a model takes to answer that is nothing
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-copilot/blob/main/BENCHMARKS.md)).

## Documentation

- **C# API page:** <https://copilot.wickra.org/api/csharp>
- **Example:** [`examples/csharp/Context/Program.cs`](https://github.com/wickra-lib/wickra-copilot/blob/main/examples/csharp/Context/Program.cs)
- **How to put the facts into a prompt:** [LLM_ADAPTER.md](https://github.com/wickra-lib/wickra-copilot/blob/main/docs/LLM_ADAPTER.md)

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
