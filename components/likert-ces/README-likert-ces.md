# 📊 Likert CES

O **Likert CES** é um componente responsável pelo recebimento e processamento assíncrono de avaliações de satisfação.

A arquitetura foi desenhada utilizando serviços gerenciados da AWS, buscando principalmente:

* ⚡ Desacoplamento entre entrada e processamento
* 📬 Processamento assíncrono
* 📈 Escalabilidade
* 🛡️ Segurança
* 🔄 Resiliência
* 📊 Observabilidade
* ☁️ Alta disponibilidade

O componente possui **duas alternativas de execução utilizando Amazon ECS**:

1. 🖥️ **Amazon ECS com EC2**
2. ☁️ **Amazon ECS com AWS Fargate**

O fluxo funcional da solução permanece praticamente o mesmo entre as duas arquiteturas. A principal diferença está na forma como a infraestrutura responsável pela execução das **ECS Tasks** é provisionada e administrada.

---

# 🏗️ Visão geral da arquitetura

O fluxo principal pode ser representado da seguinte maneira:

```text
                        👤 Cliente
                            │
                            ▼
                     🌐 Route 53
                            │
                            ▼
                    🚪 API Gateway
                            │
                            ▼
                    ⚡ Lambda Producer
                            │
                            ▼
                       📬 Amazon SQS
                            │
                    ┌───────┴───────┐
                    │               │
                    ▼               ▼
              🐳 ECS Service     ⚠️ DLQ
                    │
                    ▼
                 ECS Tasks
                    │
                    ▼
               🗄️ Amazon Aurora
```

Serviços complementares apoiam a arquitetura:

```text
🔐 Secrets Manager
👤 IAM Roles
📜 CloudTrail
📊 CloudWatch
🔒 VPC Endpoint
```

---

# 🔄 Fluxo End-to-End

## 0️⃣ Resolução do domínio

O **Amazon Route 53** é responsável pela resolução DNS.

```text
Cliente
   │
   │ Resolve domínio
   ▼
Route 53
   │
   ▼
Endpoint da API
```

O Route 53 informa ao cliente onde a API está disponível.

Após a resolução do domínio, a comunicação acontece diretamente com o endpoint disponibilizado pelo **Amazon API Gateway**.

---

## 1️⃣ Entrada da requisição

O **Amazon API Gateway** funciona como a porta de entrada da arquitetura.

Sua responsabilidade é:

* receber a requisição;
* aplicar os controles de acesso;
* expor a API de forma controlada;
* encaminhar a chamada para a Lambda Producer.

Exemplo:

```http
POST /pesquisas
```

Uma aplicação envia uma avaliação contendo a nota de satisfação do cliente.

```text
Cliente
   │
   ▼
API Gateway
```

---

# 🔐 Acesso à API

A estratégia de segurança depende de onde a API será consumida.

### Dentro da mesma VPC

Pode ser utilizado um **API Gateway privado**, acessível através de um **VPC Endpoint**.

```text
Aplicação
    │
    ▼
VPC Endpoint
    │
    ▼
Private API Gateway
```

Isso permite manter o tráfego dentro da infraestrutura privada da AWS.

### Fora da VPC

Caso a API seja exposta para consumidores externos à VPC, deve ser utilizado um mecanismo de autenticação e autorização.

Exemplos:

* Amazon Cognito
* Lambda Authorizer
* outros mecanismos de identidade compatíveis com a solução

---

## 2️⃣ Lambda Producer

A **Lambda Producer** recebe a requisição encaminhada pelo API Gateway.

Sua responsabilidade é realizar operações leves antes de publicar o evento para processamento assíncrono.

Exemplos:

* validação da requisição;
* transformação do payload;
* geração de identificadores;
* publicação da mensagem.

```text
API Gateway
     │
     ▼
Lambda Producer
     │
     ▼
Amazon SQS
```

