# Wickra Copilot examples — R

`context.R` uses the [R package](../../bindings/r). Install the released one, or this
checkout's:

```bash
cargo build -p wickra-copilot-c --release
export WKCOPILOT_INC="$PWD/bindings/c/include" WKCOPILOT_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKCOPILOT_LIB:$LD_LIBRARY_PATH"     # on Windows: PATH
R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/context.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `context.R` | Prints the context; `jsonlite::fromJSON` would make a data frame of its facts. |
