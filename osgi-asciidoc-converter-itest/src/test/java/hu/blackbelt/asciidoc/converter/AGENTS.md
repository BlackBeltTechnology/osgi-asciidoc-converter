# AGENTS.md — `osgi-asciidoc-converter-itest/src/test/java/hu/blackbelt/asciidoc/converter`

Pax Exam integration tests of the AsciiDoc converter in Karaf.

| File | Purpose |
| --- | --- |
| `AsciidocConverterITest.java` | Pax Exam `PerClass` test that installs the `asciidoc-converter` feature. `testPdf` copies `/theme.yaml` to `custom-theme.yml` and writes `Test.pdf` to the working directory; it asserts only `true`. `testAsciidoc` is empty and asserts only `true`. `@Rule ExpectedException thrown` is unused. `copy` does not close its streams. |
| `KarafFeatureProvider.java` | Near-copy of the mapper helper with the same public methods, including `sleepOrTimeout`. Its `configureVmOptions` omits `lib/endorsed/*`. Header names the Asciidoc ITest. |
