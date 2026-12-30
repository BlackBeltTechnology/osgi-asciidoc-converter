## Context

Part of feature: **karaf45-jakarta-runtime**

## Module: osgi-asciidoc-converter

### Module Architecture (from AGENTS.md)

# OSGi AsciiDoc Converter - Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/osgi-asciidoc-converter
**License:** Apache License 2.0
**Java Version:** 21
**Build System:** Maven 3.9.4+ with Maven Wrapper (`mvnw`)

1. Wraps [AsciidoctorJ](https://github.com/asciidoctor/asciidoctorj) as an OSGi service, enabling AsciiDoc document conversion within Apache Karaf containers
2. Supports multiple output backends: PDF (with custom themes), EPUB3, HTML, and diagram rendering (PlantUML, Ditaa)
3. Uses JRuby's `OSGiScriptingContainer` for classloader-isolated Ruby runtime within the OSGi framework
4. Registers `org.asciidoctor.Asciidoctor` as an OSGi service via Declarative Services, making it injectable by any bundle
5. Packages everything as a Karaf feature for one-command deployment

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
osgi-asciidoc-converter/
├── pom.xml                                    # Parent POM (aggregator + common config)
├── osgi-asciidoc-converter-api/               # Service interface (OSGi bundle)
├── osgi-asciidoc-converter-impl/              # AsciidoctorJ integration (OSGi bundle)
├── osgi-asciidoc-converter-karaf-features/    # Karaf feature descriptor
├── osgi-asciidoc-converter-itest/             # Integration tests (PAX Exam + Karaf)
├── .github/                                   # CI/CD workflows, labels, dependabot
├── .mvn/                                      # Maven wrapper + JVM config
├── openspec/                                  # Change management specs
├── logback-test.xml                           # Test logging configuration
└── LICENSE.txt                                # Apache 2.0
```

## Core Modules

### Service Layer

| Module | Type | Purpose |
|--------|------|---------|
| `osgi-asciidoc-converter-api/` | OSGi Bundle | Defines the `AsciidocConverterService` marker interface — the contract other bundles depend on |
| `osgi-asciidoc-converter-impl/` | OSGi Bundle | `AsciidoctorServiceActivator` creates an `Asciidoctor` instance via JRuby and registers it in the OSGi service registry. Embeds all AsciidoctorJ dependencies (PDF, diagrams, EPUB3) inline in the bundle JAR |

### Packaging & Testing

| Module | Type | Purpose |
|--------|------|---------|
| `osgi-asciidoc-converter-karaf-features/` | Karaf Feature | Generates `feature.xml` descriptor that bundles `scr` (prerequisite), `jruby-complete`, API, and impl for Karaf deployment |
| `osgi-asciidoc-converter-itest/` | JAR (test) | PAX Exam integration tests that spin up a real Karaf 4.4.7 container, deploy the feature, inject the `Asciidoctor` service, and verify PDF generation with custom themes |

## Technology Stack

### Core Technologies
- **AsciidoctorJ 2.5.2** — Java binding for Asciidoctor (Ruby-based document converter)
- **JRuby 9.2.19.0** — Ruby runtime for JVM; uses `OSGiScriptingContainer` for classloader isolation
- **OSGi R6** — Component model (`org.osgi.core`, `osgi.cmpn`, `org.osgi.annotation` all at 6.0.0)
- **Apache Karaf 4.4.7** — OSGi container runtime with feature-based deployment
- **Apache Felix maven-bundle-plugin 6.0.0** — Generates OSGi bundle manifests
- **Lombok 1.18.48** — `@Slf4j` and boilerplate reduction

### Build & Quality
- **Maven 3.9.4+** with wrapper (`./mvnw`); JVM configured with 2GB heap in `.mvn/jvm.config`
- **JUnit 5** (Jupiter 5.6.2) for unit tests, **JUnit 4** with **PAX Exam 4.13.5** for integration tests
- **Mockito 5.25.0** and **Hamcrest 2.1** for test assertions
- **JaCoCo 0.8.16** for code coverage (Sonar integration)
- **Flatten Maven Plugin 1.2.7** for CI-friendly `${revision}` versioning

## Build Commands

```bash
# Full build with all tests
./mvnw clean install

# Build without integration tests (faster iteration)
./mvnw clean install -pl !osgi-asciidoc-converter-itest

# Unit tests only
./mvnw clean test

# Integration tests only (requires prior install of other modules)
./mvnw clean verify -pl osgi-asciidoc-converter-itest

# Skip all tests
./mvnw clean install -DskipTests

# Custom version
./mvnw clean install -Drevision=1.2.0-SNAPSHOT
```

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `modules` | Activates all 4 submodules (default unless `-DskipModules=true`) |
| `sign-artifacts` | Signs artifacts with `simplify4u sign-maven-plugin` |
| `release-judong` | Deploys to Judo Nexus repository (`nexus.judo.technology`) |
| `release-central` | Deploys to Maven Central via OSS Sonatype |
| `generate-github-asciidoc-diagrams` | Generates PNG diagrams from AsciiDoc sources in `.github/` |
| `update-source-code-license` | Updates Apache v2 license headers on all source files |
| `verify-feature` | Validates Karaf feature descriptor (default in karaf-features module) |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Parent POM — dependency versions, plugin management, profiles |
| `.mvn/jvm.config` | JVM heap settings for Maven (`-Xms1024m -Xmx2048m`) |
| `.mvn/extensions.xml` | Maven extensions (wagon, buildtime, profile-activator) |
| `logback-test.xml` | Logback configuration for test execution |
| `osgi-asciidoc-converter-karaf-features/src/main/feature/feature.xml` | Karaf feature descriptor template (filtered with Maven properties) |
| `osgi-asciidoc-converter-itest/src/test/resources/etc/` | Karaf test container configs (logging, Maven URL) |
| `.github/workflows/build.yml` | Main CI/CD pipeline (build, deploy, tag, release) |

## Development Environment

**Required:**
- Java 21 JDK
- Maven 3.9.4+ (or use the included `./mvnw` wrapper)
- Network access to Maven Central and Judo Nexus for dependency resolution

**Architecture awareness:**
- The impl bundle **embeds** all AsciidoctorJ JARs inline — changes to AsciidoctorJ dependencies require updating the `<Embed-Dependency>` and `<Export-Package>` configuration in the impl module's `pom.xml`
- Integration tests spawn a full Karaf container with dynamic port allocation — they require significant memory and time
- Java 21 module system flags (`--add-reads`, `--add-exports`, `--add-opens`) are configured in the itest POM for PAX Exam compatibility

## Git Workflow

- **Main Branch:** `develop`
- **Versioning:** `1.1.0-SNAPSHOT` using `${revision}` property with flatten-maven-plugin
- **Branch naming:** `feature/JNG-NUMBER_summary`, `bugfix/JNG-NUMBER_summary`, `release/X.Y.Z`
- **Commit rule:** Every commit must reference a JIRA ticket (`JNG-xxx`)
- **CI:** GitHub Actions on `judong` runner — builds, deploys to Nexus, creates tags and releases

## Important Notes

1. The `AsciidocConverterService` interface in the API module is currently an **empty marker interface** — the actual service registered is `org.asciidoctor.Asciidoctor`
2. The impl bundle uses `@Component(immediate = true)` — the Asciidoctor service activates as soon as the bundle starts, without waiting for consumer demand
3. JRuby's `OSGiScriptingContainer` must be properly terminated on deactivation to avoid resource leaks — the activator handles this in `@Deactivate`
4. All AsciidoctorJ sub-libraries are **inlined** into the impl bundle JAR (not separate bundles), so the bundle is large but self-contained
5. The Karaf feature requires the `scr` feature as a prerequisite — without Service Component Runtime, the `@Component` annotation won't be processed

## Related Documentation

- [CONTRIBUTING.md](CONTRIBUTING.md) — Development setup and submission guidelines
- [.github/CIFLOW.md](.github/CIFLOW.md) — Branching strategy, version numbering, and CI/CD workflow details
- [LICENSE.txt](LICENSE.txt) — Apache License 2.0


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

**D8 Known start problem.** Starts of Northwind sometimes stall, also on Karaf 4.4 (JNG-6526). A stalled start is repeated and counted, not treated as a failure of this change.

## Risks / Trade-offs

- Spring stays on 5.3, which gets no free updates any more. Spring 6 needs Jakarta transactions, but Pax TransX is still `javax`.
- PostgreSQL, the reference projects, frontends and performance were not part of the trial.
- Missing `Import-Package` changes only show at runtime. Integration tests must start every feature, not only compile.
- 39 modules on one branch drift from `develop`. The branch should be short-lived.

## Batch run

JDK 21. Expect stops: this change is not mechanical everywhere.

