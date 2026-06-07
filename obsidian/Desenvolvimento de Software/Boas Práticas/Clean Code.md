# Clean Code (Código Limpo)

O código é lido muito mais vezes do que é escrito. O código limpo foca na legibilidade e manutenibilidade.

## Nomes Significativos
- Nomes de variáveis devem revelar a sua intenção (`int diasDesdeCriacao` ao invés de `int d`).
- Nomes de classes devem ser substantivos.
- Nomes de métodos devem ser verbos.
- Evite desinformação ou abreviações obscuras.

## Funções (Métodos)
- **Pequenas**: As funções devem ser muito pequenas, preferencialmente menores que 20 linhas.
- **Fazer uma coisa só**: A função deve fazer apenas uma coisa, e deve fazê-la bem.
- **Menos argumentos possíveis**: O ideal é zero, depois um, depois dois. Três já deve ser evitado se possível.
- **Sem efeitos colaterais**: A função não deve alterar coisas que não dizem respeito ao seu propósito principal.

## Comentários
- O próprio código deve ser a documentação. Se você precisa comentar o que o código faz, o código não está limpo.
- Comentários úteis: explicações de decisões de negócio obscuras, alertas sobre consequências, comentários TODO.
- Evite comentários zumbis (código comentado que ninguém apaga).

## Formatação
- Agrupe conceitos relacionados.
- Variáveis devem ser declaradas próximas de onde são utilizadas.
- Código deve ter uma leitura fluida de cima para baixo.

## Tratamento de Erros
- Retorne Exceptions (Exceções) em vez de códigos de erro.
- Extraia os blocos `try/catch` para funções separadas para manter o corpo principal do código limpo.
