## Tasks for osgi-asciidoc-converter

Part of feature: **karaf45-jakarta-runtime**

# osgi-asciidoc-converter (rank 1)

Change `karaf45-jakarta-runtime`. Build and test on JDK 21.

The script is enough here; the module passed its tests with it (design D9). Keep the other `javax` packages.

- [x] Run `python openspec/changes/karaf45-jakarta-runtime/convert-jakarta.py <module>` from the superproject, in a commit of its own (design D2, D3) — run; not committed, the orchestrator commits. It changed only `pom.xml` and `AGENTS.md` (Karaf version): the module uses none of the converted APIs. The manual `llms.txt` edit is separate from the script result
- [x] Existing Pax Exam test passes on Karaf 4.5.1 (test-plan #TP-6)
- [x] The module build passes, with the command from the agent prompt

