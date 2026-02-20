## Why

A atual stack de observabilidade possui componentes redundantes (Jaeger e Tempo competindo por traces) e complexidade desnecessária para um cenário de baixa retenção de dados (QuestDB e Telegraf). A substituição do OpenTelemetry Collector pelo Grafana Alloy alinhará a stack com as ferramentas mais eficientes e recentes do ecossistema Grafana. Além disso, a remoção de serviços dispensáveis reduzirá substancialmente o consumo de recursos (memória e CPU) e simplificará a manutenção. A introdução de políticas claras de retenção de dados garantirá que a stack permaneça leve, eficiente e focada em observabilidade operacional de curto prazo.

## What Changes

- **Substituição**: Trocar o OpenTelemetry Collector pelo Grafana Alloy como agente central de telemetria.
- **Remoção [BREAKING]**: Remover o Jaeger All-in-One, mantendo exclusivamente o Grafana Tempo para tracing distribuído.
- **Remoção [BREAKING]**: Remover QuestDB e Telegraf, serviços desnecessários para uma stack de observabilidade de baixa retenção focada no ecossistema primário (Prometheus/Loki/Tempo).
- **Adição**: Implementar configurações explícitas e consistentes de baixa retenção de dados (ex: 7 dias) no Prometheus, Loki e Tempo.

## Capabilities

### New Capabilities
- `grafana-alloy`: Integração do Grafana Alloy em substituição ao OpenTelemetry Collector para coleta, processamento e roteamento de sinais de telemetria (traces, logs, metrics).
- `distributed-tracing`: Consolidação do Grafana Tempo como a única solução de tracing distribuído da stack.
- `lightweight-metrics`: Simplificação da persistência de métricas baseada exclusivamente em Prometheus, eliminando QuestDB e Telegraf.
- `data-retention`: Políticas configuráveis e unificadas de baixa retenção de dados (arquivos de longo prazo desativados ou limitados).

### Modified Capabilities
*(Nenhuma - esta é uma refatoração da stack inteira sem capabilities prévias documentadas no OpenSpec)*

## Impact

- **Infraestrutura**: O `docker-compose.yml` será refatorado, reduzindo a pegada estrutural (menos containers e dependências conectadas).
- **Configurações**: 
  - Exclusão do `config/otel-collector.yaml`.
  - Inclusão do `config/config.alloy`.
  - Ajustes nos arquivos `prometheus.yml`, `loki.yml` e a criação/ajuste do `tempo.yml` para comportar a política de retenção.
- **Portas**: Portas associadas ao Jaeger (16686) e QuestDB/Telegraf (9009, 9000, 8812, 9201) deixarão de ser expostas ou utilizadas.
- **Documentação**: O diagrama Mermaid e a documentação no `README.md` serão amplamente afetados e reescritos para a nova arquitetura centralizada com Alloy.
