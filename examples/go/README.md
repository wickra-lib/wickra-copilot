# Wickra Copilot examples — Go

`context.go` is the shortest way through the [Go binding](../../bindings/go): `New`,
`Command`, `Close`. The library it links against in a checkout is put in place once:

```bash
cargo build -p wickra-copilot-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_copilot.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go && go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `context.go` | Finds a fall of six percent in three bars. |
