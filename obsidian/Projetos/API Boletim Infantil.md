# API Boletim Infantil

**Stack:** PHP 7.4, Yii 2.0, PostgreSQL 16, JWT, Prometheus  
**Propósito:** API JSON para boletins infantis (Portal Farias Brito)  
**Repositório:** C:\Users\Marcus Nogueira\Documents\API BoletimInfantil

---

## Feature: Observabilidade com Prometheus

**Branch:** `feature/observabilidade-api`  
**Referência:** Implementação baseada no `boletimnotasapi`

### Padrão de Projeto

A arquitetura de observabilidade segue o padrão **Collector + Singleton Service + Bootstrap**:

1. **MetricsService** (Singleton) — gerencia o registro de métricas Prometheus com storage APCu (produção) ou InMemory (desenvolvimento)
2. **MetricsCollector** (Bootstrap) — hookeia `EVENT_BEFORE_REQUEST` / `EVENT_AFTER_REQUEST` do Yii2 para capturar start time e registrar métricas ao final
3. **MetricsController** — expõe `GET /metrics` em formato texto Prometheus, restrito a IPs privados

### Passo a Passo da Implementação

1. **Adicionar dependência** `promphp/prometheus_client_php ^2.0` no `composer.json`

2. **Criar `components/MetricsService.php`**
   - Singleton `getInstance()`
   - Detecta APCu (`extension_loaded('apcu')`) ou usa `InMemory` como fallback
   - Registra duas métricas:
     - `http_requests_total` (Counter) — labels: `method`, `route`, `status`
     - `http_request_duration_seconds` (Histogram) — labels: `method`, `route`, buckets `0.01` a `10.0`
   - Método `recordRequest(duration, method, route, status)` para incrementar
   - Método `render()` para gerar output Prometheus text format

3. **Criar `components/MetricsCollector.php`**
   - Implementa `BootstrapInterface`
   - `EVENT_BEFORE_REQUEST`: armazena `microtime(true)` em `Yii::$app->params['_metrics_start']`
   - `EVENT_AFTER_REQUEST`: calcula duração, obtém route/method/status do response, chama `MetricsService::recordRequest()`
   - Ignora rotas que começam com `metrics` para evitar feedback loop

4. **Criar módulo `modules/metrics/`**
   - `Module.php` — define `$urlRules = ['GET metrics' => 'metrics/default/index']` (auto-registrado pelo `ModuleBootstrap`)
   - `controllers/DefaultController.php` — estende `yii\web\Controller` (sem JWT), `beforeAction()` valida IP privado e retorna `text/plain`

5. **Registrar no config**
   - `config/modules.php` — adiciona `metrics => ['class' => 'app\modules\metrics\Module']`
   - `config/web.php` — adiciona `app\components\MetricsCollector` ao array `bootstrap`

6. **Instalar APCu no Dockerfile de produção**
   - `pecl install apcu` + `docker-php-ext-enable apcu`


8. **Criar `.artifacts/monitoring/service-monitor.yaml`** — ServiceMonitor para Prometheus Operator descobrir o endpoint `/metrics` e fazer scrape a cada 15s

9. **Criar `.artifacts/grafana-dashboard.json`** — Dashboard do Grafana com 7 painéis:
   - Requests/min (Stat)
   - Latencia Media (Stat)
   - Taxa de Erro % (Stat)
   - Request Rate por Rota (Time series)
   - Request Rate por Status (Time series)
   - Latencia p50/p95/p99 (Time series)
   - Erros 4xx/5xx por Rota (Time series)

10. **Atualizar `.artifacts/virtualservice.yaml`** — Adicionado fault abort com 403 para `/metrics` no Istio (segurança em camadas)

### Métricas Coletadas

| Métrica | Tipo | Labels | Descrição |
|---------|------|--------|-----------|
| `http_requests_total` | Counter | `method`, `route`, `status` | Total de requisições HTTP |
| `http_request_duration_seconds` | Histogram | `method`, `route` | Duração (buckets: 0.01–10s) |

### Endpoint `/metrics`

- **Rota:** `GET /metrics` (ou `/web/metrics` via nginx)
- **Controller:** `modules/metrics/controllers/DefaultController::actionIndex()`
- **Formato:** Prometheus text/plain (`version=0.0.4`)
- **Restrição:** Apenas IPs privados (RFC 1918 + localhost)
- **Auth:** Nenhuma (sem JWT)

### Segurança

- `beforeAction` valida IP do cliente contra ranges privados
- Rota `metrics` é ignorada pelo `MetricsCollector` para evitar feedback loop
- Em produção, Azure Web App pode ser configurado para restringir acesso via IP Restrictions
