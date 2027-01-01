# AGENTS.md — `java-embedded-compiler-ecj/src/test/java/hu/blackbelt/java/embedded/compiler/ecj`

Unit tests of the ECJ compiler factory.

| File | Purpose |
| --- | --- |
| `EclipseCompilerUtilTest.java` | JUnit tests of `EclipeCompilerFactory`: ServiceLoader lookup, compile errors, and compiling `rest.northwind` sources to a directory or memory. `setup` replaces the context classloader and never restores it. |
