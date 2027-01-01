# AGENTS.md — `osgi-asciidoc-converter-impl/src/main/java/hu/blackbelt/asciidoc/converter/impl`

OSGi implementation of the AsciiDoc converter: starts AsciidoctorJ and publishes it as a service.

| File | Purpose |
| --- | --- |
| `AsciidoctorServiceActivator.java` | DS `@Component(immediate = true)`. `activate` creates an `OSGiScriptingContainer` from the bundle and an `Asciidoctor` from its class loader, logs the version and registers `Asciidoctor` as a service. `deactivate` unregisters it and terminates the container; it has no exception handling. |
