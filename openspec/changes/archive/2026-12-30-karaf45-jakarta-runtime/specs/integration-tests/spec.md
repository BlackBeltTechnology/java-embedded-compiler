## MODIFIED Requirements

### Requirement: OSGi container integration

The integration tests SHALL run inside a fully provisioned Apache Karaf 4.5.1 container with all compiler bundles deployed.

#### Scenario: CompilerService availability
- **GIVEN** the Karaf 4.5.1 container is started with all compiler bundles provisioned
- **WHEN** the test class is injected
- **THEN** `CompilerService` is available via `@Inject` and both JDT and ECJ factories are registered
