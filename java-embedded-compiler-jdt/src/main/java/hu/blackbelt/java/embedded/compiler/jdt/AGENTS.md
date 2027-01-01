# AGENTS.md — `java-embedded-compiler-jdt/src/main/java/hu/blackbelt/java/embedded/compiler/jdt`

OSGi compiler factory backed by the JDK's system compiler.

| File | Purpose |
| --- | --- |
| `JdtCompilerFactory.java` | OSGi component with `compileType=system`. `getCompiler()` returns `ToolProvider.getSystemJavaCompiler()` and throws `IllegalStateException` when none is available. `getName()` is `system`; no extra arguments. |
