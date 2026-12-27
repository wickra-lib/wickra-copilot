# Wickra Copilot WASM examples

`context.html` does in the page what a chat backend would do on a server: find the facts
and choose those a question is about. No model is asked and nothing leaves the browser.

## Build

The page looks for the module in `bindings/wasm/pkg`:

```bash
wasm-pack build bindings/wasm --target web
```

## Serve

```bash
python -m http.server 8000     # in the repository root
```

Then open <http://localhost:8000/examples/wasm/context.html>. It has to come from a server,
a module script does not load from a file.

## Demos

| Demo | What it shows |
|------|---------------|
| `context.html` | A table of facts and the tool calls for one question, taken from the stored context and from one passed inline; it reports an error should they differ. |

## See also

- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — the same with the npm
  package and a bundler, where `init()` falls away.
- [`docs/TOOL_CALLING.md`](../../docs/TOOL_CALLING.md) — the words the question is searched
  for.
