# AGENTS.md — `java-embedded-compiler/src/main/java/hu/blackbelt/java/embedded/compiler/api/exception`

Exception type for failed compilations.

| File | Purpose |
| --- | --- |
| `CompileException.java` | Checked exception that carries javac `Diagnostic` objects; `getDiagnostics()` returns all of them. The message, built by `getDiagMessages`, lists only ERROR entries with message, source and line. Warnings appear only in `getDiagnostics()`. |
