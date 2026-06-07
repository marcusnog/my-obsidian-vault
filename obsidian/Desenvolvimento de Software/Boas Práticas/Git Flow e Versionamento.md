# Git Flow e Versionamento

Estratégias de uso do Git para organizar o trabalho em equipe.

## Trunk-Based Development
- Todos os desenvolvedores integram o código no branch principal (trunk/main) várias vezes ao dia.
- Reduz a complexidade de merges.
- Necessita de forte cobertura de testes automatizados e uso de Feature Toggles (para esconder features incompletas em produção).

## Git Flow
- Uma estratégia mais estruturada para projetos com ciclos de release definidos.
- Branches principais:
  - `main`/`master`: Representa o código em produção.
  - `develop`: Contém os próximos desenvolvimentos entregues.
- Branches de suporte:
  - `feature/*`: Derivadas de `develop`. Para novas funcionalidades.
  - `release/*`: Derivadas de `develop`. Para preparar a próxima versão de produção (testes de regressão e ajustes finos). Vai para `main` e volta para `develop`.
  - `hotfix/*`: Derivadas de `main`. Para correção de bugs críticos em produção. Vai para `main` e `develop`.

## Boas Práticas de Commits
- **Conventional Commits**: Padrão para mensagens de commit. Ex:
  - `feat: adiciona login de usuário`
  - `fix: corrige erro de validação de email`
  - `docs: atualiza readme`
  - `refactor: extrai função de cálculo`
  - `test: adiciona testes unitários para a classe X`
- Commits atômicos: Cada commit deve fazer apenas uma coisa (ex: não misturar refatoração de UI com alteração em script de banco de dados).

## Code Review e Pull Requests
- PRs (Pull Requests) ou MRs (Merge Requests) servem para revisar código antes da integração.
- Foque em clareza, design, segurança e performance, não apenas se o código "funciona".
- Deixe comentários construtivos e objetivos.
