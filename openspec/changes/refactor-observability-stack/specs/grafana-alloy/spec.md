## ADDED Requirements

### Requirement: Alloy as Central Telemetry Collector
O sistema MUST utilizar o Grafana Alloy como agente para receber e retransmitir todo o tráfego de telemetria da stack.

#### Scenario: Receiving OTLP traces, metrics, and logs
- **WHEN** an application sends telemetry data via OTLP (gRPC porta 4317 ou HTTP porta 4318)
- **THEN** the Grafana Alloy process MUST successfully ingest this data for processing.

#### Scenario: Exporting telemetry to backend destinations
- **WHEN** telemetry signals are processed
- **THEN** Grafana Alloy MUST route traces to Grafana Tempo, metrics to Prometheus, and logs to Loki using `otlphttp` exporters.
