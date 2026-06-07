# ConectAguia — Code Review
**Data:** 2026-05-27  
**Branch:** main  
**Commit:** `03a8133`  
**Revisor:** Claude Code (claude-sonnet-4-6)

---

## Visão Geral

**ConectAguia** é uma plataforma full-stack de cadastro e gestão de fornecedores com conformidade LGPD. Permite que fornecedores se auto-cadastrem via formulário dinâmico, e gestores aprovem/rejeitem registros via dashboard administrativo.

### Stack

| Camada | Tecnologia |
|--------|-----------|
| Frontend | React 19 + TypeScript + Vite + Tailwind CSS + React Router v7 |
| Backend | Node.js + Express 5 + TypeScript |
| Banco | PostgreSQL 16 + Prisma 7 ORM |
| Auth | JWT + bcryptjs |
| Deploy | Docker + Railway (backend) + GitHub Pages (frontend) + GitHub Actions |

---

## Arquitetura

```
ConectAguia/
├── backend/
│   ├── src/
│   │   ├── index.ts          # Entry point Express
│   │   ├── controllers/      # Lógica de negócio
│   │   ├── routes/           # Definição de rotas
│   │   ├── middleware/       # auth.ts (JWT verify)
│   │   └── lib/              # Prisma client
│   └── prisma/
│       ├── schema.prisma     # Schema do banco
│       └── seed.ts           # Seed inicial
└── frontend/
    └── src/
        ├── pages/            # Cadastro, Dashboard, FormBuilder, Login, Termos
        ├── components/       # ProviderDrawer, etc.
        ├── contexts/         # AuthContext
        └── lib/              # validators.ts (CPF/CNPJ), api client
```

**Decisões arquiteturais notáveis:**
- CORS manual (sem pacote `cors`) para compatibilidade com Express 5
- `extraFields` no Provider usa JSON — permite campos extras sem migration
- Versionamento de FormSchema: apenas um `published: true` por vez
- Prisma com `@prisma/adapter-pg` para connection pooling

---

## Schema do Banco

| Model | Propósito |
|-------|----------|
| `Manager` | Usuários admin (email único, senha hasheada) |
| `Provider` | Fornecedores cadastrados (status: PENDING/APPROVED/REJECTED/ARCHIVED) |
| `FormSchema` | Versões do formulário dinâmico |
| `FormField` | Campos do formulário (7 tipos: TEXT, EMAIL, PHONE, NUMBER, TEXTAREA, SELECT, CHECKBOX) |
| `ConsentLog` | Trilha de auditoria LGPD (IP, user-agent, versão dos termos) |

---

## Endpoints da API

```
POST /api/auth/login                   [PÚBLICO]
POST /api/providers                    [PÚBLICO]  — cadastro de fornecedor
GET  /api/providers                    [AUTH]     — lista com paginação e filtros
GET  /api/providers/:id                [AUTH]     — detalhe + consent logs
PATCH /api/providers/:id/status        [AUTH]     — muda status

GET  /api/form-config                  [PÚBLICO]  — schema publicado
GET  /api/form-config/draft            [AUTH]     — último rascunho
POST /api/form-config/draft            [AUTH]     — cria nova versão
POST /api/form-config/:id/publish      [AUTH]     — publica versão

GET  /health
```

---

## Autenticação

1. Login valida email/senha → retorna JWT (padrão 8h, configurável via `JWT_EXPIRES_IN`)
2. Axios interceptor injeta `Authorization: Bearer <token>` em todas as requisições
3. `authMiddleware` verifica JWT em rotas protegidas
4. `PrivateRoute` no React redireciona não-autenticados para `/login`
5. Token armazenado no **localStorage** (ver riscos abaixo)

---

## Pontos Positivos

- TypeScript com `strict: true` em frontend e backend
- Validação CPF/CNPJ com algoritmo de dígito verificador real
- Form builder extensível com versionamento e publicação controlada
- Conformidade LGPD: ConsentLog registra IP, user-agent, versão dos termos e timestamp
- CORS com allowlist de origens (não wildcard `*`)
- Cascade delete configurado no schema Prisma
- CI/CD via GitHub Actions com type-check antes do deploy

---

## Problemas Identificados

### 🔴 Alta Prioridade

