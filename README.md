# Stack de Telemetria com Grafana Alloy

Uma stack leve de observabilidade usando Docker Compose com Grafana Alloy como roteador central de sinais OTLP.

## Arquitetura

```mermaid
flowchart LR
  subgraph Apps[Aplicacoes]
    A1[SDKs OpenTelemetry<br/>OTLP gRPC/HTTP]
  end

  A1 -- OTLP 4317/4318 --> ALLOY[Grafana Alloy]

  ALLOY -- Metrics OTLP HTTP --> PROM[Prometheus]
  ALLOY -- Logs OTLP HTTP --> LOKI[Loki]
  ALLOY -- Traces OTLP HTTP --> TEMPO[Tempo]

  MEM[Memcached] -. cache .-> TEMPO

  GRAFANA[Grafana] --- consulta ---> PROM
  GRAFANA --- consulta ---> LOKI
  GRAFANA --- consulta ---> TEMPO

  VIS[Usuario] --- UI 3000 --- GRAFANA
```

### Topologia e Portas

| Porta | Uso |
|-------|-----|
| 3000 | UI Grafana |
| 3100 | API Loki |
| 3200 | API Tempo |
| 4317 | OTLP gRPC (entrada no Alloy) |
| 4318 | OTLP HTTP (entrada no Alloy) |
| 9090 | UI/API Prometheus (inclui OTLP receiver em `/api/v1/otlp`) |
| 9096 | gRPC interno Loki |
| 14317 | OTLP gRPC exposto pelo Tempo |
| 14318 | OTLP HTTP exposto pelo Tempo |

## Componentes

- `alloy`: recebe telemetria OTLP e roteia para Prometheus, Loki e Tempo.
- `prometheus`: armazenamento de métricas com retenção curta.
- `loki`: armazenamento de logs com TSDB local e retenção curta.
- `tempo`: armazenamento de traces com backend local e retenção curta.
- `memcached`: cache de suporte para o Tempo.
- `grafana`: visualização unificada de métricas, logs e traces.

## Pré-requisitos

- Docker e Docker Compose instalados
- Pelo menos 2GB de RAM disponível
- Pelo menos 1GB de espaço em disco

## Como usar

### 1. Iniciar a stack

```bash
cd /path/to/Telemetry
docker-compose up -d
docker-compose ps
```

### 2. Acessar serviços

| Serviço | URL |
|---------|-----|
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Loki | http://localhost:3100 |
| Tempo | http://localhost:3200 |
| OTLP gRPC (Alloy) | localhost:4317 |
| OTLP HTTP (Alloy) | localhost:4318 |

### 3. Enviar traces de teste via OTLP gRPC

```bash
grpcurl -plaintext -d '{
  "resourceSpans": [{
    "resource": {
      "attributes": [{
        "key": "service.name",
        "value": {"stringValue": "test-service"}
      }]
    },
    "scopeSpans": [{
      "spans": [{
        "traceId": "12345678901234567890123456789012",
        "spanId": "1234567890123456",
        "name": "test-span",
        "startTimeUnixNano": "1640995200000000000",
        "endTimeUnixNano": "1640995201000000000"
      }]
    }]
  }]
}' localhost:4317 opentelemetry.proto.collector.trace.v1.TraceService/Export
```

### 4. Parar a stack

```bash
docker-compose down
# CUIDADO: apaga dados persistidos
docker-compose down -v
```

## Configuracao

- `config/config.alloy`
  - Receiver OTLP gRPC/HTTP
  - Export para Loki (`http://loki:3100/otlp`)
  - Export para Prometheus (`http://prometheus:9090/api/v1/otlp`)
  - Export para Tempo (`http://tempo:4318`)
- `config/prometheus.yml`
  - Scrapes de infraestrutura
  - Retenção via flag no compose: `--storage.tsdb.retention.time=7d`
- `config/loki.yml`
  - TSDB local + compactor com retenção de 7 dias
- `config/tempo.yml`
  - Backend local + compactor com retenção de 168h (7 dias)

## Troubleshooting

```bash
# Logs gerais
docker-compose logs

# Logs por servico
docker-compose logs alloy
docker-compose logs prometheus
docker-compose logs loki
docker-compose logs tempo

# Estado dos containers
docker-compose ps
```

Problemas comuns:

1. Porta ocupada: ajuste o mapeamento no `docker-compose.yml`.
2. Traces não aparecem: verifique `docker-compose logs alloy` e `docker-compose logs tempo`.
3. Métricas não entram no Prometheus: confirme a flag `--web.enable-otlp-receiver` no serviço `prometheus`.
4. Logs não chegam no Loki: valide o endpoint `http://loki:3100/otlp` no `config/config.alloy`.

## Estrutura

```text
Telemetry/
├── docker-compose.yml
├── config/
│   ├── config.alloy
│   ├── prometheus.yml
│   ├── loki.yml
│   └── tempo.yml
└── README.md
```

## Notas

- Jaeger, QuestDB, Telegraf e OpenTelemetry Collector foram removidos desta stack.
- A stack é focada em desenvolvimento/testes com retenção curta de dados.
