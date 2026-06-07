# Containers e Orquestração

Containers são unidades executáveis de software onde o código da aplicação é empacotado, junto com suas bibliotecas e dependências.

## Docker
- **Imagens**: Um template de leitura que contém instruções para criar um container.
- **Containers**: Uma instância rodando de uma imagem. É isolado do sistema hospedeiro.
- **Dockerfile**: Um arquivo de texto com as instruções necessárias para construir uma imagem.
- **Docker Compose**: Uma ferramenta para definir e rodar aplicações multi-container usando um arquivo YAML.

## Orquestração de Containers
Quando a aplicação cresce para dezenas ou centenas de containers, torna-se necessário gerenciar seu ciclo de vida (deploy, escalabilidade, redes, falhas).

### Kubernetes (K8s)
O padrão da indústria para orquestração de containers.
- **Pods**: A menor unidade no Kubernetes. Um pod pode conter um ou mais containers que compartilham a mesma rede e armazenamento.
- **Deployments**: Gerenciam a criação e escalabilidade dos Pods, garantindo que o número desejado de réplicas esteja sempre rodando.
- **Services**: Expõem um Deployment para a rede (interna ou externa), atuando como um Load Balancer para os Pods que frequentemente mudam de IP.
- **Namespaces**: Permitem dividir o cluster virtualmente.

### Benefícios da Orquestração
- **Self-healing**: Reinicia containers que falham, substitui e reagenda containers quando os nós morrem.
- **Service Discovery & Load Balancing**: O orquestrador expõe os containers usando um nome DNS ou IP, distribuindo o tráfego de rede para garantir estabilidade.
- **Rollouts e Rollbacks Automáticos**: Atualiza aplicações gradualmente sem tempo de inatividade.
