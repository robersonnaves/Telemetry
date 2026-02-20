## ADDED Requirements

### Requirement: Consolidate Tracing to Grafana Tempo
O sistema MUST armazenar e servir traces distribuídos exclusivamente através do Grafana Tempo, sem a presença do Jaeger.

#### Scenario: Discarding Jaeger redundancy
- **WHEN** the docker-compose stack is initialized
- **THEN** no Jaeger services or ports (such as 16686) MUST be provisioned or exposed.

#### Scenario: Tempo processing traces
- **WHEN** Grafana Alloy exports traces via OTLP
- **THEN** Grafana Tempo MUST receive and store the traces locally.
