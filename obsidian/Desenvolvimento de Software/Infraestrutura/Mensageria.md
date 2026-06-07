# Mensageria e Comunicação Assíncrona

A mensageria permite que diferentes sistemas (ou microserviços) se comuniquem de forma assíncrona, trocando dados através de mensagens.

## Conceitos Principais
- **Producer (Produtor)**: O sistema ou serviço que envia a mensagem.
- **Consumer (Consumidor)**: O sistema ou serviço que recebe e processa a mensagem.
- **Message Broker**: O intermediário que recebe as mensagens dos produtores e as roteia para os consumidores adequados.

## Vantagens
- **Desacoplamento**: O produtor não precisa saber quem é o consumidor nem se ele está online no momento do envio.
- **Tolerância a Falhas**: Se o consumidor cair, as mensagens ficam salvas na fila até que ele retorne e possa processá-las.
- **Escalabilidade**: Se a fila crescer muito, você pode adicionar mais instâncias de consumidores para processá-la mais rápido.

## Principais Ferramentas

### 1. RabbitMQ
- Baseado no protocolo AMQP.
- Foca no conceito de **Filas (Queues)** e **Exchanges** (roteadores de mensagens).
- Ideal para tarefas complexas de roteamento e casos onde uma mensagem é processada por um único consumidor (ou distribuída round-robin).

### 2. Apache Kafka
- Uma plataforma de stream de eventos distribuída.
- Foca no conceito de **Tópicos (Topics)** e **Partições**.
- As mensagens não são apagadas logo após serem lidas (persistência no disco por um tempo configurado).
- Ideal para altíssimo volume de dados, real-time analytics e arquiteturas orientadas a eventos onde múltiplos consumidores independentes leem a mesma mensagem.

### 3. SQS / SNS (AWS)
- Soluções gerenciadas da Amazon.
- **SQS (Simple Queue Service)**: Fila de mensagens para desacoplar sistemas (modelo de fila).
- **SNS (Simple Notification Service)**: Serviço de Pub/Sub para envio de mensagens a múltiplos inscritos.
