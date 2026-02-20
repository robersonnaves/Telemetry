## ADDED Requirements

### Requirement: Enforce Low Data Retention
O sistema MUST ser configurado com políticas restritas de retenção (ex: 7 dias no máximo) para descartar dados antigos e evitar consumo indefinido de disco em ambientes de teste/desenvolvimento.

#### Scenario: Prometheus retention logic
- **WHEN** Prometheus stores metrics
- **THEN** it MUST automatically delete data older than the configured retention threshold.

#### Scenario: Loki retention logic
- **WHEN** Loki ingests logs
- **THEN** it MUST apply a retention policy via local config to delete logs older than the threshold.

#### Scenario: Tempo retention logic
- **WHEN** Tempo stores traces
- **THEN** it MUST discard trace blocks that exceed the configured retention limit.
