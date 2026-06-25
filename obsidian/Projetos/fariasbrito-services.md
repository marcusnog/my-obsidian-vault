# FariasBrito Services (FB.Services)

**Stack:** .NET Framework 4.8, ASP.NET Web API 2, OWIN/Katana, Entity Framework 6, Dapper, Unity 5, Application Insights, Prometheus  
**Propósito:** API JSON central para serviços internos Farias Brito (25 áreas de domínio)  
**Repositório:** `C:\Users\Marcus Nogueira\Documents\fariasbrito-services`

---

## Feature: Observabilidade com Prometheus

**Branch:** `feature/observabilidade`  
**Stack:** .NET Framework 4.8, OWIN/Katana, Prometheus (prometheus-net), Application Insights

### Padrão de Projeto

A arquitetura de observabilidade segue o padrão **Middleware + Singleton Metrics + Controller**:

1. **RequestMetricsMiddleware** (OWIN) — hookeia o pipeline OWIN para capturar start time, duração, method, route e status code de toda requisição
2. **MetricsController** — expõe `GET /metrics` em formato texto Prometheus (`text/plain; version=0.0.4`), restrito a IPs privados (RFC 1918 + localhost)
3. **HealthController** — expõe `GET /health`, `/health/live` (liveness) e `/health/ready` (readiness com DB check)

### Métricas Coletadas

| Métrica | Tipo | Labels | Descrição |
|---------|------|--------|-----------|
| `http_requests_total` | Counter | `method`, `route`, `status` | Total de requisições HTTP |
| `http_request_duration_seconds` | Histogram | `method`, `route` | Duração (buckets: 0.01–10s) |

### Endpoints

| Método | Path | Descrição |
|--------|------|-----------|
| GET | `/health` | Health check simples (status + timestamp) |
| GET | `/health/live` | Liveness probe (K8s) |
| GET | `/health/ready` | Readiness probe (inclui verificação de banco SQL Server) |
| GET | `/metrics` | Métricas Prometheus (IP-restrito) |

### Segurança

- `/metrics` valida IP do cliente contra ranges privados (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, localhost)
- Rota `/metrics` é ignorada pelo `RequestMetricsMiddleware` para evitar feedback loop
- Endpoints de health não exigem JWT (`[AllowAnonymous]`)

### Arquivos Criados

| Arquivo | Descrição |
|---------|-----------|
| `FB.Services/Observability/RequestMetricsMiddleware.cs` | Middleware OWIN que captura métricas e envia para AppInsights |
| `FB.Services/Observability/Controllers/MetricsController.cs` | Controller que expõe `/metrics` |
| `FB.Services/Observability/Controllers/HealthController.cs` | Controller que expõe `/health` endpoints |
| `.artifacts/monitoring/service-monitor.yaml` | ServiceMonitor para Prometheus Operator |
| `.artifacts/monitoring/grafana-dashboard.json` | Dashboard Grafana com 9 painéis |

### Pacotes NuGet Adicionados

- `prometheus-net` 3.6.1 — biblioteca de métricas Prometheus para .NET

### Diagrama de Fluxo

```
                    ┌──────────────────────┐
                    │    Cliente HTTP      │
                    └─────────┬────────────┘
                              │
                    ┌─────────▼────────────┐
                    │ RequestMetricsMiddle │
                    │ BEFORE_REQUEST       │
                    │ armazena startTime   │
                    └─────────┬────────────┘
                              │
              ┌───────────────┴──────────────────┐
              │                                   │
    ┌─────────▼────────────┐          ┌──────────▼───────────┐
    │  /metrics            │          │  Demais rotas       │
    │  MetricsController   │          │  Controllers API    │
    │  IP-restricted       │          └──────────┬───────────┘
    └─────────┬────────────┘                     │
              │                        ┌─────────▼───────────┐
              │                        │ AFTER_REQUEST       │
              │                        │ http_requests_total │
              │                        │ + duration_seconds  │
              │                        │ + AppInsights Track │
              │                        └─────────┬───────────┘
              │                                   │
    ┌─────────▼────────────┐                      │
    │ Prometheus Registry  │◄─────────────────────┘
    │ (in-memory)          │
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
    │ fariasbrito-services │
    │ 9 painéis            │
    └──────────────────────┘
```
