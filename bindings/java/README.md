<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Copilot — a local market copilot grounded in real order book, liquidation and funding microstructure" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/ci.svg)](https://github.com/wickra-lib/wickra-copilot/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-copilot)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-copilot)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-copilot/license.svg)](https://github.com/wickra-lib/wickra-copilot#license)

# Wickra Copilot — Java

---

**A local market copilot: an LLM grounded in real order book, liquidation and funding microstructure — for Java. `org.wickra:wickra-copilot` — prebuilt native library inside the jar, no JNI, no system dependencies.**

What a retrieval step is for documents, this class is for a market: it finds the facts a
model may use, and nothing else gets into the prompt. It works offline and needs no key;
the request to the model is made by your own client.

## Requirements

- **JDK 22 or later**, for `java.lang.foreign`.
- `--enable-native-access=ALL-UNNAMED` on the command line, or the JVM warns about the
  native core.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-copilot</artifactId>
  <version>0.2.3</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-copilot:0.2.3")
```

The jar carries the native core for every platform and unpacks yours at the first use;
`-Dnative.lib.dir=<dir>` makes it take one you built.

### Building from this repository (contributors)

```sh
cargo build -p wickra-copilot-c --release
mvn -q test
```

## Quick start

```java
import org.wickra.copilot.Copilot;

String spec = "{\"symbols\":[\"BTCUSDT\"],\"lookback\":3,\"facts\":[\"price_move\"]}";
try (Copilot copilot = new Copilot(spec)) {
    String feeds = "{\"cmd\":\"build_context\",\"feeds\":{\"BTCUSDT\":{\"symbol\":\"BTCUSDT\",\"candles\":["
            + "{\"ts\":1,\"open\":100,\"high\":100,\"low\":100,\"close\":100,\"volume\":1},"
            + "{\"ts\":2,\"open\":97,\"high\":97,\"low\":97,\"close\":97,\"volume\":1},"
            + "{\"ts\":3,\"open\":94,\"high\":94,\"low\":94,\"close\":94,\"volume\":1}]}}}";
    System.out.println(copilot.command(feeds));
    System.out.println(Copilot.version());
}
```

### API

`IllegalArgumentException` from the constructor means the spec is no `ContextSpec`. After
that nothing you send throws: a command the core does not know comes back as a string with
`"ok":false`. The list of commands is in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-copilot/blob/main/docs/ARCHITECTURE.md#the-command-protocol).
One `Copilot` remembers the last context, so `query` can follow `build_context` without
sending the feeds again.

## Benchmark

From one symbol to a thousand the core goes from about 3.1 µs to about 2.5 ms, six facts
each ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-copilot/blob/main/BENCHMARKS.md)).

## Documentation

- **Java API page:** <https://copilot.wickra.org/api/java>
- **Example:** [`examples/java/Context.java`](https://github.com/wickra-lib/wickra-copilot/blob/main/examples/java/Context.java)
- **Why a model cannot change a number here:** [GROUNDING.md](https://github.com/wickra-lib/wickra-copilot/blob/main/docs/GROUNDING.md)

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
