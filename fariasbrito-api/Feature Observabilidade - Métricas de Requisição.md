# Feature: Observabilidade — Métricas de Requisição (FBAPI)

## Contexto
Projeto FBAPI (.NET Framework 4.8, ASP.NET Web API 2, OWIN/Katana). Não possui métricas de requisição — apenas Application Insights auto-instrumentado. Projeto irmão `fariasbrito-services` já implementou padrão similar com prometheus-net + OWIN middleware.

### Problemas identificados
- `HealthController` existente em Commons **não compila** (usa `Sucesso/Dados/Mensagem` que não existem em `RetornoJSON<T>`)
- Zero métricas customizadas
- Zero health checks com dependências

## Plano de Implementação

### 1. Corrigir HealthController existente
**Arquivo:** `Areas/FBAPI.Areas.Commons/Controllers/HealthController.cs`
- Substituir `Sucesso`/`Dados`/`Mensagem` por `Retorno` (padrão `RetornoJSON<T>`)
- Manter `[AllowAnonymous]` em todos os endpoints
- Rota: `GET api/Commons/Health` (inalterada)

### 2. Adicionar pacote NuGet prometheus-net
**Arquivos:** `FBAPI/packages.config`, `FBAPI/FBAPI.csproj`
- `prometheus-net` v3.6.1 (mesma versão do fariasbrito-services)
- Compatível com .NET Framework 4.8 (.NET Standard 2.0)

### 3. Criar RequestMetricsMiddleware (OWIN)
**Arquivo:** `FBAPI/Observability/RequestMetricsMiddleware.cs`
- Middleware OWIN que intercepta o pipeline
- `before` request: captura startTime (microtime)
- `after` request: computa duração, incrementa counter, observa histogram
- Ignora rota `/metrics` (evitar feedback loop)
- Métricas:
  - `http_requests_total` (Counter) — labels: method, route, status_code
  - `http_request_duration_seconds` (Histogram) — labels: method, route (buckets: 0.01–10s)

### 4. Criar MetricsController
**Arquivo:** `FBAPI/Observability/Controllers/MetricsController.cs`
- `GET /metrics` — retorna Prometheus text format (`text/plain; version=0.0.4`)
- `[AllowAnonymous]`
- Restrito a IPs privados (RFC 1918: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, localhost)
- Attribute routing: `[RoutePrefix("")]` + `[Route("metrics")]`

### 5. Criar HealthController (Observability)
**Arquivo:** `FBAPI/Observability/Controllers/HealthController.cs`
- `GET /health` — status OK + timestamp + versão
- `GET /health/live` — liveness probe (K8s) — retorna 200 se vivo
- `GET /health/ready` — readiness probe — verifica banco SQL Server
- `[AllowAnonymous]`
- Attribute routing: `[RoutePrefix("")]` + `[Route("health")]`

### 6. Registrar middleware no Startup.cs
**Arquivo:** `FBAPI/Startup.cs`
- Adicionar `app.Use<RequestMetricsMiddleware>()` antes do JWT auth
- Middleware captura TODAS as requisições (incluindo as que falham auth)

### 7. Atualizar AGENTS.md
- Registrar novos arquivos e endpoints

## Diagrama de Fluxo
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
              └────────► Prometheus    └─────────┬───────────┘
                        Registry                 │
                        (in-memory)              │
                              ▲                  │
                              └──────────────────┘
```

## Endpoints

| Método | Path | Descrição |
|--------|------|-----------|
| GET | `/health` | Health check (status + timestamp + versão) |
| GET | `/health/live` | Liveness probe (K8s) |
| GET | `/health/ready` | Readiness probe (inclui verificação SQL Server) |
| GET | `/metrics` | Métricas Prometheus (IP-restrito) |
| GET | `api/Commons/Health` | Health check legado (Commons area, corrigido) |
| GET | `api/Commons/Health/Ping` | Ping legado |
| GET | `api/Commons/Health/Info` | Info da aplicação legado |

## Arquivos

### Criados (5)
| Arquivo | Descrição |
|---------|-----------|
| `FBAPI/Observability/RequestMetricsMiddleware.cs` | Middleware OWIN de métricas |
| `FBAPI/Observability/Controllers/MetricsController.cs` | Endpoint `/metrics` Prometheus |
| `FBAPI/Observability/Controllers/HealthController.cs` | Endpoints `/health`, `/health/live`, `/health/ready` |
| `AGENTS.md` (raiz do repositório) | Instruções para agentes |
| `fariasbrito-api/AGENTS.md` (Obsidian) | Nota do projeto no Obsidian |

### Modificados (4)
| Arquivo | Ação |
|---------|------|
| `FBAPI/Startup.cs` | Registrar RequestMetricsMiddleware |
| `FBAPI/FBAPI.csproj` | Adicionar referência prometheus-net |
| `FBAPI/packages.config` | Adicionar entrada prometheus-net |
| `Areas/FBAPI.Areas.Commons/Controllers/HealthController.cs` | Corrigir propriedades `RetornoJSON` |

## Status
🔄 **Em implementação**
## ✅ Implementação Concluída

### Branch
`feature/observabilidade-metricas` (criada de `origin/develop`)

### Resumo dos arquivos
- **Novos (4):** `FBAPI/Observability/RequestMetricsMiddleware.cs`, `FBAPI/Observability/Controllers/MetricsController.cs`, `FBAPI/Observability/Controllers/HealthController.cs`, `AGENTS.md` (raiz)
- **Modificados (4):** `FBAPI/Startup.cs`, `FBAPI/FBAPI.csproj`, `FBAPI/packages.config`, `Areas/FBAPI.Areas.Commons/Controllers/HealthController.cs`
- **Total:** 8 arquivos alterados, sem impacto nas funcionalidades existentes.

### Correções realizadas
- **HealthController (Commons):** propriedades `Sucesso/Dados/Mensagem` não existiam em `RetornoJSON<T>` — substituídas por `Retorno`
- **Middleware registrado primeiro** no pipeline OWIN (antes do JWT auth) para capturar métricas de todas as requisições

### Commits a fazer
- `feat: adiciona middleware de métricas de requisição (prometheus-net)`
- `feat: adiciona health endpoints (/health, /health/live, /health/ready)`
- `feat: adiciona endpoint /metrics com restrição de IP privado`
- `fix: corrige HealthController existente para usar propriedades corretas do RetornoJSON`

### Correções pós-revisão
- `RequestMetricsMiddleware` (OWIN) → substituído por `RequestMetricsHandler` (DelegatingHandler) para acessar route template e evitar explosão de cardinalidade
- `MetricsController.GetClientIp()`: removido `.Authority` (não compilava) e `Headers.Host` (semanticamente errado); usa apenas OWIN context + fallback seguro
- Startup.cs: removido registro do middleware OWIN (agora registrado em `WebApiConfig.cs`)
