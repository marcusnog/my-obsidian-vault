# CI/CD (Continuous Integration / Continuous Deployment)

Práticas focadas na automação do processo de entrega de software para torná-lo mais rápido, seguro e confiável.

## CI - Continuous Integration (Integração Contínua)
A prática de integrar o código no repositório principal várias vezes ao dia.
- **Objetivo**: Detectar erros de integração o mais rápido possível.
- **Passos comuns no pipeline de CI**:
  1. Commit e push de código.
  2. O servidor de CI (ex: GitHub Actions, Jenkins, GitLab CI) detecta a mudança.
  3. O código é compilado/buildado.
  4. São rodados **Testes Automatizados** (Unitários, Integração).
  5. Análise estática de código (ex: SonarQube, Linters) para checar a qualidade e vulnerabilidades de segurança.

## CD - Continuous Delivery (Entrega Contínua) vs Continuous Deployment (Implantação Contínua)
A letra "D" pode significar duas coisas que são etapas seguintes à CI:

1. **Continuous Delivery (Entrega Contínua)**:
   - Todo código que passa pela CI está sempre pronto para ser implantado em produção.
   - A implantação no ambiente de produção requer uma **aprovação manual** (um clique de botão).

2. **Continuous Deployment (Implantação Contínua)**:
   - Vai um passo além da Entrega Contínua.
   - Qualquer alteração de código que passa por todo o pipeline de CI/CD é **automaticamente liberada para os clientes em produção**, sem intervenção humana.

## Ferramentas Comuns
- GitHub Actions
- GitLab CI/CD
- Jenkins
- CircleCI
- ArgoCD (muito usado no ecossistema Kubernetes para GitOps)
