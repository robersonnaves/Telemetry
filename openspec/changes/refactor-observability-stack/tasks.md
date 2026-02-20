## 1. Preparation

- [x] 1.1 Criar a estrutura inicial de configuração (`config/config.alloy`) para o Grafana Alloy com base na referência.
- [x] 1.2 Remover configurações antigas e não utilizadas (`config/otel-collector.yaml`).

## 2. Docker Compose Modifications

- [x] 2.1 Remover os serviços `otel-collector`, `jaeger`, `questdb` e `telegraf` do `docker-compose.yml`.
- [x] 2.2 Adicionar o serviço `alloy` substituindo o otel-collector, mapeando as portas OTLP e volumes necessários.
- [x] 2.3 Atualizar a configuração do `prometheus` para incluir a flag `--web.enable-otlp-receiver`.
- [x] 2.4 Modificar o serviço `tempo` para depender de um container iterativo `init` (chown) e do novo serviço `memcached`, ambos adicionados ao docker-compose conforme a arquitetura de referência.
- [x] 2.5 Atualizar mapeamentos de volume e redes se necessário.

## 3. Data Retention Configuration

- [x] 3.1 Adicionar/Configurar a política de retenção (ex: 7d) no ficheiro de configuração do `prometheus` (`config/prometheus.yml`).
- [x] 3.2 Adicionar/Configurar a política de retenção e habilitar block storage local no ficheiro do `loki` (`config/loki.yml` ou `loki-config.yaml`).
- [x] 3.3 Adicionar/Configurar a política de retenção no ficheiro do `tempo` (`config/tempo.yaml`).

## 4. Grafana Alloy Configuration

- [x] 4.1 Configurar o bloco `otelcol.receiver.otlp` no `config.alloy` para ouvir OTLP gRPC e HTTP.
- [x] 4.2 Configurar o bloco `otelcol.exporter.otlphttp "logs"` apontando para o Loki (`http://loki:3100/otlp`).
- [x] 4.3 Configurar o bloco `otelcol.exporter.otlphttp "metrics"` apontando para o Prometheus (`http://prometheus:9090/api/v1/otlp`).
- [x] 4.4 Configurar o bloco `otelcol.exporter.otlphttp "traces"` apontando para o Tempo (`http://tempo:4318` ou a porta adotada).
- [x] 4.5 Vincular receivers aos exporters no bloco `output`.

## 5. Documentation Updates

- [x] 5.1 Atualizar o diagrama Mermaid no `README.md` refletindo a nova topologia com Alloy, Tempo e Memcached (sem Jaeger/QuestDB/Telegraf/OtelCol).
- [x] 5.2 Atualizar portas e explicações de arquitetura no `README.md`.

## 6. Verification

- [x] 6.1 Subir a stack inteira com `docker-compose up -d`.
- [x] 6.2 Enviar métricas/traces de teste (ex: grpcurl) e certificar que fluem via Alloy para Prometheus, Loki e Tempo de forma correta.
