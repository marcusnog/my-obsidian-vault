# FBAPI — Farias Brito API

## Stack
- **.NET Framework 4.8** ASP.NET Web API 2 (NOT .NET Core) — usa `msbuild`, NÃO `dotnet`
- OWIN/Katana middleware, `packages.config` NuGet (pré-PackageReference)
- Entity Framework 6.1.3, SQL Server, WCF report integration
- Hospedado em **Windows Server Core containers** no AKS
- Application Insights configurado via HTTP modules (auto-instrumentação)

## Build
```powershell
nuget restore FBAPI.sln                                      # requer feed Azure DevOps privado
msbuild FBAPI.sln /p:Configuration=Release /p:Platform="Any CPU" /p:TreatWarningsAsErrors=false
msbuild FBAPI.sln /t:FBAPI /p:DeployOnBuild=true /p:WebPublishMethod=FileSystem /p:PublishUrl="$pwd\publish"
```

## Arquitetura
- `FBAPI/` — host Web, Global.asax, Startup.cs (OWIN), App_Start/
- `Areas/` — 6 domínios (PortalColegio ~75 controllers, Atendimento, Simulado, BoletimInfantil, FBAutentica, Commons)
- `Core/` — 8 módulos com camadas Commons → DAL → Business/BLL → Facade

## Observabilidade (implementada em `feature/observabilidade-metricas`)
- **Middleware OWIN** `RequestMetricsMiddleware` — captura métricas de toda requisição
- **prometheus-net** — métricas in-memory expostas em `/metrics`
- **Health endpoints** — `/health`, `/health/live`, `/health/ready`
- **Padrão:** Middleware + Singleton Metrics + Controller (atribute-routed)
- Referência: `fariasbrito-services` usou mesmo padrão com sucesso

## Convenções
- pt-BR em comentários, strings, config locale
- Todo controller action: `try/catch` → `RetornoJSON<T>` com `{ Retorno, Exception }`
- Rotas: área via `AreaHttpControllerSelector` (namespace match) ou attribute routing
- `[AllowAnonymous]` em endpoints de health/metrics
