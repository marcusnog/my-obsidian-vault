# Testes de Software

Garantir que a aplicação se comporta conforme o esperado e prevenir regressões.

## Pirâmide de Testes
1. **Testes de Unidade (Base da pirâmide)**
   - Testam a menor parte testável de uma aplicação de forma independente (uma classe ou uma função).
   - Rápidos, baratos de manter, e devem existir em grande quantidade.
   - Uso intensivo de Mocks/Stubs para isolar as dependências.
2. **Testes de Integração (Meio da pirâmide)**
   - Verificam se diferentes módulos ou serviços trabalham bem juntos.
   - Testam chamadas a banco de dados, APIs externas, e integração de componentes.
3. **Testes End-to-End / E2E (Topo da pirâmide)**
   - Testam o fluxo completo da aplicação a partir da perspectiva do usuário final (UI ou API Completa).
   - Mais lentos, frágeis e caros de manter. Quantidade menor.

## TDD (Test-Driven Development)
Desenvolvimento Guiado por Testes é uma prática onde o teste é escrito antes do código de produção.
- **Ciclo Red-Green-Refactor**:
  1. **Red**: Escreva um teste que falha.
  2. **Green**: Escreva o mínimo de código necessário para o teste passar.
  3. **Refactor**: Melhore o código escrito (aplicando Clean Code/Design Patterns) garantindo que o teste continua passando.

## FIRST Principles (Princípios para bons testes unitários)
- **F**ast (Rápido): Testes devem rodar rapidamente.
- **I**ndependent (Independente): Um teste não deve depender do estado de outro.
- **R**epeatable (Repetível): Deve produzir o mesmo resultado em qualquer ambiente.
- **S**elf-Validating (Auto-validação): Deve retornar sucesso ou falha sem intervenção manual.
- **T**imely (Oportuno): Escritos juntamente com o código de produção (idealmente antes).
