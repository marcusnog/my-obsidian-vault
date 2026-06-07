# Princípios SOLID

O acrônimo SOLID representa cinco princípios da programação orientada a objetos que facilitam a criação de softwares compreensíveis, flexíveis e fáceis de manter.

## S - Single Responsibility Principle (Princípio da Responsabilidade Única)
*Uma classe deve ter apenas um motivo para mudar.*
Isso significa que cada classe, módulo ou função deve ter responsabilidade sobre apenas uma parte da funcionalidade fornecida pelo software.

## O - Open/Closed Principle (Princípio do Aberto/Fechado)
*Entidades de software devem estar abertas para extensão, mas fechadas para modificação.*
Você deve ser capaz de adicionar novos comportamentos a um sistema estendendo as classes existentes (usando herança ou interfaces) sem precisar alterar o código que já funciona.

## L - Liskov Substitution Principle (Princípio da Substituição de Liskov)
*Objetos de uma classe derivada devem poder substituir objetos da classe base sem interromper a aplicação.*
Uma subclasse deve sobrescrever os métodos da superclasse de forma que não quebre a funcionalidade, mantendo os contratos esperados.

## I - Interface Segregation Principle (Princípio da Segregação de Interfaces)
*Muitas interfaces específicas são melhores que uma interface única e genérica.*
Nenhum cliente deve ser forçado a depender de métodos que não utiliza. Crie interfaces menores e mais coesas.

## D - Dependency Inversion Principle (Princípio da Inversão de Dependência)
*Dependa de abstrações, não de implementações concretas.*
1. Módulos de alto nível não devem depender de módulos de baixo nível. Ambos devem depender de abstrações.
2. Abstrações não devem depender de detalhes. Detalhes devem depender de abstrações.
