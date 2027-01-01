# Java Embedded Compiler - Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/java-embedded-compiler
**License:** Apache License 2.0
**Java Version:** 11 (source and target)
**Build System:** Maven 3.9.4 with OSGi bundle packaging (Felix maven-bundle-plugin)

1. **Runtime Java compilation** — Provides an API for compiling Java source code at runtime, supporting both in-memory and file-based output
2. **Pluggable compiler backends** — Supports the JDK system compiler (javac via `ToolProvider`) and Eclipse Compiler for Java (ECJ) as interchangeable strategies
3. **OSGi integration** — Full support for OSGi environments with bundle-aware classloading, dynamic compiler service registration via Declarative Services, and Karaf deployment
4. **Flexible classloading** — Composite classloaders, custom classloader wrapping, and compiled-bytecode classloaders enable loading compiled classes in complex classloader hierarchies
5. **ServiceLoader discovery** — Compiler factories are discovered automatically via `java.util.ServiceLoader` in standard Java, or via OSGi DS `@Reference` in OSGi containers

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Directory Structure

```
java-embedded-compiler/
├── java-embedded-compiler/          # Core API module
├── java-embedded-compiler-jdt/      # JDK system compiler implementation
├── java-embedded-compiler-ecj/      # Eclipse ECJ compiler implementation
├── java-embedded-compiler-osgi/     # OSGi service wrapper
├── java-embedded-compiler-itest/    # Integration tests (Karaf + Pax Exam)
├── java-embedded-compiler-reports/  # JaCoCo coverage aggregation
├── .github/workflows/               # GitHub Actions CI/CD pipelines
├── .mvn/                            # Maven wrapper and JVM config
├── openspec/                        # OpenSpec configuration
└── pom.xml                          # Parent POM
```

## Core Modules

### API Layer

| Module | Type | Purpose |
|--------|------|---------|
| `java-embedded-compiler/` | Library | Core API with `CompilerContext` (builder), `CompilerFactory` (strategy interface), `CompilerUtil` (static compilation entry point), file managers, classloaders, and file objects |

### Compiler Implementations

| Module | Type | Purpose |
|--------|------|---------|
| `java-embedded-compiler-jdt/` | OSGi Bundle | `JdtCompilerFactory` — wraps `ToolProvider.getSystemJavaCompiler()`. Requires a JDK (not JRE). Registered as OSGi component with `compileType=system`. |
| `java-embedded-compiler-ecj/` | OSGi Bundle | `EclipseCompilerFactory` — wraps the Eclipse ECJ compiler with a custom `EclipseCompilerWrapper` that handles two-pass compilation (module-info first, then sources). Registered as `compileType=eclipse`. Passes `-warn:none` by default. |

### Runtime & Integration

| Module | Type | Purpose |
|--------|------|---------|
| `java-embedded-compiler-osgi/` | OSGi Bundle | `CompilerService` interface and `CompilerServiceImpl` DS component. Dynamically discovers `CompilerFactory` services, ranks them by `SERVICE_RANKING`, and selects the appropriate compiler based on `CompilerContext.preferEclipseCompiler`. |
| `java-embedded-compiler-itest/` | Test | Karaf 4.5.1 + Pax Exam 4.13.5 integration tests. Tests all compilation modes: file-to-directory, file-to-memory, string-to-memory, compile-as-class, and error handling — for both JDT and ECJ compilers. |
| `java-embedded-compiler-reports/` | Reports | JaCoCo aggregate coverage report across all modules. |

## Technology Stack

### Core Technologies
- **Java 11** — source and target compatibility
- **Google Guava 30.0-jre** — `LoadingCache` for in-memory file manager caching, `ImmutableList`, `Preconditions`
- **OSGi Core 6.0** — `BundleContext`, `BundleWiring`, `BundleListener` for bundle-aware compilation
- **OSGi Declarative Services 1.3** — `@Component`, `@Reference` annotations for service registration
- **Eclipse JDT/ECJ (Platform 4.18)** — Eclipse compiler implementation
- **Lombok 1.18.48** — `@Builder`, `@Getter`, `@Slf4j` for boilerplate reduction
- **SLF4J 2.0.16** — Logging abstraction

### Build & Quality
- **Maven 3.9.4** with Maven wrapper (`mvnw`)
- **Felix maven-bundle-plugin 5.1.8** — OSGi bundle packaging
- **flatten-maven-plugin 1.3.0** — CI-friendly `${revision}` versioning
- **JUnit 4.13.2** + **Hamcrest 2.2** + **Mockito 5.25.0** — Testing
- **Pax Exam 4.13.5** — OSGi container testing with Apache Karaf
- **JaCoCo 0.8.16** — Code coverage
- **SonarQube** — Code quality analysis
- **Logback 1.5.12** — Test logging

## Build Commands

The project includes a Maven wrapper. Always use `./mvnw` (or `mvnw.cmd` on Windows).

