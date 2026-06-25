# boletimnotasapi

**Stack:** PHP 8.3, Yii 2.0, PostgreSQL, Docker, Kubernetes, Prometheus, Grafana  
**Propósito:** API JSON para emissão de boletins/notas escolares  
**Repositório:** `boletimnotasapi`

---

## Arquitetura Geral

```
┌──────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Nginx       │────▶│  PHP-FPM (Yii2)  │────▶│  PostgreSQL     │
│  (port 80)   │     │  JSON-only API   │     │  (app: db)      │
└──────────────┘     └──────────────────┘     └─────────────────┘
                            │
                            ▼
                     ┌──────────────────┐
                     │  dbLogin         │
                     │  (read-only)     │
                     │  alunos table    │
                     └──────────────────┘
```

### Padrões

| Padrão | Implementação |
|--------|---------------|
| **JSON-only API** | `ApplicationController::__construct` força `Yii::$app->response->format = FORMAT_JSON` |
| **ActiveRecord + DTO** | `models/AR/` (DB models), `models/WS/` (data transfer objects) |
| **Service Layer** | `services/` dividido por domínio (Auth, Metrics, Image, Blob) |
| **DI via container** | `config/di.php` — bindings para `IAzureService` → `AzureBlobService`, `IGeradorImagem` → `GeradorImagemHighchartsService` |
| **Singleton Metrics** | `MetricsService` singleton manual (não gerenciado pelo DI) para persistir via APCu |
| **Bootstrap Interface** | `MetricsCollector` hookeia `BEFORE_REQUEST` / `AFTER_REQUEST` do Yii2 |
| **Base Controller** | `ApplicationController` define JSON response + trata CORS OPTIONS |

### Banco de Dados

- **`db`** (principal): tabelas `nota`, `bloqueio`, `cienciaBoletim`, `configuracao`
- **`dbLogin`** (read-only externa): tabela `alunos` via `app\models\AR\Aluno`

### Endpoints

| Método | Path | Controller |
|--------|------|-----------|
| GET | `nota?ano=&ra=` | `nota/nota` |
| GET | `nota-pdf?ano=&ra=&etapa=` | `nota/nota-pdf` |
| GET | `nota-pdf-matricula?ano=&matricula=&etapa=` | `nota/nota-pdf-matricula` |
| GET | `ciencia-boletim?ra=&ano=&etapa=` | `ciencia-boletim/ciencia-boletim` |
| GET | `ciencia-visualizacao?ra=&ano=&etapa=` | `ciencia-boletim/verifica-ciencia-visualizacao` |
| GET | `ciencia-liberacao?ra=&ano=&etapa=` | `ciencia-boletim/verifica-ciencia-liberacao` |
| GET | `checa-bloqueio?ra=` | `bloqueio/checa-bloqueio` |
| POST | `salvar-ciencia-visualizacao` | `ciencia-boletim/salvar-ciencia-visualizacao` |
| POST | `salvar-ciencia-liberacao` | `ciencia-boletim/salvar-ciencia-liberacao` |
| GET | `gerar/individual?ra=&ano=&hash=` | `gerador-html/individual` |
| GET | `gerar/lote?hash=` | `gerador-html/lote` |
| GET | `metrics` | `metrics/index` |

---

## Observabilidade

A stack de observabilidade é **multi-camada**: Prometheus + Grafana + Health Checks + Kubernetes Probes.

### 1. Métricas (Prometheus)

**Biblioteca:** `promphp/prometheus_client_php` ^2.10  
**Storage:** APCu (produção, 32MB shm) com fallback InMemory (dev)

#### Métricas Coletadas

| Métrica | Tipo | Labels | Descrição |
|---------|------|--------|-----------|
| `http_requests_total` | Counter | `method`, `route`, `status` | Total de requisições HTTP |
| `http_request_duration_seconds` | Histogram | `method`, `route` | Duração (buckets: 0.01–10s) |

#### Fluxo

```
Request HTTP
    │
    ▼
MetricsCollector::beforeRequest()   → registra startTime
    │
    ▼
Yii2 processa a rota
    │
    ▼
MetricsCollector::afterRequest()    → extrai route, method, status
    │                                   → chama MetricsService::recordRequest(duration, method, route, status)
    ▼
MetricsService (Singleton)
    │
    ├── APCng Adapter (produção)
    └── InMemory Adapter (dev)
```

