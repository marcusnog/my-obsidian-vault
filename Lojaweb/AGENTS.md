# Lojaweb — AGENTS.md

## Stack
- **Framework:** Yii 2.0.45+ / PHP 7.4 (constraint `<8.0.0`, no PHP 8)
- **Testing:** Codeception 2.3 (unit + functional suites)
- **CI/CD:** Azure Pipelines (AKS via Docker) — primary; legacy GitLab CI + Azure Web App deploy also exist
- **Infra:** Docker (PHP 7.4 Apache + redis), AKS, ACR (`acrfbapps001`), Azure Blob Storage

## Setup & env
- `.env` is gitignored. Copy `.env.dev` / `.env.qa` / `.env.prod` → `.env` per environment.
- `web/index.php` loads `.env` via `Symfony\Dotenv`; `YII_DEBUG` / `YII_ENV` read from env vars.
- `php yii` runs console commands; `tests/bin/yii` is a test-specific console with `test_db.php`.
- Docker Compose serves on port **8001**; Xdebug on port **9003** (key `VSCODE`).

## Architecture
- **Entrypoint:** `web/index.php` → `config/web.php` + `config/container.php`
- **Identity class:** `app\models\TokenAcesso` (not `User`)
- **CSRF disabled** globally (`enableCsrfValidation => false`)
- **Pretty URLs** on (`enablePrettyUrl => true`, `showScriptName => false`)
- **Formatter:** pt-BR locale, BRL currency, `d/m/Y H:i`, timezone `America/Fortaleza`
- **Maintenance:** toggle via `params.php` `maintenanceMode` (admin stays up); or `catchAll` in `web.php`
- **5 modules** (each under `modules/<name>/` with `controllers/`, `models/`, `views/`, `assets/`):
  `catalogo`, `cliente`, `carrinho`, `pedido`, `admin`
- **Service layer:** interfaces in `services/interfaces/`, implementations wired via `config/container.php` (`Yii::$container->set()`)
- **DB:** `config/db.php` (default `mysql:host=localhost;dbname=mysql`), `config/test_db.php` overrides to `yii2_basic_tests`
- **Config tokens** in `config/*.php` and `Dockerfile` are replaced at Azure Pipeline deploy time (see `.pipeline/`)

## Testing
- **Run:** `vendor/bin/codecept run` (no root `codeception.yml`; suites in `tests/*.suite.yml`)
- **Suites:** `unit` (UnitTester + Yii2 ORM/email/fixtures), `functional` (FunctionalTester + Yii2)
- **Test DB:** `yii2_basic_tests` (set in `config/test_db.php`)
- **Existing tests:** only scaffold tests from Yii2 basic template
- **Fixtures dir:** `tests/_data/` (empty)

## Quirks & gotchas
- `composer.lock` is intentionally absent in CI — removed before install in both GitLab and Azure pipelines.
- Bower assets install to `vendor/bower/` but are aliased as `@bower → vendor/bower-asset`; Dockerfile has a workaround to `cp -a vendor/bower vendor/bower-asset` when needed.
- Session uses Redis in production (from `.env.prod`); filesystem locally.
- `config/params.php` contains webservice URLs (internal K8s services + external), store locations, Cielo merchant key, and Azure Storage URL.
- `.env.prod` contains Redis session connection string with auth token.
- CI deploys: `develop` branch → `lojaweb-dev` image to AKS dev NS; `master` → `lojaweb-prd:prd-{id}` + `latest` to AKS prd NS.
