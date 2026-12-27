# Wickra Copilot examples — Java

`Context.java` builds a context with the [Java binding](../../bindings/java) and prints the
JSON a prompt would be made from. Build the core and the classes of the binding first:

```bash
cargo build -p wickra-copilot-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
```

## Run

```bash
javac -cp bindings/java/target/classes examples/java/Context.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" Context
```

Windows wants `;` instead of `:` in the class path. The jar from Maven Central needs no
`native.lib.dir`.

## The examples

| Example | What it does |
|---------|--------------|
| `Context.java` | Reads nothing and depends on nothing but the binding. |