Por exemplo, uma avaliação pode receber informações adicionais como:

```text
eventId
correlationId
```

Após publicar a mensagem na fila, o processamento síncrono termina.

A API pode então retornar:

```http
HTTP 202 Accepted
```

Isso significa que a requisição foi aceita e será processada de maneira assíncrona.

---

## 3️⃣ Amazon SQS

O **Amazon SQS** desacopla o recebimento da requisição do processamento realizado pela aplicação.

```text
Lambda Producer
      │
      ▼
   Amazon SQS
      │
      ▼
 ECS Consumer
```

A mensagem permanece armazenada na fila até que uma Task do ECS esteja disponível para processá-la.

Essa abordagem permite absorver variações de carga sem obrigar o processamento da aplicação a acontecer na mesma velocidade em que as requisições chegam.

---

## 4️⃣ Dead Letter Queue — DLQ

Mensagens que não puderem ser processadas corretamente após determinada quantidade de tentativas podem ser encaminhadas para uma **Dead Letter Queue**.

```text
Amazon SQS
    │
    │ falhas sucessivas
    ▼
   DLQ
```

A DLQ funciona como uma área de isolamento para mensagens problemáticas.

> ⚠️ A DLQ não realiza automaticamente o reprocessamento da mensagem.

Ela permite que a equipe investigue o problema e posteriormente defina uma estratégia de correção ou reprocessamento.

---

## 5️⃣ VPC Endpoint

O **VPC Endpoint** permite que recursos dentro da VPC acessem determinados serviços AWS de maneira privada.

```text
VPC
 │
 ▼
VPC Endpoint
 │
 ▼
Serviço AWS
```

Isso evita que determinadas comunicações precisem trafegar pela Internet pública.

Pode ser utilizado, por exemplo, para comunicação com serviços como:

* Amazon SQS
* AWS Secrets Manager
* Amazon S3

---

# 🐳 Processamento com Amazon ECS

A aplicação responsável pelo processamento das mensagens é executada dentro de um **Amazon ECS Cluster**.

Os principais conceitos são:

### ECS Cluster

Ambiente lógico utilizado para organizar e executar workloads containerizados.

### ECS Service

Mantém a quantidade desejada de Tasks em execução e gerencia:

* inicialização;
* substituição;
* recuperação;
* deployments.

### Task Definition

Define o modelo de execução da aplicação.

Por exemplo:

```text
Container
CPU
Memória
Imagem
Variáveis
IAM Role
Configurações de execução
```

### Task

É uma instância em execução de uma **Task Definition**.

```text
Task Definition
      │
      ├── Task 1
      ├── Task 2
      └── Task N
```

As Tasks consomem as mensagens disponíveis no Amazon SQS e executam o processamento da avaliação.

---

# 🖥️ Arquitetura 1 — ECS com EC2

Na primeira alternativa, o ECS utiliza **instâncias Amazon EC2 como capacidade computacional**.

```text
                    ECS Cluster
                        │
                 ECS Service
                        │
                 Task Definition
                        │
              ┌─────────┴─────────┐
              ▼                   ▼
           Task 1               Task 2
              │                   │
              ▼                   ▼
            EC2 #1              EC2 #2
```

Nesse modelo, a infraestrutura possui também:

```text
Launch Template
      │
      ▼
Auto Scaling Group
      │
      ▼
EC2 Instances
      │
      ▼
ECS Tasks
```

## Launch Template

Define como as instâncias EC2 utilizadas pelo cluster devem ser criadas.

Pode definir configurações como:

* tipo da instância;
* AMI;
* configurações de rede;
* Security Groups;
* IAM Instance Profile;
* parâmetros de inicialização.

## Auto Scaling Group

Mantém e ajusta a quantidade de instâncias EC2 disponíveis para o cluster.

```text
Carga aumenta
     │
     ▼
Auto Scaling Group
     │
     ▼
Mais EC2
```

