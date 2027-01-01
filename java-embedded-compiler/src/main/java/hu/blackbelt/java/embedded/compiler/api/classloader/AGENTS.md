# AGENTS.md — `java-embedded-compiler/src/main/java/hu/blackbelt/java/embedded/compiler/api/classloader`

Class loaders that make freshly compiled classes and composed class paths visible to `compileAsClass`.

| File | Purpose |
| --- | --- |
| `CompiledJavaFileObjectsClassLoader.java` | Defines classes from the compiled `JavaFileObject`s given to the constructor. `findClass` matches them by `FullyQualifiedName` and otherwise calls `super.findClass`. `classCache` is declared but never written. |
| `CompositeClassLoader.java` | Tries a list of loaders in order. `append` adds one and ignores duplicates; `remove` drops one. `insert` always throws `UnsupportedOperationException`. `getResources` merges all loaders through `CompoundEnumeration`. Parent is fixed to the loader of `CompositeClassLoader`. |
