# AGENTS.md — `java-embedded-compiler-osgi/src/main/java/hu/blackbelt/java/embedded/compiler/osgi`

OSGi service layer over the compiler API: a public service interface and its declarative-services implementation.

| File | Purpose |
| --- | --- |
| `CompilerService.java` | Service contract: `getCompilerFactory`, `compile` (returns `JavaFileObject`s) and `compileAsClass` (returns `Class` objects). Both compile methods declare `IOException` and `CompileException`. Implemented by `CompilerServiceImpl`. |
| `CompilerServiceImpl.java` | OSGi `@Component` that collects `CompilerFactory` services through `addCompilerFactory` and `removeCompilerFactory`. `ServiceKey` has no equals or hashCode, so `removeCompilerFactory` never matches. `getCompilerFactory` picks type `eclipse` when `isPreferEclipseCompiler`, else the highest rank. |
