# Migração Evolution API → Meta Cloud API

**Data início:** 2026-06-02  
**Status:** 🟡 Em andamento  
**Branch sugerida:** `feat/meta-whatsapp-provider`

---

## Objetivo

Substituir Evolution API pela Meta WhatsApp Cloud API oficial, preservando todas as funcionalidades e mantendo rollback imediato via feature flag.

---

## Arquitetura

### Antes
```
Backend → EvolutionAPIClient → Evolution API → WhatsApp
```

### Depois
```
Backend → WhatsappProvider (Strategy)
            ├── MetaProvider → Meta Cloud API → WhatsApp
            └── EvolutionProvider → Evolution API → WhatsApp (rollback)
```

### Feature Flag
```env
WHATSAPP_PROVIDER=meta   # ou evolution (default até migração completa)
```

---

## Variáveis de Ambiente Novas

```env
WHATSAPP_ACCESS_TOKEN=
WHATSAPP_PHONE_NUMBER_ID=
WHATSAPP_BUSINESS_ACCOUNT_ID=
WHATSAPP_VERIFY_TOKEN=
WHATSAPP_APP_SECRET=         # para validar X-Hub-Signature-256
WHATSAPP_API_VERSION=v23.0
WHATSAPP_PROVIDER=evolution  # trocar para meta quando pronto
```

---

## Arquivos Criados/Modificados

| Arquivo | Ação | Status |
|---------|------|--------|
| `modules/whatsapp/meta_client.py` | CRIAR | ⏳ |
| `modules/whatsapp/provider.py` | CRIAR | ⏳ |
| `modules/whatsapp/meta_webhook.py` | CRIAR | ⏳ |
| `modules/whatsapp/metrics.py` | CRIAR | ⏳ |
| `modules/company_settings.py` | MODIFICAR | ⏳ |
| `modules/cache/database.py` | MODIFICAR | ⏳ |
| `api/startup.py` | MODIFICAR | ⏳ |
| `api/main.py` | MODIFICAR | ⏳ |
| `api/routers/webhooks.py` | MODIFICAR | ⏳ |
| `.env.example` | MODIFICAR | ⏳ |
| `frontend/src/screens/Settings.tsx` | MODIFICAR | ⏳ |

---

## Endpoints Meta Cloud API Usados

| Método | Endpoint | Uso |
|--------|----------|-----|
| POST | `/{phone_id}/messages` | Envio de todos os tipos |
| POST | `/{phone_id}/media` | Upload de mídia |
| GET | `/{media_id}` | URL de download de mídia |
| POST | `/{phone_id}/messages` (status: read) | Marcar como lido |
| GET | `/webhook` | Verificação challenge |
| POST | `/webhook` | Recebimento de eventos |

---

## Mapeamento de Eventos Webhook

| Evento Meta | Evento Interno |
|-------------|----------------|
| `messages[].type=text` | `message_received` |
| `messages[].type=image` | `media_received` |
| `messages[].type=document` | `media_received` |
| `messages[].type=audio` | `media_received` |
| `messages[].type=video` | `media_received` |
| `messages[].type=button` | `message_received` |
| `messages[].type=interactive` | `message_received` |
| `statuses[].status=sent` | `status_update` |
| `statuses[].status=delivered` | `status_update` |
| `statuses[].status=read` | `status_update` |
| `statuses[].status=failed` | `status_update` |

---

## Métricas Prometheus

```
whatsapp_messages_sent_total{provider, type}
whatsapp_messages_received_total{provider, type}
whatsapp_messages_failed_total{provider, error_code}
whatsapp_request_duration_seconds{provider, endpoint}
```

---

## Critérios de Aceite

- [ ] `WHATSAPP_PROVIDER=meta` → usa Meta Cloud API
- [ ] `WHATSAPP_PROVIDER=evolution` → usa Evolution API (rollback)
- [ ] Webhook verifica `X-Hub-Signature-256`
- [ ] sendText / sendImage / sendDocument / sendAudio funcionando
- [ ] Upload de mídia via `/{phone_id}/media`
- [ ] Status delivered/read persistido no DB
- [ ] Templates funcionando
- [ ] Logs estruturados (token nunca logado)
- [ ] Métricas Prometheus ativas
- [ ] Settings.tsx com campos Meta

---

## Bugs Relacionados

- [[gestor360-whatsapp-cross-company-leak]] — migração para Meta elimina o merge sem isolamento (Bug #1), pois Meta não tem `find_chats()` sem filtro de empresa

---

## Notas Técnicas

- `whatsapp_client.py` existente tem base (sendText, sendTemplate, markAsRead) — será expandido em `meta_client.py`  
- Strategy pattern via `modules/whatsapp/provider.py` — `MetaProvider` e `EvolutionProvider` implementam `WhatsappProvider` protocol  
- Webhook Meta format: `{object, entry[{changes[{value:{messages[], statuses[]}}]}]}`  
- Signature: `hmac-sha256(body, APP_SECRET)` no header `X-Hub-Signature-256`  
- Retry: 3 tentativas, backoff exponencial (1s, 2s, 4s) em 429/5xx/timeout  

---

## Status Final: ✅ Implementado — 2026-06-02

Todos os arquivos criados/modificados. Rollback imediato: `WHATSAPP_PROVIDER=evolution`.
