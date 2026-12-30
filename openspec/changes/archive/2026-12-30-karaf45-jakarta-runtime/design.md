## Context

Part of feature: **karaf45-jakarta-runtime**

## Upstream Changes

## Upstream Module Changes

### karaf-features


**Files changed:** 20

- `AGENTS.md`

- `karaf-features-apache-arrow/pom.xml`

- `.../src/main/feature/feature.xml`

- `karaf-features-common/pom.xml`

- `karaf-features-common/src/main/feature/feature.xml`

- `karaf-features-eclipse-emf/pom.xml`

- `karaf-features-google/pom.xml`

- `karaf-features-google/src/main/feature/feature.xml`

- `karaf-features-jackson/pom.xml`

- `.../src/main/feature/feature.xml`

- `karaf-features-jasperreports/pom.xml`

- `karaf-features-jxls/pom.xml`

- `.../src/main/feature/feature.xml`

- `karaf-features-xdocreport/pom.xml`

- `.../src/main/feature/feature.xml`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`


### mapper


**Files changed:** 10

- `AGENTS.md`

- `README.md`

- `.../blackbelt/mapper/itest/CoercerServiceTest.java`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../karaf45-jakarta-runtime/specs/features/spec.md`

- `.../specs/mapper-itest/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`


### openapi-generator-cxf-jaxrs-client-osgi-ds

**API Surface:**

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public class JakartaOutputTest`

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public static final TemporaryFolder OUTPUT = new TemporaryFolder()`

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public static void generate()`

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public void generatedFilesDoNotUseOldApis()`

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public void generatedCodeUsesJakarta()`

- `src/test/java/hu/blackbelt/openapi/JakartaOutputTest.java: public void generatedPomTargetsCxf4()`


**Files changed:** 17

- `AGENTS.md`

- `README.md`

- `llms.txt`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../karaf45-jakarta-runtime/specs/codegen/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`

- `.../codegen/JavaCXFClientOsgiDsCodegen.java`

- `.../resources/JavaJaxRS/cxf/osgi/ds/api.mustache`

- `.../JavaJaxRS/cxf/osgi/ds/api_test.mustache`

- `.../resources/JavaJaxRS/cxf/osgi/ds/model.mustache`

- `.../cxf/osgi/ds/modelServiceActivator.mustache`

- `.../resources/JavaJaxRS/cxf/osgi/ds/pojo.mustache`

- `.../resources/JavaJaxRS/cxf/osgi/ds/pom.mustache`

- `.../hu/blackbelt/openapi/JakartaOutputTest.java`


### osgi-asciidoc-converter


**Files changed:** 8

- `AGENTS.md`

- `llms.txt`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../karaf45-jakarta-runtime/specs/itest/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`


### osgi-configuration-mapper

**API Surface:**

- `src/test/java/hu/blackbelt/configuration/mapper/DefaultTemplatedConfigSetTest.java: public void init() throws IOException, InvalidSyntaxException, InterruptedException`


**Files changed:** 12

- `AGENTS.md`

- `CONTRIBUTING.md`

- `README.md`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../specs/configuration-mapper/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`

- `src/main/bindings/SkipElementProperties.xjc`

- `.../OsgiTemplatedConfigurationSetHandler.java`

- `.../mapper/DefaultTemplatedConfigSetTest.java`


### cxf-jaxrs-application-manager

**API Surface:**

- `src/main/java/hu/blackbelt/jaxrs/CxfServerManager.java: public void startApplication(final Long applicationId, final Application application, final Bundle registeringBundle, final List<Object> providers)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: public class BundleDelegatingClassLoader extends ClassLoader`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/BundleDelegatingClassLoader.java: public Bundle getBundle()`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: public void bundleChanged(BundleEvent event)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: public Object load(ClassLoader cl, Bus b)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CXFExtensionBundleListener.java: public Extension cloneNoObject()`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CxfOsgiActivator.java: public class CxfOsgiActivator implements BundleActivator`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CxfOsgiActivator.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CxfOsgiActivator.java: public void start(BundleContext context)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CxfOsgiActivator.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/CxfOsgiActivator.java: public void stop(BundleContext context)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: public void removedService(ServiceReference<HttpService> reference, HttpService service)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: public void modifiedService(ServiceReference<HttpService> reference, HttpService service)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/HttpServiceTrackerCust.java: public HttpService addingService(ServiceReference<HttpService> reference)`

- `src/main/java/hu/blackbelt/jaxrs/osgi/ServletExporter.java: @Override`