| # | Problema | Local |
|---|----------|-------|
| 1 | Token JWT em `localStorage` — vulnerável a XSS | `AuthContext.tsx` |
| 2 | Sem rate limiting no endpoint público de cadastro | `POST /api/providers` |
| 3 | Validação de input no backend é mínima (sem validação de email, campos obrigatórios) | controllers/ |
| 4 | Credenciais do seed hardcoded — inseguro em produção | `prisma/seed.ts` |
| 5 | `JWT_SECRET` fraco no `.env.example` — risco se não alterado | `.env.example` |

### 🟡 Média Prioridade

| # | Problema |
|---|---------|
| 6 | Sem log de auditoria para ações admin (quem aprovou/rejeitou e quando) |
| 7 | Chaves duplicadas em campos do formulário (`key`) não são impedidas |
| 8 | Sem validação de max `limit` na paginação (qualquer valor aceito) |
| 9 | Dois gestores publicando simultaneamente → sobrescreve silenciosamente (sem lock otimista) |
| 10 | `as any` cast em `formConfigController` linha ~51 (FieldType) |

### 🟢 Baixa Prioridade / Melhorias

| # | Sugestão |
|---|---------|
| 11 | Exportação de fornecedores (CSV/JSON) |
| 12 | Ações em lote (aprovar vários de uma vez) |
| 13 | Troca de senha para gestores |
| 14 | Busca não inclui `extraFields` |
| 15 | Sem feedback de sessão expirada na UI |
| 16 | Sem reativação de fornecedor rejeitado |

---

## Recomendações para Produção

1. **Migrar tokens para `httpOnly` cookies** — elimina risco XSS de localStorage
2. **Adicionar rate limiting** — ex: `express-rate-limit` no endpoint de cadastro
3. **Validação no backend** — Zod ou similar nos controllers (não confiar só no frontend)
4. **Audit log** — tabela `AdminAction` para rastrear quem mudou status de fornecedor
5. **Validar unicidade de `key`** nos campos do FormBuilder antes de salvar
6. **Monitoramento** — integrar Sentry ou similar para captura de erros em produção
7. **Fortalecer seed** — não commitar credenciais; usar variáveis de ambiente no seed

---

## Status Geral

> **Projeto bem estruturado e pronto para MVP.** Arquitetura sólida, TypeScript rigoroso, LGPD considerada desde o design. Os principais gaps são de hardening de segurança para produção, não de funcionalidade.

**Nível de maturidade:** `MVP → Produção` (requer itens 🔴 resolvidos antes do go-live)

---

*Gerado automaticamente via Claude Code + análise estática do repositório*


---

## Fixes Aplicados — 2026-05-27

Todos os 5 itens 🔴 resolvidos. TypeScript clean (0 erros) em backend e frontend.

| # | Problema | Fix | Arquivos |
|---|----------|-----|---------|
| 1 | JWT em localStorage (XSS) | Migrado para `httpOnly` cookie (`SameSite=none;Secure` em prod, `lax` em dev) | `authController.ts`, `middleware/auth.ts`, `routes/auth.ts`, `AuthContext.tsx`, `api.ts` |
| 2 | Sem rate limiting no cadastro | `express-rate-limit`: 10 req / 15 min no `POST /api/providers` | `routes/providers.ts` |
| 3 | Validação mínima no backend | `express-validator`: campos obrigatórios + email format + documentType enum | `providerController.ts`, `routes/providers.ts` |
| 4 | Credenciais hardcoded no seed | Seed lê `SEED_MANAGER_EMAIL`, `SEED_MANAGER_PASSWORD`, `SEED_MANAGER_NAME` do `.env` — falha explicitamente se ausentes | `prisma/seed.ts` |
| 5 | JWT_SECRET fraco no .env.example | Instrução com `crypto.randomBytes(64)`, variáveis de seed documentadas | `.env.example` |

### Mudanças de contrato

- `POST /api/auth/login` → não retorna mais `token` no body; token vai como cookie httpOnly
- `POST /api/auth/logout` → **novo endpoint** — limpa o cookie
- `AuthContext.logout()` → agora é `async`
- `POST /api/providers` → retorna `{ errors: [] }` (400) se campos inválidos
- Paginação: `limit` clamped entre 1–100

### Próximos itens (🟡)

- Audit log de ações admin (quem aprovou/rejeitou e quando)
- Unicidade de `key` nos campos do FormBuilder
- `as any` cast em `formConfigController.ts:52` → tipar com `FieldType` enum do Prisma