Neste modelo existe uma responsabilidade maior sobre a infraestrutura computacional utilizada pelo ECS.

---

# ☁️ Arquitetura 2 — ECS com AWS Fargate

Na segunda alternativa, o componente utiliza **AWS Fargate**.

```text
                    ECS Cluster
                        │
                  ECS Service
                        │
                 Task Definition
                        │
                     Fargate
                        │
              ┌─────────┴─────────┐
              ▼                   ▼
           Task 1               Task 2
```

Nesse modelo não é necessário administrar diretamente:

```text
❌ Launch Template
❌ Auto Scaling Group de EC2
❌ Instâncias EC2
```

O AWS Fargate provisiona a infraestrutura computacional necessária para executar as Tasks.

```text
ECS Service
     │
     ▼
Task Definition
     │
     ▼
AWS Fargate
     │
     ▼
ECS Tasks
```

A equipe continua responsável pela definição dos recursos necessários para a Task, como CPU e memória, enquanto a AWS administra a infraestrutura subjacente.

---

# ⚖️ ECS com EC2 × ECS com Fargate

As duas arquiteturas executam essencialmente a **mesma aplicação e o mesmo fluxo de negócio**.

A principal diferença está na administração da capacidade computacional.

| Característica                    | ECS + EC2      | ECS + Fargate |
| --------------------------------- | -------------- | ------------- |
| ECS Cluster                       | ✅              | ✅             |
| ECS Service                       | ✅              | ✅             |
| Task Definition                   | ✅              | ✅             |
| ECS Tasks                         | ✅              | ✅             |
| Gerenciamento de EC2              | ✅ Equipe       | ❌ AWS         |
| Launch Template                   | ✅              | ❌             |
| Auto Scaling Group de EC2         | ✅              | ❌             |
| Controle da infraestrutura        | Maior          | Menor         |
| Esforço operacional               | Maior          | Menor         |
| Provisionamento da infraestrutura | Equipe/AWS EC2 | AWS Fargate   |

De forma simplificada:

```text
ECS + EC2

Aplicação
   ↓
ECS
   ↓
Tasks
   ↓
EC2
   ↓
Infraestrutura administrada pela equipe
```

Enquanto:

```text
ECS + Fargate

Aplicação
   ↓
ECS
   ↓
Tasks
   ↓
Fargate
   ↓
Infraestrutura administrada pela AWS
```

---

## 6️⃣ Processamento da mensagem

Uma Task disponível no ECS consome a mensagem do Amazon SQS.

```text
Amazon SQS
    │
    ▼
ECS Service
    │
    ▼
ECS Task
```

A Task executa as regras de negócio associadas ao processamento da avaliação.

Quando necessário, informações sensíveis podem ser recuperadas através do **AWS Secrets Manager**.

---

## 7️⃣ Persistência — Amazon Aurora

Após o processamento, os dados são persistidos no **Amazon Aurora**.

```text
ECS Task
   │
   ▼
Amazon Aurora
```

O Aurora fornece um banco de dados relacional gerenciado e compatível com:

* PostgreSQL
* MySQL

Ele é utilizado pela aplicação para armazenamento e consulta dos dados processados.

---

## 8️⃣ Observabilidade — Amazon CloudWatch

O **Amazon CloudWatch** é utilizado para observabilidade da solução.

```text
Aplicação / AWS Services
          │
          ▼
      CloudWatch
```

Pode concentrar:

* 📄 Logs
* 📊 Métricas
* 🚨 Alarmes
* 🔎 Monitoramento
* 📈 Indicadores de saúde da aplicação

Isso permite acompanhar tanto a infraestrutura quanto o comportamento da aplicação.

---

# 🔐 Serviços compartilhados

A arquitetura também utiliza serviços AWS que atendem aspectos transversais da solução.

## 🔑 AWS Secrets Manager