#### Endpoint `/metrics`

- `controllers/MetricsController.php` → `GET /metrics`
- **Restrição de IP:** Apenas RFC 1918 (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16)
- **Output:** Prometheus text format (`Content-Type: text/plain; version=0.0.4`)
- **Segurança em 3 camadas:**
  1. **Istio:** VirtualService bloqueia `/metrics` com 403 no mesh
  2. **Aplicação:** `MetricsController::beforeAction()` valida IP privado
  3. **Prometheus Operator:** Scrape via ServiceMonitor dentro do cluster (bypassa Istio)

#### ServiceMonitor (K8s)

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
spec:
  selector:
    matchLabels:
      app: api-boletim-notas
  endpoints:
    - port: web
      path: /metrics
      interval: 15s
      timeout: 10s
```

### 2. Health Check

**Arquivo:** `web/health.php` (standalone PHP — não passa pelo Yii2)  
**Endpoint:** `GET /health.php`

| Serviço | Verificação | Condição Saudável |
|---------|-----------|-------------------|
| `highcharts` | TCP `localhost:7801` + POST geração de chart | `data:image` na resposta |
| `php` | Existência | Sempre saudável |
| `nginx` | Existência | Sempre saudável |
| `database` | `require vendor/autoload.php` | Tenta carregar |

- **Response:** JSON com ISO 8601, status `healthy`/`unhealthy`
- **HTTP:** 200 (saudável) / 503 (não saudável)
- **Uso:** Diagnóstico manual e health checks do container

> [!NOTE] As Kubernetes probes no `deployment.yaml` apontam para `GET /` (Yii2 root), **não** para `/health.php`.

### 3. Kubernetes Probes

| Probe | Path | Delay Inicial | Período | Timeout | Limite |
|-------|------|-------------|---------|---------|--------|
| startupProbe | `GET /` | 10s | 10s | 5s | 18 (3 min) |
| readinessProbe | `GET /` | 45s | 15s | 5s | 3 |
| livenessProbe | `GET /` | 60s | 30s | 5s | 3 |

### 4. Grafana Dashboard

**Arquivo:** `.artifacts/grafana-dashboard.json`  
**UID:** `boletim-notas-obs`  
**Datasource:** Prometheus (template `DS_PROMETHEUS`)  
**Fuso:** `America/Sao_Paulo`  
**Refresh:** 30s

#### Painéis (9)

| # | Título | Tipo | PromQL |
|---|--------|------|--------|
| 1 | Requests/min | Stat | `sum(rate(http_requests_total[1m])) * 60` |
| 2 | Latencia Media | Stat | `sum(rate(http_request_duration_seconds_sum[5m])) / sum(rate(http_request_duration_seconds_count[5m]))` |
| 3 | p95 Latencia | Stat | `histogram_quantile(0.95, ...)` |
| 4 | p99 Latencia | Stat | `histogram_quantile(0.99, ...)` |
| 5 | Taxa de Erro (%) | Stat | `sum(rate(http_requests_total{status=~"4..|5.."}[5m])) / sum(rate(http_requests_total[5m])) * 100` |
| 6 | Request Rate por Rota | Time series | `sum by (route) (rate(http_requests_total[5m])) * 60` |
| 7 | Request Rate por Status | Time series | `sum by (status) (rate(http_requests_total[5m])) * 60` |
| 8 | Latencia por Rota (p50/p95/p99) | Time series | `histogram_quantile(0.50/0.95/0.99, ...)` |
| 9 | Erros 4xx/5xx por Rota | Time series | `sum by (route, status) (...)` |

### 5. APCu (Storage de Métricas)

- Instalado via `pecl install apcu` no Dockerfile
- Config: `apc.enabled=1`, `apc.shm_size=32M`
- Essencial para métricas persistentes entre requisições no PHP-FPM

### 6. Logging

- Yii2 `yii\log\FileTarget` → `runtime/logs/`
- Níveis: `error` e `warning` apenas
- Trace level: 3 (dev), 0 (produção)
- **Sem agregação externa** (sem ELK, Datadog, etc.)

### 7. Highcharts Export Server

- Porta: 7801
- Workers: 1, Work Limit: 3, Rate Limit: 5
- Puppeteer + Google Chrome (via `chrome-wrapper.sh`)
- Essencial para geração de charts PNG nos relatórios
- Monitorado ativamente pelo `/health.php`

---

## Diagrama de Fluxo da Observabilidade

```
                    ┌──────────────────────┐
                    │    Cliente HTTP      │
                    └─────────┬────────────┘
                              │
                    ┌─────────▼────────────┐
                    │  Nginx (porta 80)    │
                    └─────────┬────────────┘
                              │
              ┌───────────────┴──────────────────┐
              │                                   │
    ┌─────────▼────────────┐          ┌──────────▼───────────┐
    │  /metrics            │          │  Demais rotas       │
    │  MetricsController   │          │  Controllers Yii2   │
    │  IP-restricted       │          └──────────┬───────────┘
    └─────────┬────────────┘                     │
              │                        ┌─────────▼───────────┐
              │                        │ MetricsCollector    │
              │                        │ AFTER_REQUEST       │
              │                        │ recordRequest()     │
              │                        └─────────┬───────────┘
              │                                   │
              │                        ┌─────────▼───────────┐
              │                        │ MetricsService      │
              │                        │ (Singleton)         │
              │                        │ APCu / InMemory     │
              │                        └─────────┬───────────┘
              │                                   │
    ┌─────────▼────────────┐                      │
    │ MetricsService::     │◄─────────────────────┘
    │ render()             │
    │ formato Prometheus   │
    └─────────┬────────────┘
              │
    ┌─────────▼────────────┐
    │ Prometheus Operator  │
    │ ServiceMonitor       │
    │ scrape /metrics 15s  │
    └─────────┬────────────┘
              │
    ┌─────────▼────────────┐
    │ Grafana Dashboard    │
    │ boletim-notas-obs    │
    │ 9 painéis            │
    └──────────────────────┘