```bash
# Full build
./mvnw clean install

# Tests only
./mvnw clean test

# Skip tests
./mvnw clean install -DskipTests

# Build parent POM only (no sub-modules)
./mvnw clean install -DskipModules=true

# Run a specific test
./mvnw test -Dtest=CompilerUtilITest -f java-embedded-compiler-itest/pom.xml

# Deploy to Judong Nexus
./mvnw clean deploy -Prelease-judong
```

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `modules` | Active by default. Includes all sub-modules. Disable with `-DskipModules=true`. |
| `sign-artifacts` | GPG-sign artifacts for Maven Central publication. |
| `release-dummy` | Deploy to local `/tmp/` directory for testing the release process. |
| `release-judong` | Deploy to the Judong Nexus snapshot repository. |
| `release-central` | Deploy to Maven Central via Sonatype OSSRH with auto-release. |
| `generate-github-asciidoc-diagrams` | Render PlantUML diagrams from AsciiDoc sources. |
| `update-source-code-license` | Update Apache 2.0 license headers across all source files. |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Parent POM: version management (`${revision}` = 1.1.0), dependency management, plugin configuration |
| `.mvn/jvm.config` | JVM flags for Maven: heap sizing (-Xms1024m -Xmx2048m), `--add-opens` for JDK 9+ module system |
| `.mvn/wrapper/maven-wrapper.properties` | Maven wrapper version configuration |
| `logback-test.xml` | Logback configuration for test execution |
| `.github/workflows/build.yml` | Primary CI pipeline: build, test, deploy, tag, release |
| `java-embedded-compiler-itest/src/test/resources/test-features.xml` | Karaf feature definitions for integration tests |

## Development Environment

**Required:**
- JDK 21 to build and test (Azul Zulu recommended): Karaf 4.5 and the JAX-RS 4 test dependency do not run on Java 11. The published bundles still target Java 11.
- Maven 3.9.4+ (or use the included `mvnw` wrapper)

**JVM flags** are automatically applied via `.mvn/jvm.config`:
- `-Xms1024m -Xmx2048m`
- `--add-opens java.base/java.lang=ALL-UNNAMED`
- `--add-opens java.base/java.util=ALL-UNNAMED`
- `--add-opens java.base/java.time=ALL-UNNAMED`

## Git Workflow

- **Main Branch:** `develop`
- **Stable Releases:** `master`
- **Versioning:** CI-friendly `${revision}` property (currently `1.1.0`). Non-release builds get a qualified version: `major.minor.qualifier.date_commitId_branchName`.
- **Branch naming:** `feature/JNG-xxx_summary`, `bugfix/JNG-xxx_summary`, `hotfix/JNG-xxx_summary`, `release/X.Y.Z`
- **Every commit must reference a JIRA ticket** in the format `JNG-xxx`
- **CI/CD:** GitHub Actions on `judong` runner with JDK 21. Builds deploy to Judong Nexus; release branches also deploy to Maven Central.

## Important Notes

1. **Two compiler modes exist** — JDT (system javac) requires a full JDK to be present at runtime; ECJ works with just a JRE since it bundles its own compiler
2. **In-memory is the default** — When no `outputDirectory` is set on `CompilerContext`, compilation happens entirely in memory using `InMemoryJavaFileManager` with Guava caching
3. **OSGi service ranking** — `CompilerServiceImpl` selects the highest-ranked `CompilerFactory` unless `preferEclipseCompiler` is set, in which case it filters for the Eclipse implementation
4. **Java 1.8 compilation target in CompilerUtil** — The actual compilation target inside `CompilerUtil` is hardcoded to Java 1.8 (`-source 1.8 -target 1.8`), regardless of the JDK version used to run the build
5. **ECJ two-pass compilation** — `EclipseCompilerWrapper` performs a two-pass compilation: module-info files first, then remaining sources
6. **Test resources** — Integration test source files are in `java-embedded-compiler-itest/src/test/resources/compile1/` (valid) and `compile2/` (intentionally invalid for error testing)
7. **All modules are OSGi bundles** — Every module is packaged as an OSGi bundle via Felix maven-bundle-plugin, exporting `hu.blackbelt.java.embedded.compiler.*`
8. **Class name typo** — `EclipeCompilerFactory` (missing 's' in Eclipse) is the actual class name in the ECJ module; do not "fix" this without a coordinated rename

## Related Documentation

- [README.md](README.md) — Project overview with architecture diagrams
- [CONTRIBUTING.md](CONTRIBUTING.md) — Development setup and submission guidelines
- [.github/CIFLOW.md](.github/CIFLOW.md) — CI/CD pipeline and GitFlow branching details

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

Which files need a row: files in a directory that has an `AGENTS.md`. Files in the repository root need none, and files
in an existing directory without an `AGENTS.md` need none until it gets one; never add them to this file. A new source
directory gets its own `AGENTS.md`. Without the `kb_*` tools, search with `rg` and read the files directly.

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a deleted file that still
has a row, and in `src/` also a new file without a row, a new directory without an `AGENTS.md`, and a new row that
names a missing file. It does not ask for changes to `pom.xml` rows. With `--mode warn` in the workflow it only reports, with `--mode fail` it fails the pull request.
Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop` (`origin/master` in a repository
without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