- `src/main/java/hu/blackbelt/jaxrs/osgi/ServletExporter.java: public void updated(Dictionary properties) throws ConfigurationException`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public class CxfServerManagerTest`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public void setUp() throws Exception`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: @Override`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public Bus getBus()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public void tearDown()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public void usesBundleThatRegisteredTheApplication()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public void usesBundleOfApplicationClassWhenServiceIsAlreadyUnregistered()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public void keepsBundleOnRestart()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: @Override`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: @Override`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public Map<String, Object> getProperties()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public String get()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: @Override`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: public Bundle getBundle()`

- `src/test/java/hu/blackbelt/jaxrs/CxfServerManagerTest.java: @Override`


**Files changed:** 27

- `AGENTS.md`

- `CHANGELOG.md`

- `README.md`

- `examples/echo/Echo.java`

- `llms.txt`

- `.../changes/karaf45-jakarta-runtime/.openspec.yaml`

- `openspec/changes/karaf45-jakarta-runtime/design.md`

- `.../changes/karaf45-jakarta-runtime/proposal.md`

- `.../specs/application-management/spec.md`

- `.../specs/cxf-server/spec.md`

- `.../specs/providers/spec.md`

- `openspec/changes/karaf45-jakarta-runtime/tasks.md`

- `pom.xml`

- `.../hu/blackbelt/jaxrs/ApplicationManager.java`

- `.../java/hu/blackbelt/jaxrs/ApplicationStore.java`

- `.../java/hu/blackbelt/jaxrs/CxfServerManager.java`

- `.../java/hu/blackbelt/jaxrs/ServerManager.java`

- `.../hu/blackbelt/jaxrs/SharedProviderStore.java`

- `.../jaxrs/application/BasicApplication.java`

- `.../jaxrs/osgi/BundleDelegatingClassLoader.java`



## Module: java-embedded-compiler

### Module Architecture (from AGENTS.md)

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
| `java-embedded-compiler-itest/` | Test | Karaf 4.4.7 + Pax Exam 4.13.5 integration tests. Tests all compilation modes: file-to-directory, file-to-memory, string-to-memory, compile-as-class, and error handling — for both JDT and ECJ compilers. |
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
- Java 11 JDK (Azul Zulu recommended)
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


## Design

## Context

The largest and riskiest step of the Java 25 work. It is done on Java 21, so that it can be released and used on its own.

## Goals / Non-Goals

**Goals:** the same application behaviour on Karaf 4.5, proven by the same tests.
**Non-Goals:** supporting `javax` and `jakarta` applications in one container.

## Decisions

**D1 One coordinated branch.** All modules move on one feature branch in rank order. Merging half of it would leave `develop` without a working platform. Pull requests merge upstream first, in one session.

**D2 Mechanical conversion first.** One commit per module contains only the scripted package change. Manual fixes follow in separate commits, so that reviewers can skip the first one. The script is `convert-jakarta.py`. Run on all 39 modules on 2026-12-30 it left two places for a manual change, and a second run changed nothing. It also removes the CXF features from `test-features.xml`: the tests of the model modules install them without need, and do not start on Karaf 4.5 with them.

**D3 Convert three APIs only.** `javax.ws.rs`, `javax.servlet` and `javax.xml.bind` become `jakarta`. The trial ran with everything else on `javax`: `annotation`, `inject`, `mail`, `json`, `validation`, `transaction`. OSGi `Import-Package` ranges, SCR descriptors, `feature.xml` files, templates (`*.hbs`) and string literals are converted too.

**D4 Old JAXB for libraries.** A library that needs `javax.xml.bind` gets it from the ServiceMix bundles, as in the trial. docx4j is the known open case (finding F13).

**D5 No maintenance of the old line.** Decided by Robert Csakany on 2026-12-30: no support for the old Karaf, so there are no maintenance branches. Published `javax` releases stay available, but get no fixes. Because of that, `develop` must stay releasable until all pull requests are ready: they are merged together, and the last release before the merge is named in the migration guide. The 18 modules whose published result changes get the next major version. The 20 script-only modules and `judo-meta-jsl` change only their tests and keep their version, because a new major version of a model would force everything that uses it to be rebuilt.

**D6 JNG-6488 step 3 comes first.** Guice 6 and Guava 33 change the same Karaf features. JNG-6488 is done.

**D7 One variant.** Only the Jakarta variant is published, no `javax` twin per release. `guice-cxf` and `guice-jetty` move to CXF 4 and Jetty 12 together with the rest, coordinated with `standalone-guice-runtime`, which is developed at the same time.

**D9 What the script alone is enough for.** Tried on JDK 21 with the published versions of the other modules: 20 modules build and pass their tests after the script. In 17 of them the log confirms Karaf 4.5.1. `judo-meta-query` and `mapper` pass, but keep no Karaf log. `judo-rdbms-schema` has no test in Karaf. `osgi-email`, `judo-tatami` and `judo-meta-jsl` need more, see their module tasks.

**D10 CXF features belong to `karaf-features`.** All other feature files for third-party libraries are there. The repository is `mvn:hu.blackbelt.karaf.features/apache-cxf-features/${karaf-features-version}/xml/features`; it replaces `mvn:org.apache.cxf.karaf/apache-cxf/...` and needs `jackson-features` next to it. The feature names stay the same, but only the ones JUDO uses exist.

**D8 Known start problem.** Starts of Northwind sometimes stall, also on Karaf 4.4 (JNG-6526). A stalled start is repeated and counted, not treated as a failure of this change.

## Risks / Trade-offs

- Spring stays on 5.3, which gets no free updates any more. Spring 6 needs Jakarta transactions, but Pax TransX is still `javax`.
- PostgreSQL, the reference projects, frontends and performance were not part of the trial.
- Missing `Import-Package` changes only show at runtime. Integration tests must start every feature, not only compile.
- 39 modules on one branch drift from `develop`. The branch should be short-lived.

## Batch run

JDK 21. Expect stops: this change is not mechanical everywhere.

