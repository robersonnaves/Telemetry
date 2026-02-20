## Context

A stack de observabilidade atual do projeto utiliza o OpenTelemetry Collector como gateway principal, que distribui traces para Jaeger e Tempo, métricas para Prometheus (e indiretamente QuestDB via Telegraf), e logs para Loki. Essa arquitetura é complexa para um cenário de baixa retenção e uso de desenvolvimento/testes, mantendo componentes redundantes.

Com base na arquitetura de referência ([renatogroffe/dotnet10-worker...](https://github.com/renatogroffe/dotnet10-worker-consumer-rabbitmq-exchange-fanout-otel-grafana)), propõe-se simplificar a stack centralizando a coleta no **Grafana Alloy** (sucessor do Grafana Agent e otimizado para o ecossistema Grafana) e consolidando o tracing no **Grafana Tempo**. QuestDB, Telegraf e Jaeger serão removidos, reduzindo o consumo de recursos.

## Goals / Non-Goals

**Goals:**
- Substituir completamente o OpenTelemetry Collector pelo Grafana Alloy.
- Configurar o Alloy para receber telemetria via OTLP (gRPC porta 4317, HTTP porta 4318) e exportar roteando adequadamente para Prometheus (métricas), Loki (logs) e Tempo (traces).
- Simplificar a topologia removendo serviços redundantes (Jaeger, QuestDB, Telegraf).
- Adicionar suporte a Memcached (opcional/recomendado para o Tempo) conforme a referência, garantindo estabilidade no processamento de traces.
- Estabelecer uma política clara de retenção de dados (ex: 7 dias ou menos) no Prometheus, Loki e Tempo.

**Non-Goals:**
- Alterar a instrumentação existente nas aplicações (Elas continuarão enviando OTLP puro).
- Adicionar componentes de persistência em longo prazo (como S3, GCS ou bancos relacionais pesados).
- Implementar alta disponibilidade (HA) nos componentes de monitoramento, visto que o foco é uma stack leve.

## Decisions

1. **Adoção do Grafana Alloy como Collector Principal**
   - *Rationale*: O Alloy possui forte integração natural com Loki, Prometheus e Tempo. O arquivo de configuração (HCL/Alloy syntax) permite criar pipelines claras de `otelcol.receiver` para `otelcol.exporter`.
   - *Alternative*: Continuar com OTEL Collector. Rejeitado pois o ecossistema 100% Grafana ganha em suporte e homogeneidade.

2. **Grafana Tempo com Memcached**
   - *Rationale*: A arquitetura de referência utiliza o `memcached` para acelerar consultas e processamento interno do Tempo, além de um container `init` (`chown`) para garantir permissões de volume no Docker. Iremos adotar esse padrão de provisionamento para evitar erros de I/O e melhorar a responsividade dos traces na UI do Grafana.
   - *Alternative*: Rodar o Tempo de forma puramente standalone sem cache. Reprovado devido a potenciais gargalos quando o volume de spans aumenta, e para manter fidelidade à arquitetura de referência.

3. **Endpoints de Exportação OTLP via Alloy**
   - *Rationale*: O Alloy fará o `otlphttp` export diretamente para os endpoints nativos dos serviços:
     - Métricas: `http://prometheus:9090/api/v1/otlp` (Prometheus com flag `--web.enable-otlp-receiver`)
     - Logs: `http://loki:3100/otlp`
     - Traces: `http://tempo:4318` ou `http://tempo:3200` (dependendo da porta configurada).
   - *Alternative*: Usar protocolos específicos em vez de OTLP HTTP. Rejeitado pois habilitar OTLP nos três destinos unifica o modelo de exportação dentro do Alloy.

4. **Retenção Restrita de Dados**
   - *Rationale*: Configurar via linha de comando ou arquivos YAML (como `prometheus.yml`, `loki-config.yaml` e `tempo.yaml`) limitações estritas de tamanho e tempo (ex: retenção de 2 a 7 dias max). O Loki e o Tempo usarão `local-config` e blocks locais, sem requerer object storage da AWS ou similar.

## Risks / Trade-offs

- **[Risk] Compatibilidade do PromQL/LogQL**: Nenhuma. O Grafana continuará a consultar as mesmas fontes.
- **[Risk] Configuração Inicial do Alloy curva de aprendizado**: A sintaxe HCL (`config.alloy`) difere do YAML do OTEL Collector. → *Mitigation*: O uso da arquitetura de referência simplifica a conversão, pois já dispomos de blocos `otelcol.receiver.otlp` e `otelcol.exporter.otlphttp` prontos e validados.
- **[Trade-off] Jaeger UI vs Grafana UI**: A UI nativa do Jaeger será perdida. → *Mitigation*: Todo o troubleshooting de traces passará a ser feito dentro da aba `Explore` do Grafana usando o datasource do Tempo, o que na verdade centraliza a experiência de operação.
