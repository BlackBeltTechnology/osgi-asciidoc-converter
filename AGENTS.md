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
| `osgi-asciidoc-converter-itest/` | JAR (test) | PAX Exam integration tests that spin up a real Karaf 4.5.1 container, deploy the feature, inject the `Asciidoctor` service, and verify PDF generation with custom themes |

## Technology Stack

### Core Technologies
- **AsciidoctorJ 2.5.2** — Java binding for Asciidoctor (Ruby-based document converter)
- **JRuby 9.2.19.0** — Ruby runtime for JVM; uses `OSGiScriptingContainer` for classloader isolation
- **OSGi R6** — Component model (`org.osgi.core`, `osgi.cmpn`, `org.osgi.annotation` all at 6.0.0)
- **Apache Karaf 4.5.1** — OSGi container runtime with feature-based deployment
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
