# 2026-09-15 — Conclusão do backlog Trello

## Resultado

As seis entregas que estavam em **Validação** foram aceitas, tiveram seus checklists conferidos e foram movidas para **Produção** como concluídas:

- Separar as telas do módulo financeiro
- Criar fluxo de repasse e fechamento médico
- Cadastrar produtos e pacotes
- Controlar aplicações na ficha do paciente
- Criar tela de consulta com oferta de planos e pacotes
- Implementar o layout da agenda da clínica

O cartão **Obter acesso ao layout atual da agenda** também foi concluído: a dependência foi substituída pela direção visual inspirada no Google Calendar solicitada e aprovada pelo usuário.

## Entregas de 15/09

### Agenda

- visão semanal inspirada no Google Calendar
- navegação por dia, semana e mês
- destaque do dia atual e identificação por profissional
- edição acessível também pela visão semanal
- commit frontend `1c1e3b5`
- correções de CI no commit `d953924`

### Repasse e fechamento médico

- filtro por profissional e período de pagamento
- seleção em lote das consultas pagas
- baixa somente dos pagamentos selecionados
- prevenção de repasse duplicado via `ProfessionalPaidAt`
- pendências anteriores à semana atual destacadas como atrasadas
- contabilização como passivo, nunca como despesa
- OpenAPI e cliente frontend regenerados
- backend `83a2214`; frontend `6fa458c`

### Oferta de produtos e pacotes

A solução reutiliza o catálogo e o campo **Plano** do prontuário. O médico escolhe uma oferta ativa e a adiciona ao plano clínico, evitando criar outra entidade ou persistência para a mesma informação.

## Verificação

- backend: 97 testes aprovados
- frontend: 32 testes aprovados
- lint frontend sem erros
- build de produção frontend aprovado
- snapshot EF sem mudanças pendentes
- CI backend e frontend aprovadas
- deploy AWS ECS e Lambda concluído
- worktrees backend e frontend limpas após push

## Estado final do Trello

- Validação: vazia
- Em desenvolvimento: vazia
- Em testes: vazia
- Pronto para desenvolver: vazio
- Em revisão: vazio
- Solicitações: 1 item bloqueado externamente

### Bloqueio restante

**Confirmar necessidade de controle de caixa** depende de o Renan decidir se esta fase precisa de abertura, fechamento e sangria. Nenhum código foi criado enquanto o requisito não estiver confirmado.

