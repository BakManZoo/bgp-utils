# Copilot instructions for bgp-utils

## Build and test

- This is a Java 8-compatible Maven project. Build and run the complete JUnit 4 suite with `mvn test`.
- Run one test class with `mvn -Dtest=BgpUtilsTest test`.
- Run one test method with `mvn -Dtest=BgpUtilsTest#testMultipleAsnGroup test`.
- Produce the JAR with `mvn package`.
- JaCoCo coverage is generated automatically by `mvn test`; open `target/site/jacoco/index.html` for the HTML report and `target/site/jacoco/jacoco.csv` for machine-readable line/class coverage.
- No separate lint or formatting tool is configured in `pom.xml`.
- Maven output is written under `target/`; `target` is ignored by Git.

## Architecture and data flow

- `src/main/java/pambros/BgpUtils.java` is the complete public implementation.
- The project is a small Maven JAR; `pom.xml` declares JUnit 4.13.2 for tests and no application entry point or external runtime dependencies.
- `src/test/java/pambros/BgpUtilsTest.java` is the complete JUnit 4 behavior specification.
- `BgpUtils.parse(String)` is the public API entry point. It accepts ordinary ASN tokens and `{a,b,c}` expansion groups and returns a `Collection<String>` of expanded, space-separated paths.
- `null`, empty, and whitespace-only input return an empty collection.
- `breakdown(...)` converts the input into ordered path elements: an ordinary token becomes a one-element array, while a brace group becomes an array containing its comma-separated alternatives.
- `buildPaths(...)` recursively combines elements with a `Stack<String>`, then `toSpaceSeparatedString(...)` formats each leaf.
- The implementation is deterministic: alternatives are visited in source order and results are stored in a `LinkedList`, so tests should read the `Iterator<String>` to verify expansion order.
- Adjacent duplicate ASNs are suppressed at expansion time; for example, `111 {111,333}` does not repeat `111`.

## Conventions

- Keep the implementation in the `pambros.BgpUtils` public class and add corresponding JUnit 4 tests to `pambros.BgpUtilsTest`.
- Tests use JUnit 4 imports and `org.junit.Test`; assertions are read with an `Iterator<String>` when checking expansion order.
- Preserve insertion/order semantics in both implementation and tests: nested combinations follow brace-group alternative order, with each earlier group varying most slowly.
- Parser behavior is character-based and specifically tied to spaces, commas, `{`, and `}`. Brace groups may be adjacent to ordinary tokens or to another brace group.
- When changing parsing or expansion behavior, cover plain paths, repeated ASNs, multiple groups, extra whitespace, adjacent brace groups, and missing whitespace as existing tests do.
- Existing code uses tabs, `final` for parameters and many local values, and `LinkedList`/`Collection` for ordered output.
