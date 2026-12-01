# Copilot instructions for bgp-utils

## Build and test

- This is a Java 8-compatible Maven project. Build and run the complete JUnit 4 suite with `mvn test`.
- Run one test class with `mvn -Dtest=BgpUtilsTest test`.
- Run one test method with `mvn -Dtest=BgpUtilsTest#testMultipleAsnGroup test`.
- Produce the JAR with `mvn package`.
- No separate lint or formatting tool is configured in `pom.xml`.
- Maven output is written under `target/`; `target` is ignored by Git.

## Architecture

- `src/main/java/pambros/BgpUtils.java` is the complete public implementation.
- `BgpUtils.parse(String)` is the API entry point. It accepts BGP AS-path text containing ordinary ASN tokens and `{a,b,c}` expansion groups, and returns a `Collection<String>` of expanded, space-separated paths.
- `null`, empty, and whitespace-only input return an empty collection.
- `breakdown(...)` converts the input into ordered path elements: an ordinary token becomes a one-element array, while a brace group becomes an array containing its comma-separated values.
- `buildPaths(...)` recursively combines elements using a `Stack<String>` and emits the paths in the order the alternatives are encountered. Linked traversal is used to preserve that order.
- Adjacent duplicate ASNs are suppressed when paths are expanded, rather than emitted as repeated neighbors.

## Conventions

- Keep the implementation in the `pambros.BgpUtils` public class and add corresponding JUnit 4 tests to `pambros.BgpUtilsTest`.
- Tests use JUnit 4 imports and `org.junit.Test`; assertions are read with an `Iterator<String>` when checking expansion order.
- Preserve insertion/order semantics in both implementation and tests: expansion combinations are expected in brace-group alternative order.
- Existing code uses tabs, `final` for parameters and many local values, and `LinkedList`/`Collection` for ordered output.
- Parser behavior is tightly tied to spaces, commas, `{`, and `}`. Changes must cover plain paths, repeated ASNs, multiple groups, extra whitespace, and adjacent brace groups.
