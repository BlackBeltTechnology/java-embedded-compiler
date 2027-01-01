# AGENTS.md — `java-embedded-compiler/src/main/java/hu/blackbelt/java/embedded/compiler/api/fileobject`

`JavaFileObject` implementations for compiler input and output: files, in-memory sources, class resources, and OSGi bundle entries.

| File | Purpose |
| --- | --- |
| `ClassFileObject.java` | File-backed output `JavaFileObject` for one class. `openOutputStream` creates the parent directories, then opens a `FileOutputStream`. `getFullyQualifiedName` returns the constructor argument and is not checked against the path. |
| `CustomClasLoaderJavaFileObject.java` | Read-only class `JavaFileObject` for a URI from a jar or directory. `binaryName()` returns the dotted name; `openInputStream` opens the URI. Writers, `getCharContent`, `getNestingKind` and `getAccessLevel` throw `UnsupportedOperationException`. The class name is misspelled. |
| `JavaFileObjects.java` | Factory methods `forSourceString`, `forSourceLines`, `forResource` and `deduceKind`. `forSourceString` rejects names starting with `package `. Private `StringSourceJavaFileObject` is never used. The header keeps the Google 2013 copyright and Apache license text. |
| `MemoryJavaFileObject.java` | In-memory source or class `JavaFileObject` with `String` content. `openInputStream` encodes it as UTF-8; `getCharContent` returns it unchanged. `binaryName` is the name with `/` separators plus `.class`. `toUri` always ends in `.java`, also for CLASS kind. |
| `OsgiJavaFileFolder.java` | Collects `.class` resources of one package from every bundle wiring through `listResources`, recursive. `enumerateWiring` opens each stream to test it and never closes it. Its FileNotFoundException branch duplicates the success branch. |
| `OsgiJavaFileObject.java` | Read-only `JavaFileObject` backed by a bundle `URL`; `openInputStream` and `toUri` use it. `binaryName` keeps the resource path with slashes. The constructor computes `stripName` and never uses it. `getName` is the part after the last `/`. |
