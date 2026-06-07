# Bug: Conversas WhatsApp visíveis entre empresas diferentes

**Data:** 2026-06-01  
**Severidade:** CRÍTICA — vazamento de dados entre tenants  
**Status:** Analisado, correção em andamento

---

## Sintoma

Usuários de empresas diferentes conseguem visualizar conversas do WhatsApp uns dos outros na sidebar e no chat.

---

## Causa Raiz (3 bugs identificados)

### Bug #1 — CRÍTICO: Evolution API merge sem isolamento de empresa

**Arquivo:** `api/main.py` — `get_active_whatsapp_conversations()` (linha ~1537)

O endpoint `/whatsapp/conversations/active` faz duas etapas:

1. **DB query** → corretamente filtrada por `company_id` ✅
2. **Evolution API merge** → chama `find_chats()` e **adiciona conversas que existem APENAS na Evolution API, sem verificar se pertencem à empresa** ❌

```python
# CÓDIGO BUGADO (main.py ~linha 1616-1658)
# Se o chat da Evolution não está no DB → adiciona mesmo assim
if phone.isdigit() and len(phone) >= 10 and phone_digits in phones_normalized_from_db:
    continue  # só pula se o telefone JÁ existe no DB
# caso contrário, adiciona o chat de QUALQUER empresa ao resultado!
conversations.append(conv_data)
```

**Por que afeta múltiplas empresas?**

`startup.py` (linha 180-198) só atribui `evolution_instance_name` para a **empresa id=1**:

```python
UPDATE companies SET evolution_instance_name = :instance_name
WHERE id = 1
AND (evolution_instance_name IS NULL OR evolution_instance_name = '')
```

Empresas 2, 3, ... ficam com `evolution_instance_name = NULL`.  
→ `get_company_settings(db_manager, company_id=2)` retorna fallback `os.getenv("EVOLUTION_INSTANCE_NAME")`  
→ Empresas 2+ usam a mesma instância da empresa 1!  
→ `find_chats()` retorna TODOS os contatos da instância compartilhada  
→ Todos são adicionados à sidebar de qualquer empresa

---

### Bug #2 — ALTO: Webhook salva mensagens com company_id errado

**Arquivo:** `modules/whatsapp/company_resolve.py` — `resolve_company_id_for_evolution_instance()`

Cadeia de fallback:
```
instance_name → DB lookup → EVOLUTION_INSTANCE_COMPANY_MAP → EVOLUTION_COMPANY_ID → DEFAULT_WHATSAPP_COMPANY_ID=1
```

Se nenhuma empresa tem `evolution_instance_name` configurado no DB → todas as mensagens recebidas via webhook são salvas com `company_id=1`.

**Efeito:** Empresa 1 vê todas as conversas de todas as empresas no DB. Outras empresas veem o DB vazio (da sua perspective) mas veem tudo via Evolution API merge (Bug #1).

---

### Bug #3 — MÉDIO: `WhatsAppManager.get_active_conversations()` sem filtro de empresa

**Arquivo:** `modules/whatsapp/whatsapp_manager.py` — linha 213

```python
def get_active_conversations(self, limit: int = 50):
    subquery = session.query(...).filter(
        WhatsAppConversation.created_at >= cutoff_time  # SEM company_id!
    )
```

Retorna conversas de TODAS as empresas. Atualmente parece não ser chamado por endpoints ativos, mas é código perigoso.

---

## Fluxo do Bug (caminho completo)

```
Usuário empresa B faz GET /whatsapp/conversations/active
  ↓
1. DB query: WHERE company_id = B_id → retorna msgs de B (correto)
2. _get_whatsapp_client(company_id=B_id)
   → get_company_settings(db, B_id)
   → B não tem evolution_instance_name no DB
   → fallback: os.getenv("EVOLUTION_INSTANCE_NAME") = "instancia-da-empresa-A"
3. client.find_chats() → retorna TODOS os chats da instância de A
4. Loop de merge:
   - Chat pertence à empresa A? Não importa, não há verificação.
   - Phone não está em phones_normalized_from_db (DB de B)
   - Chat é adicionado à lista de B ❌
5. Resposta inclui conversas da empresa A para usuário de B ❌
```

---

## Correções

### Fix #1 (imediato, main.py): Não adicionar chats Evolution sem registro no DB da empresa

```python
# ANTES (bugado):
if phone.isdigit() and len(phone) >= 10 and phone_digits in phones_normalized_from_db:
    continue
# ... adiciona chat mesmo sem registro no DB

# DEPOIS (correto):
# Só adiciona chats Evolution que já existem no DB desta empresa (por session_id ou telefone)
already_in_db = (
    session_id_evo in session_ids_from_db
    or (phone.isdigit() and len(phone) >= 10 and phone_digits in phones_normalized_from_db)
)
if not already_in_db:
    continue  # Previne vazamento cross-empresa
```

### Fix #2 (startup.py): Garantir que cada empresa tenha sua própria instância

- Não usar fallback de instância global para empresas diferentes
- Validar no admin que cada empresa tem `evolution_instance_name` único

### Fix #3 (whatsapp_manager.py): Adicionar company_id ao get_active_conversations

```python
def get_active_conversations(self, limit: int = 50, company_id: Optional[int] = None):
    subquery = session.query(...).filter(
        WhatsAppConversation.created_at >= cutoff_time
    )
    if company_id:
        subquery = subquery.filter(WhatsAppConversation.company_id == company_id)
```

---

## Arquivos afetados

| Arquivo | Linha | Bug |
|---------|-------|-----|
| `api/main.py` | ~1616-1658 | #1 — merge sem isolamento |
| `modules/whatsapp/company_resolve.py` | 47-87 | #2 — fallback webhook |
| `modules/whatsapp/whatsapp_manager.py` | 213-280 | #3 — sem company_id filter |
| `api/startup.py` | 180-198 | #2 — só seta instância para empresa 1 |

---

## Testes para validar a correção

1. Criar empresa A e empresa B
2. Cada uma com `evolution_instance_name` distinto
3. Fazer usuário de A acessar `/whatsapp/conversations/active` → deve ver apenas conversas de A
4. Fazer usuário de B → deve ver apenas conversas de B
5. Verificar que webhook salva com `company_id` correto via `SELECT company_id, count(*) FROM whatsapp_conversations GROUP BY company_id`
