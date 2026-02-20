## ADDED Requirements

### Requirement: Simplified Metrics Pipeline
O sistema MUST armazenar métricas em formato time-series exclusivamente no Prometheus, dispensando o uso do QuestDB e do Telegraf.

#### Scenario: Centralizing metrics in Prometheus
- **WHEN** Grafana Alloy exports metrics via OTLP HTTP
- **THEN** Prometheus MUST receive and persist the metrics using its native OTLP receiver endpoint.

#### Scenario: Removal of redundant TSDBs
- **WHEN** the docker-compose stack is initialized
- **THEN** no QuestDB or Telegraf services or their associated ports (9009, 9201, 8812) MUST be provisioned.
