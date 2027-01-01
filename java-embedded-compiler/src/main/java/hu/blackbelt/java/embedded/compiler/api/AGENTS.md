# AGENTS.md — `java-embedded-compiler/src/main/java/hu/blackbelt/java/embedded/compiler/api`

Public API of the embedded compiler: compile settings, the compiler plug-in point and the compile entry points.

| File | Purpose |
| --- | --- |
| `CompilerContext.java` | Compile settings built with `compilerContextBuilder`: output directory, compilation files or units, class path, factory, class loader. `getClassLoader()` builds and caches a `CompositeClassLoader` from the class loader, bundle wiring, `sameClassLoaderAs` and the thread context loader. `preferEclipseCompiler` defaults to false. `classPath` is never read. |
| `CompilerFactory.java` | Plug-in point for one compiler: `getCompiler()` returns the `JavaCompiler`, `getName()` is the type key, `getExtraArgs()` lists javac options that `CompilerUtil` appends. |
| `CompilerUtil.java` | `compile` takes the factory from the context or `ServiceLoader`, adds `-g`/`-g:none`, `-proc:none` when `disablePreprocessors`, and fixed `-source 1.8 -target 1.8`; it casts the output manager to `FileOutputManager`. `compileAsClass` fallback `CompilerUtil.class.getClass()` is `Class.class`, but unreachable since `getClassLoader()` never returns null. |
| `FileOutputManager.java` | Interface declaring `getOutputJavaFileObjects()`; not a marker. `compile` casts the file manager to it, so a manager without it fails with a cast error. |
| `FullyQualifiedName.java` | Interface declaring `getFullyQualifiedName()`; not a marker. `compileAsClass` requires it on every output object and throws `RuntimeException` otherwise. |
