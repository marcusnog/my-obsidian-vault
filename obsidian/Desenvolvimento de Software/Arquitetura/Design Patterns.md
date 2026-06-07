# Design Patterns (Padrões de Projeto)

Design patterns são soluções típicas para problemas comuns em design de software. Eles são como plantas pré-fabricadas que você pode personalizar para resolver um problema de design recorrente em seu código.

Categorias principais (GoF - Gang of Four):

## 1. Padrões Criacionais
Fornecem mecanismos de criação de objetos que aumentam a flexibilidade e a reutilização de código existente.
- **Singleton**: Garante que uma classe tenha apenas uma instância, enquanto provê um ponto de acesso global para ela.
- **Factory Method**: Fornece uma interface para criar objetos em uma superclasse, mas permite que as subclasses alterem o tipo de objetos que serão criados.
- **Abstract Factory**: Permite a criação de famílias de objetos relacionados ou dependentes sem especificar suas classes concretas.
- **Builder**: Separa a construção de um objeto complexo de sua representação para que o mesmo processo de construção possa criar diferentes representações.

## 2. Padrões Estruturais
Explicam como montar objetos e classes em estruturas maiores, mantendo essas estruturas flexíveis e eficientes.
- **Adapter**: Permite que interfaces incompatíveis trabalhem juntas. Atua como um wrapper entre dois objetos.
- **Decorator**: Permite adicionar novos comportamentos a objetos, colocando-os dentro de objetos invólucros (wrappers) que contêm esses comportamentos.
- **Facade**: Fornece uma interface simplificada para uma biblioteca, framework ou um conjunto complexo de classes.

## 3. Padrões Comportamentais
Cuidam da comunicação eficaz e da atribuição de responsabilidades entre objetos.
- **Observer**: Permite definir um mecanismo de assinatura para notificar múltiplos objetos sobre quaisquer eventos que aconteçam com o objeto que eles estão observando.
- **Strategy**: Define uma família de algoritmos, coloca cada um deles em uma classe separada, e faz os objetos deles intercambiáveis.
- **Command**: Transforma uma solicitação em um objeto independente que contém todas as informações sobre a solicitação.
