# AGENTS.md — `java-embedded-compiler-ecj/src/main/java/hu/blackbelt/java/embedded/compiler/ecj`

OSGi compiler factory backed by the Eclipse compiler (ECJ), with a wrapper that feeds it in-memory sources.

| File | Purpose |
| --- | --- |
| `EclipeCompilerFactory.java` | OSGi component with `compileType=eclipse`. Returns an `EclipseCompiler` whose tasks go through `EclipseCompilerWrapper.getTask`. `getName()` is `eclipse`; extra argument `-warn:none`. |
| `EclipseCompilerWrapper.java` | `getTask` builds an `EclipseCompilerImpl` over the `JavaFileObject`s. Sets compliance, source and target to 1.8 before `configure` runs. `setProcessors` computes a processor array and discards it, so processors passed through `setProcessors` are ignored. |
