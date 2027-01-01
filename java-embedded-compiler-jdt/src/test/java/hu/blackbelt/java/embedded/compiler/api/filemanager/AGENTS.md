# AGENTS.md — `java-embedded-compiler-jdt/src/test/java/hu/blackbelt/java/embedded/compiler/api/filemanager`

JUnit 4 tests for the JDT compiler path of the embedded compiler API.

| File | Purpose |
| --- | --- |
| `JdtCompilerUtilTest.java` | JUnit 4 tests for `JdtCompilerFactory` through `compile` and `compileAsClass`. `setup` builds a URLClassLoader from `target/test-classes` jars `jakarta.ws.rs-api-4.0.0.jar` and `snakeyaml-1.24.jar`. `testOkCodeFromFileToMemoryWithStandardCompiler` reads no file: it compiles the same inline source as the string test. `OK_CLASSES` is a hard-coded class list. |
