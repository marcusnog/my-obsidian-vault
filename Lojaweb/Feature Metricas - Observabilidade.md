# Feature: Métricas de Observabilidade

## Contexto
Projeto Lojaweb (Yii 2.0.45+, PHP 7.4). App delega para API externa (`apilojaweb`). Padrão: Model → Interface → Service (extends WebServiceAutenticado) → DI via `config/container.php`.

## Plano de Implementação

### 1. Model — `app\models\MetricaRequisicao`
- Dados: route, method, statusCode, durationMs, userId, ip, userAgent, dtCriacao
- Extende `yii\base\Model` (padrão do projeto)

### 2. Interface — `app\services\interfaces\IMetricaService`
- `registrar(MetricaRequisicao $metrica)`

### 3. Service — `app\services\MetricaService`
- Loga via Yii logger (categoria `app\models\MetricaRequisicao`)
- Segue padrão dos demais serviços

### 4. Behavior — `app\components\behaviors\MetricaRequisicaoBehavior`
- Extende `yii\base\ActionFilter` (igual `UsuarioBehavior`)
- `beforeAction`: captura startTime
- `afterAction`: computa duração, monta métrica, chama service

### 5. Log Target
- Adiciona `yii\log\FileTarget` com categoria `app\models\MetricaRequisicao` → `runtime/logs/metricas.log`

### 6. Health Endpoint
- `SiteController::actionHealth()` — retorna JSON com status OK
- Já referenciado no Dockerfile `HEALTHCHECK`

### 7. Wiring
- `config/container.php`: `Yii::$container->set(IMetricaService::class, MetricaService::class)`
- `config/web.php`: `as metricaRequisicao` + log target



## Arquivos criados/modificados

| Arquivo | Ação |
|---------|------|
| `models/MetricaRequisicao.php` | Criado |
| `services/interfaces/IMetricaService.php` | Criado |
| `services/MetricaService.php` | Criado |
| `components/behaviors/MetricaRequisicaoBehavior.php` | Criado |
| `controllers/SiteController.php` | Modificado (actionHealth) |
| `config/container.php` | Modificado (DI binding) |
| `config/web.php` | Modificado (behavior + log target) |

## Como funciona
1. `MetricaRequisicaoBehavior` (ActionFilter) attachado globalmente via `as metricaRequisicao` em `config/web.php`
2. `beforeAction` captura `microtime(true)`
3. `afterAction` computa duração, monta `MetricaRequisicao`, chama `MetricaService::registrar()`
4. `MetricaService` loga via `Yii::info()` com categoria `app\models\MetricaRequisicao`
5. Log target dedicado escreve em `runtime/logs/metricas.log`

## Métricas coletadas
- route, method, statusCode, durationMs, userId, ip, userAgent, dtCriacao

## Health endpoint
`GET /site/health` → JSON `{"status":"ok","timestamp":"..."}` — referenciado no Dockerfile HEALTHCHECK

## Branch
`feature/metricas` (criada de `origin/develop`)

## Status
✅ Implementada. Branch `feature/metricas` com 5 novos arquivos e 3 modificações.

### Resumo dos arquivos
- **Novos (5):** `models/MetricaRequisicao.php`, `services/interfaces/IMetricaService.php`, `services/MetricaService.php`, `components/behaviors/MetricaRequisicaoBehavior.php`, `AGENTS.md`
- **Modificados (3):** `config/container.php`, `config/web.php`, `controllers/SiteController.php`
- **Total:** 8 arquivos alterados, sem impacto nas funcionalidades existentes.

## Correções pós-revisão
- `MetricaRequisicaoBehavior`: `route` agora usa `Yii::$app->request->pathInfo` (sem query string)
- `SiteController::actionHealth`: timestamp usa `Yii::$app->formatter` (timezone America/Fortaleza)
- `MetricaRequisicao`: removido `$id` (não usado)
- `config/web.php`: log target com `maxFileSize: 10240` e `maxLogFiles: 5`
