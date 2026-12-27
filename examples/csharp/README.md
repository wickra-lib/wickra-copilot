# Wickra Copilot examples — C#

`Context/Program.cs` gives three candles to the [C# binding](../../bindings/csharp) and
prints what the copilot makes of them. It loads the core of your checkout:

```bash
cargo build -p wickra-copilot-c --release
```

## Run

```bash
dotnet run --project examples/csharp/Context
```

## The examples

| Example | What it does |
|---------|--------------|
| `Context/Program.cs` | Prints the version, the context as JSON, and `facts: 1`. |
