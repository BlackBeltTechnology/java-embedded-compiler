# AGENTS.md — `java-embedded-compiler/src/main/java/hu/blackbelt/java/embedded/compiler/api/filemanager`

`JavaFileManager` implementations: classpath lookup through class loaders, in-memory output, fixed-directory output and OSGi bundle lookup.

| File | Purpose |
| --- | --- |
| `CustomClassLoaderJavaFileManager.java` | Standard file manager that lists `CLASS_PATH` packages through `CustomClassLoaderPackageInternalsFinder` and returns the supplied class loader. `list` sends `java.*` packages and `PLATFORM_CLASS_PATH` to the delegate and returns an empty list for every other location or kind. |
| `CustomClassLoaderPackageInternalsFinder.java` | Finds `.class` files of one package in each classpath entry from `getResources`: `find(packageName)` walks directories in `processDir` and jars in `processJar`. `processJar` never closes the `getJarFile()` handle. `processDir` uses `listFiles()` without a null check. |
| `ForwardingStandardJavaFileManager.java` | Delegating base for `StandardJavaFileManager`; the constructor takes the delegate and a class loader. `setLocationFromPaths` calls the delegate's method by reflection and returns silently on JDK below 9. |
| `InMemoryJavaFileManager.java` | Keeps output in a Guava `LoadingCache` keyed by `mem:///` URI. `getJavaFileForOutput` and `getFileForOutput` create entries; `getOutputJavaFileObjects` returns them; `getGeneratedSources` keeps SOURCE_OUTPUT sources. `hasLocation`, `list` and `inferBinaryName` only call super. Readers and writers use the platform default charset. |
| `OsgiJavaFileManager.java` | Wraps a `JavaFileManager` for OSGi. With a bundle context, `list` builds per-package folder entries cached in `folderMap`, and `getJavaFileForInput` looks them up there. `bundleChanged` flushes packages on RESOLVED or UNRESOLVED. `folderMap` is a plain HashMap used from listener threads. The constructor's loop over bundles has an empty body. |
| `StaticOutputDirectoryJavaFileManager.java` | Writes `.class` output into a fixed `outDir`. `getJavaFileForOutput` records a `ClassFileObject` for CLASS kind; other kinds throw `UnsupportedOperationException`. `getOutputJavaFileObjects` returns the recorded list. Implements FileOutputManager. |
