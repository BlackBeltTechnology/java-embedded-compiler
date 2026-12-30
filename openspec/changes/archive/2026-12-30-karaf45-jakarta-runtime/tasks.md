## Tasks for java-embedded-compiler

Part of feature: **karaf45-jakarta-runtime**

# java-embedded-compiler (rank 2)

Change `karaf45-jakarta-runtime`. Build and test on JDK 21.

- [x] Run `python openspec/changes/karaf45-jakarta-runtime/convert-jakarta.py <module>` from the superproject, in a commit of its own (design D2, D3). Script run; not committed, because the orchestrator makes the commits
- [x] Fix what is not mechanical: `Import-Package` ranges, SCR descriptors, library versions, changed APIs. Only the JAX-RS jar in the test resources of `-jdt` and `-ecj` needed it: replaced by `jakarta.ws.rs-api-4.0.0.jar`. The bundles import no converted package and the SCR descriptors are generated
- [x] Existing Pax Exam test passes on Karaf 4.5.1 (test-plan #TP-6)
- [x] Set `<revision>` in `pom.xml` from 1.1.0 to 2.0.0, keep a `-SNAPSHOT` suffix if there is one (design D5)
- [x] The module build passes, with the command from the agent prompt

