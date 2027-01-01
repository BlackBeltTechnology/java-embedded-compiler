# AGENTS.md — `java-embedded-compiler-itest/src/test/java/hu/blackbelt/java/embedded/compiler/itest`

Pax Exam integration tests: the compiler service runs inside Karaf.

| File | Purpose |
| --- | --- |
| `CompilerUtilITest.java` | Pax Exam IT of `CompilerService` under Karaf. `*StandardCompiler` tests only leave `preferEclipseCompiler` unset; both factories have equal rank, so the service picks `eclipse` for them too. The ECJ bundle is pinned to `3.21.0_1`. `OK_CLASSES` and the helpers are duplicated from the ECJ unit test. |
| `KarafFeatureProvider.java` | Pax Exam helper: `karafConfig`, `karafUrl`, `getFreePort`, `getKarafPort`, `waitWebPage` (polls with `sleepOrTimeout`), `getOsgiService`. `getFreePort` releases the port before Karaf binds it. |
