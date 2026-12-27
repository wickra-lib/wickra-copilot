# Wickra Copilot examples

A runnable "build a market context" example in every language. Each one builds a
copilot from the same spec (a single `price_move` fact over a 3-bar lookback),
feeds an inline three-bar dump (`100 → 97 → 94` on `BTCUSDT`) and prints the
version and the resulting `MarketContext`.

What it finds is one fact, `BTCUSDT dropped -6.00% over the last 3 bars.` Run the
commands from the repository root.

## Rust — `examples/rust/`

```bash
cargo run -q --manifest-path examples/rust/Cargo.toml
```

| Example | What it does |
| --- | --- |
| `src/main.rs` | Skips the JSON commands: `build_context(&feeds, &spec)` returns a `MarketContext`. |

## C / C++ — `examples/c/`

```bash
cargo build -p wickra-copilot-c --release
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

| Example | What it does |
| --- | --- |
| `context.c` | Builds the context and prints it. |
| `context.cpp` | Also asks a question, once of the copilot that built the context and once of a fresh one that is handed it, and compares the two answers. |

## C# — `examples/csharp/`

```bash
cargo build -p wickra-copilot-c --release
dotnet run --project examples/csharp/Context
```

| Example | What it does |
| --- | --- |
| `Context/Program.cs` | Counts the facts with `System.Text.Json`. |

## Go — `examples/go/`

```bash
cargo build -p wickra-copilot-c --release      # then stage it, see examples/go/README.md
cd examples/go && go run .
```

| Example | What it does |
| --- | --- |
| `context.go` | Sends the feeds as one raw string. |

## R — `examples/r/`

```bash
R CMD INSTALL bindings/r
Rscript examples/r/context.R
```

| Example | What it does |
| --- | --- |
| `context.R` | Needs no JSON package: the command is pasted together. |

## Java — `examples/java/`

```bash
cargo build -p wickra-copilot-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
javac -cp bindings/java/target/classes examples/java/Context.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" Context
```

| Example | What it does |
| --- | --- |
| `Context.java` | Two string constants and a `try` that frees the copilot. |

## Python — `examples/python/`

```bash
pip install wickra-copilot
python examples/python/context.py
```

| Example | What it does |
| --- | --- |
| `context.py` | Keeps spec and feeds as dicts. |

## Node.js — `examples/node/`

`package.json` there takes `wickra-copilot` from `../../bindings/node`, so the addon comes
first:

```bash
( cd bindings/node && npm install --no-audit --no-fund && npx napi build --platform --release )
( cd examples/node && npm install --no-audit --no-fund )
node examples/node/context.js
```

| Example | What it does |
| --- | --- |
| `context.js` | Prints the JSON as it comes and the number of facts in it. |

## WASM — `examples/wasm/`

```bash
wasm-pack build bindings/wasm --target web
python -m http.server 8000     # then open http://localhost:8000/examples/wasm/context.html
```

| Example | What it does |
| --- | --- |
| `context.html` | Shows the facts in a table and routes a question to them. |

## Example datasets

There is none: three bars fit into the source. Forty of them for each of two symbols, with
book, trades, funding, open interest and liquidations, are in
[`../golden/feeds/`](../golden/feeds).

## Asking a model

The [`ask/`](ask/) example goes one step further: it grounds the same context and
then asks a real LLM to answer *only* from those facts, through the separate
`wickra-copilot-llm` adapter. It is the one example that talks to the network, so it is
**not** part of CI — it compiles there but is only ever run locally. It defaults
to a local [Ollama](https://ollama.com) server (no API key):

```bash
cargo run -p wickra-copilot-ask-example

# or any OpenAI-compatible endpoint:
WICKRA_COPILOT_PROVIDER=openai \
  WICKRA_COPILOT_API_KEY=sk-... \
  WICKRA_COPILOT_MODEL=gpt-4o-mini \
  cargo run -p wickra-copilot-ask-example
```

The grounding context is deterministic; the model's answer is not, and is never
pinned by any test.