Responsável pelo gerenciamento seguro de informações sensíveis utilizadas pela aplicação.

Exemplos:

* credenciais;
* secrets;
* tokens;
* configurações sensíveis.

---

## 👤 IAM Roles

Define as permissões utilizadas pelos diferentes componentes.

Por exemplo:

```text
Lambda
  ↓
IAM Role
  ↓
Permissão para publicar no SQS
```

ou:

```text
ECS Task
  ↓
IAM Role
  ↓
SQS / Secrets Manager / outros serviços
```

A arquitetura deve seguir o princípio de **Least Privilege**, concedendo apenas as permissões necessárias para cada componente.

---

## 📜 AWS CloudTrail

O **AWS CloudTrail** fornece rastreabilidade das ações realizadas sobre os recursos AWS.

Ele auxilia principalmente em:

* auditoria;
* segurança;
* investigação;
* governança.

---

# 🔄 Fluxo completo

A visão simplificada End-to-End da solução é:

```text
0. Route 53
      │
      ▼
1. API Gateway
      │
      ▼
2. Lambda Producer
      │
      ▼
3. Amazon SQS
      │
      ├──────────────► DLQ
      │                 │
      │                 └── mensagens com falha
      │
      ▼
4. VPC Endpoint / comunicação privada
      │
      ▼
5. Amazon ECS
      │
      ├── EC2
      │      ou
      └── Fargate
      │
      ▼
6. ECS Task processa a mensagem
      │
      ▼
7. Amazon Aurora
      │
      ▼
8. CloudWatch / Observabilidade
```

---

# 🗺️ Diagramas

Este componente possui duas versões da arquitetura.

## 🖥️ ECS utilizando EC2

```text
architecture/
└── infra-likert-y-ces-ec2.drawio
```

Nesta versão, a capacidade do ECS é fornecida por instâncias EC2 administradas através de **Launch Template** e **Auto Scaling Group**.

---

## ☁️ ECS utilizando AWS Fargate

```text
architecture/
└── infra-likert-y-ces-fargate.drawio
```

Nesta versão, a capacidade computacional necessária para execução das Tasks é fornecida pelo **AWS Fargate**, eliminando a necessidade de administração direta das instâncias EC2.

---

# 💡 Princípios arquiteturais

A solução foi construída considerando alguns princípios importantes:

```text
              Likert CES
                  │
       ┌──────────┼──────────┐
       ▼          ▼          ▼
  Desacoplamento Escala   Resiliência
       │          │          │
       └──────────┼──────────┘
                  ▼
             Observabilidade
                  │
                  ▼
               Segurança
```

### 📬 Desacoplamento

SQS separa o recebimento da requisição do processamento da aplicação.

### ⚡ Assincronismo

A API não precisa aguardar o processamento completo da avaliação.

### 📈 Escalabilidade

A camada de processamento pode aumentar ou diminuir sua capacidade conforme a quantidade de mensagens e a demanda da aplicação.

### 🔄 Resiliência

SQS e DLQ ajudam a evitar perda de mensagens e permitem tratar falhas de processamento.

### 🔐 Segurança

IAM Roles, Secrets Manager, VPC Endpoint e mecanismos de autenticação da API limitam o acesso aos recursos.

### 📊 Observabilidade

CloudWatch fornece métricas, logs e alarmes para acompanhamento da solução.

---

# 🚀 Evolução

As duas arquiteturas representam alternativas válidas de execução do componente.

A escolha entre **ECS com EC2** e **ECS com Fargate** deve considerar fatores como:

* custo;
* volume e previsibilidade da carga;
* necessidade de controle da infraestrutura;
* esforço operacional;
* estratégia de escalabilidade;
* requisitos específicos do workload.

> **A arquitetura funcional permanece a mesma. O que muda é principalmente quem administra a capacidade computacional utilizada pelas ECS Tasks: a equipe através de EC2 ou a AWS através do Fargate.**
