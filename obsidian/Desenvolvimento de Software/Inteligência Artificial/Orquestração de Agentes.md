# Orquestração de Agentes de IA

A orquestração de agentes envolve a coordenação de múltiplos modelos de IA ou agentes autônomos para resolver tarefas complexas de forma colaborativa ou sequencial.

## O que é um Agente de IA?
Um agente é um sistema movido a LLM (Large Language Model) que possui:
- **Ferramentas (Tools/Skills)**: Capacidade de executar ações no mundo real (ex: buscar na web, executar código, ler banco de dados).
- **Memória**: Capacidade de lembrar interações passadas.
- **Raciocínio**: Capacidade de planejar passos (ex: Chain of Thought, ReAct).

## Frameworks de Orquestração
- **LangChain & LangGraph**: Focados na construção de cadeias de execução (chains) e grafos de estado para gerenciar o fluxo de agentes cíclicos e complexos.
- **CrewAI**: Focado em criar "equipes" de agentes autônomos que assumem papéis específicos (ex: Pesquisador, Escritor, Revisor) e delegam tarefas entre si.
- **Microsoft AutoGen**: Permite a criação de sistemas multi-agentes que conversam entre si para resolver tarefas, com forte suporte a execução de código.

## Padrões de Orquestração
- **Sequential**: Agentes processam a informação em uma pipeline reta (Agente A passa para Agente B).
- **Hierarchical**: Um agente "Gerente" recebe a tarefa e delega sub-tarefas para agentes "Trabalhadores", compilando o resultado final.
- **Collaborative/Chat**: Agentes debatem um problema em um formato de chat até chegarem a um consenso.