```

---

## Infraestrutura e Deploy

### Docker

- **Base:** `yiisoft/yii2-php:8.3-fpm-nginx`
- **Serviços no container:** PHP-FPM + Nginx + Highcharts Export Server
- **Entrypoint:** `entrypoint.sh` — inicia serviços sequencialmente, health check pós-startup
- **Portas:** 80 (web), 7801 (highcharts)

### Azure (ZIP Deploy — Legacy)

- Pipeline `azure-pipelines.yml`
- PHP 8.2, `composer install --optimize-autoloader`
- Deploy para `apiboletim` (Azure Web App Linux)

### Kubernetes (Container — Atual)

- Pipeline `.pipeline/azure-pipelines-1.yml`
- Docker build → `acrfbapps001.azurecr.io`
- Deploy para AKS `aks-fb-001`, namespaces `dev` / `prd`
- Manifests em `.artifacts/`:
  - `deployment.yaml` — recursos, probes, security context
  - `service.yaml` — ClusterIP (80 + 7801)
  - `hpa.yaml` — auto-scale baseado em CPU
  - `istio.yaml` — VirtualService + DestinationRule (bloqueia `/metrics`)
  - `monitoring/service-monitor.yaml` — Prometheus scrape

### CI/CD

- Disparo: `feature/*` → DEV, `master` → PRD
- Token replacement: `#{db.dsn}#` etc. substituídos no deploy
- Composer atualiza `prometheus_client_php` durante o build

---

## Observações Relevantes

1. **Sem structured logging** — logs em texto plano para `runtime/logs/`, sem aggregador externo
2. **Duas pipelines de deploy** — ZIP legado e K8s atual
3. **Segurança em camadas no /metrics** — Istio + aplicação + ServiceMonitor interno
4. **MetricsCollector ignora `/metrics`** — evita feedback loop e inflação de métricas
5. **Sem APM** — sem New Relic, Datadog APM ou OpenTelemetry tracing
6. **Health check independente do Yii2** — `web/health.php` é standalone, funcional mesmo com Yii2 quebrado
7. **Alta dependência do Highcharts** — health check falha se Export Server não responde
8. **APCu essencial** — sem ele, métricas resetam a cada requisição (fallback InMemory só para dev)
