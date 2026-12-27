# Wickra Copilot — C / C++ examples

`context.c` asks what happened in three bars and prints the answer; it uses the C
functions of [`wickra_copilot.h`](../../bindings/c/include/wickra_copilot.h).
`context.cpp` goes on and asks a question about it, with the class of
[`wickra_copilot.hpp`](../../bindings/c/include/wickra_copilot.hpp).

## Build the library

From the workspace root:

```sh
cargo build -p wickra-copilot-c --release
```

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/context.c -I bindings/c/include -L target/release -lwickra_copilot -lm -o context
LD_LIBRARY_PATH=target/release ./context        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/context.c -I bindings/c/include target/release/wickra_copilot.dll -lm -o context.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `context.c` | One command, one JSON context, every buffer freed. |
| `context.cpp` | `build_context`, then the same `query` with the stored and with an inline context; it fails if the two disagree. |
| `golden_test.c` | A test: the five contexts of [`golden/`](../../golden), byte for byte. |

## Usage shape

To put real data in, replace the candles in the command by yours and add `orderbook`,
`trades`, `funding`, `open_interest` or `liquidations` beside them; what a feed may hold
is shown by [`golden/feeds/BTCUSDT.json`](../../golden/feeds/BTCUSDT.json).
