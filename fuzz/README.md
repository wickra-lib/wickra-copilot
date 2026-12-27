# Fuzzing Wickra Copilot

Feeds come from exchanges and questions from people, so neither can be trusted to have the
right shape. The targets here, written for
[cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html), send both through the core
in every wrong shape a fuzzer can think of.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01     # what the fuzz job of ci.yml uses
```

## Targets

| Target | What it exercises |
| --- | --- |
| `spec_parse` | Bytes as a context spec, JSON and TOML, and as the config of the command line tool. |
| `feed_parse` | Bytes as one `FeedSnapshot` and as a map of them. |
| `build_context` | A spec and feeds that can be parsed but make no sense together. |
| `query` | A context and a question, both made up: only kinds and symbols of that context may come back. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu feed_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu build_context
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu query
```

Without a limit they search on. With one, as in CI:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse -- -max_total_time=30
```

What counts as a find is a panic. A feed that is rejected with an `Err` is not one.
