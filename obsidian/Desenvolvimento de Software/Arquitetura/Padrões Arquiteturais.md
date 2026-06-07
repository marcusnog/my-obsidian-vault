# Padrões Arquiteturais

Os padrões arquiteturais são soluções gerais e reutilizáveis para problemas comuns na arquitetura de software.

## 1. Clean Architecture (Arquitetura Limpa)
Criada por Robert C. Martin (Uncle Bob), foca na separação de responsabilidades e independência de frameworks, banco de dados e UI.
- **Domínio no centro**: As regras de negócio não dependem de nada externo.
- **Camadas**: Entidades, Casos de Uso, Adaptadores de Interface, Frameworks/Drivers.
- **Regra de Dependência**: As dependências sempre apontam para dentro (do nível mais baixo para o mais alto de abstração).

## 2. Hexagonal Architecture (Ports and Adapters)
Desenvolvida por Alistair Cockburn, permite que uma aplicação seja guiada igualmente por usuários, programas, testes automatizados ou scripts de lote, e seja desenvolvida e testada isoladamente de seus dispositivos e bancos de dados em tempo de execução.
- **Portas**: Interfaces que definem a comunicação com o core da aplicação.
- **Adaptadores**: Implementações concretas das portas (ex: banco de dados, API REST, UI).

## 3. Microserviços
A arquitetura de microserviços estrutura a aplicação como uma coleção de serviços fracamente acoplados.
- **Vantagens**: Escalabilidade independente, deploys isolados, flexibilidade tecnológica.
- **Desvantagens**: Complexidade operacional, desafios em transações distribuídas (necessidade de padrões como Saga), latência de rede.

## 4. Monolito
Uma aplicação unificada onde todas as regras de negócio, interfaces e acessos a dados estão no mesmo projeto e executáveis.
- **Vantagens**: Simplicidade inicial, fácil de testar, deploy único.
- **Desvantagens**: Difícil de escalar partes específicas, tempo de compilação longo, forte acoplamento com o crescimento da base de código.

## 5. Event-Driven Architecture (Orientada a Eventos)
Um padrão onde a produção, detecção e consumo de eventos move a aplicação.
- Componentes reagem a eventos emitidos por outros componentes, reduzindo o acoplamento direto.
- Usa Message Brokers como RabbitMQ, Kafka, ou AWS SQS.
