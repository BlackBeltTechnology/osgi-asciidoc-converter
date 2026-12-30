## MODIFIED Requirements

### Requirement: Asciidoctor service SHALL be injectable in the test container
The PAX Exam test SHALL successfully inject the `org.asciidoctor.Asciidoctor` service after the `asciidoc-converter` Karaf feature is deployed.

#### Scenario: Service injection
- **GIVEN** a Karaf 4.5.1 container provisioned with the `asciidoc-converter` feature
- **WHEN** the `AsciidocConverterITest` class is instantiated by PAX Exam
- **THEN** the `@Inject Asciidoctor asciidoctor` field SHALL be non-null within the 30-second service timeout
