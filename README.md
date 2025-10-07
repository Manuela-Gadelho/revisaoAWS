🧠 1. AWS Lambda (Serverless Computing)
🔹 Conceito:

O AWS Lambda permite executar funções sem gerenciar servidores.
Você apenas escreve o código, define gatilhos (triggers) e a AWS cuida do provisionamento, escalabilidade e execução.

🔹 Características:

Serverless: não precisa configurar nem manter servidores.

Escalabilidade automática: cria instâncias conforme o número de requisições.

Custo por uso: paga apenas pelo tempo de execução e número de invocações.

Linguagens suportadas: Python, Node.js, Java, Go, C#, etc.

🔹 Exemplo:

Um Lambda é acionado quando um arquivo é enviado ao S3, processa o conteúdo (por exemplo, redimensiona uma imagem) e salva o resultado em outro bucket.

🔹 Integrações comuns:

S3 (gatilho para upload de arquivos)

API Gateway (para criar APIs serverless)

DynamoDB Streams (processamento de eventos)

SNS/SQS (consumo de mensagens assíncronas)

💬 2. AWS SNS (Simple Notification Service)
🔹 Conceito:

O SNS é um serviço de mensagens do tipo pub/sub (publicar e assinar).
Um produtor envia uma mensagem a um tópico, e todos os assinantes desse tópico recebem a mensagem.

🔹 Características:

Comunicação assíncrona.

Suporte a vários protocolos: e-mail, SMS, HTTP/S, Lambda, SQS.

Alta disponibilidade e escalabilidade.

Entrega imediata aos assinantes.

🔹 Exemplo:

Um sistema de e-commerce publica no tópico SNS “Pedidos” quando um pedido é criado →
os assinantes (um Lambda que processa o pagamento e outro que envia e-mail) recebem a notificação.

📩 3. AWS SQS (Simple Queue Service)
🔹 Conceito:

O SQS é um serviço de filas de mensagens.
Mensagens são armazenadas temporariamente até que consumidores as processem.

🔹 Características:

Comunicação assíncrona desacoplada entre componentes.

Evita perda de mensagens e garante entrega.

Tipos de filas:

Standard Queue: throughput ilimitado, pode entregar mensagens mais de uma vez (eventualmente duplicadas).

FIFO Queue: garante ordem e entrega única (exactly-once).

🔹 Exemplo:

Um sistema envia pedidos para uma fila SQS.
Várias instâncias de um worker (por exemplo, ECS) consomem as mensagens uma a uma para processar os pedidos.

🧩 SNS x SQS:
| Característica | SNS                                     | SQS                                      |
| -------------- | --------------------------------------- | ---------------------------------------- |
| Tipo de modelo | Publicação/Assinatura (Pub/Sub)         | Fila (Ponto a ponto)                     |
| Entrega        | Em tempo real para múltiplos assinantes | Armazena até ser consumida               |
| Consumidores   | Múltiplos                               | Normalmente único por mensagem           |
| Uso comum      | Notificações, fan-out de eventos        | Processamento assíncrono, desacoplamento |

🐳 4. AWS ECS (Elastic Container Service)
🔹 Conceito:

O ECS é um serviço de orquestração de containers totalmente gerenciado pela AWS.
Permite executar, escalar e gerenciar containers Docker.

🔹 Características:

Suporte a dois modos:

EC2 Launch Type → você gerencia as instâncias EC2.

Fargate Launch Type → serverless para containers (sem EC2).

Integra-se com ECR (registro de imagens Docker da AWS).

Escalabilidade automática.

🔹 Exemplo:

Você cria um cluster ECS rodando containers com sua API em Node.js, e o ECS escala automaticamente de 2 para 10 containers conforme a demanda.

☸️ 5. AWS EKS (Elastic Kubernetes Service)
🔹 Conceito:

O EKS é o serviço gerenciado da AWS para Kubernetes.
Permite rodar clusters Kubernetes sem precisar instalar e manter o plano de controle.

🔹 Características:

Gerencia automaticamente o control plane do Kubernetes.

Compatível com ferramentas e manifests Kubernetes nativos (kubectl, Helm).

Pode usar EC2 ou Fargate para os nodes.

Mais flexível e padronizado que o ECS (multi-cloud friendly).

🔹 Exemplo:

Você implanta microserviços com pods Kubernetes em um cluster EKS, usando Auto Scaling e balanceamento de carga com o ALB (Application Load Balancer).

🧩 ECS x EKS:
| Característica           | ECS                  | EKS                                  |
| ------------------------ | -------------------- | ------------------------------------ |
| Baseado em               | Docker nativo da AWS | Kubernetes                           |
| Complexidade             | Menor                | Maior                                |
| Controle e flexibilidade | Limitado             | Total via Kubernetes                 |
| Multi-cloud              | Não                  | Sim                                  |
| Ideal para               | Apps 100% AWS        | Apps multi-cloud ou já em Kubernetes |

🔄 6. AWS Step Functions
🔹 Conceito:

O AWS Step Functions permite orquestrar fluxos de trabalho (workflows) compostos por múltiplos serviços AWS, como Lambda, ECS, DynamoDB etc.

🔹 Características:

Criação de máquinas de estado (state machines).

Coordena execução sequencial ou paralela de tarefas.

Integração nativa com Lambda, SNS, SQS, ECS, EKS, entre outros.

Facilita automação e visibilidade do fluxo.

Usa definições em JSON (Amazon States Language).

🔹 Exemplo:

Um Step Function coordena um processo de análise de imagens:

Um Lambda faz upload da imagem.

Outro Lambda analisa metadados.

Um ECS executa processamento pesado.

SNS envia uma notificação quando o processo termina.

🧭 Resumo visual
| Serviço            | Função Principal                      | Tipo                       | Exemplo prático             |
| ------------------ | ------------------------------------- | -------------------------- | --------------------------- |
| **Lambda**         | Executar código sob demanda           | Serverless                 | Processar uploads no S3     |
| **SNS**            | Notificações para múltiplos destinos  | Mensageria (Pub/Sub)       | Notificar novos pedidos     |
| **SQS**            | Fila de mensagens                     | Mensageria (Ponto a ponto) | Processar pedidos em fila   |
| **ECS**            | Orquestração de containers Docker     | Containers (AWS nativo)    | Executar API containerizada |
| **EKS**            | Orquestração Kubernetes gerenciada    | Containers (Kubernetes)    | Microserviços com pods      |
| **Step Functions** | Orquestração de fluxos entre serviços | Automação                  | Pipeline de processamento   |
