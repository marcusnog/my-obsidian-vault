# Engenharia de Prompt, CoT e Técnicas de Raciocínio

Engenharia de prompt é a arte e ciência de formular instruções precisas para extrair o melhor desempenho de um LLM.

## Técnicas Básicas
- **Zero-Shot Prompting**: Fazer a pergunta diretamente sem exemplos prévios.
- **Few-Shot Prompting**: Fornecer 2 a 5 exemplos no prompt para mostrar o formato ou o raciocínio esperado.

## Chain of Thought (CoT - Cadeia de Pensamento)
CoT é uma técnica onde você induz o LLM a "pensar em voz alta" passo a passo antes de dar a resposta final.
- Melhora drasticamente a performance em matemática, lógica e tarefas complexas.
- **Exemplo Simples**: Adicionar a frase *"Pense passo a passo antes de responder"* ao final do prompt (Zero-Shot CoT).

## Tree of Thoughts (ToT)
Uma evolução do CoT. O LLM explora múltiplas "ramificações" de pensamento (hipóteses). Ele avalia o progresso de cada ramificação, podendo descartar caminhos ruins e focar nos promissores (como jogar xadrez).

## ReAct (Reasoning and Acting)
Combina raciocínio (pensar sobre o que fazer) com ação (usar ferramentas).
1. **Thought**: O agente pensa sobre o que precisa descobrir.
2. **Action**: O agente decide chamar uma ferramenta (ex: `Search(query)`).
3. **Observation**: O agente recebe o resultado da ferramenta.
4. *O ciclo se repete até que ele consiga dar a resposta final.*

## Estruturação de Prompts (Boas Práticas)
- Seja claro e direto.
- Defina o **Papel** (Persona): *"Aja como um Arquiteto de Software sênior..."*
- Defina o **Formato de Saída**: *"Retorne o resultado estritamente em JSON..."*
- Forneça **Contexto** suficiente, delimitando-o claramente com tags como `<contexto> ... </contexto>`.
