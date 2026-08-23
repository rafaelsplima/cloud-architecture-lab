# ☁️ Cloud Architecture Lab

Bem-vindo ao meu laboratório de arquiteturas.

Este repositório reúne **desenhos, estudos e documentações de arquiteturas de software e Cloud**, construídos ao longo de estudos, experimentações e experiências práticas.

A proposta é centralizar diferentes componentes e soluções arquiteturais em um único lugar, permitindo acompanhar sua evolução, decisões técnicas e funcionamento End-to-End.

---

## 🎯 Objetivo

O objetivo deste repositório é criar uma base organizada de arquiteturas que possa ser utilizada para:

* 🏗️ Estudar padrões de arquitetura
* ☁️ Explorar soluções Cloud
* 🧩 Documentar componentes e integrações
* 🔄 Visualizar fluxos End-to-End
* 📐 Registrar decisões arquiteturais
* 📚 Consolidar aprendizados
* 🚀 Evoluir continuamente soluções e desenhos

---

## 🗂️ Estrutura do repositório

Cada arquitetura é organizada por **componente**.

```text
cloud-architecture-lab/
│
├── README.md
├── .gitignore
│
└── components/
    │
    ├── likert-ces/
    │   ├── architecture/
    │   │   ├── high-level.drawio
    │   │   └── high-level.png
    │   │
    │   └── README-likert-ces.md
    │
    └── ...
```

### 📦 Components

A pasta `components` concentra os diferentes componentes e soluções arquiteturais documentados neste laboratório.

Cada componente poderá possuir:

* 🎨 Diagramas arquiteturais
* 📝 Documentação da solução
* 🔄 Fluxo End-to-End
* 🧩 Descrição dos principais componentes
* 💡 Decisões arquiteturais
* ⚖️ Trade-offs e possíveis evoluções

---

## 🏗️ Organização de uma arquitetura

A ideia central de cada componente é representar não apenas **quais tecnologias são utilizadas**, mas principalmente **como elas trabalham juntas**.

```text
                   👤 Cliente
                       │
                       ▼
                🌐 Entrada / API
                       │
                       ▼
                 🧩 Aplicação
                       │
            ┌──────────┴──────────┐
            ▼                     ▼
       📨 Integrações         🗄️ Dados
            │                     │
            └──────────┬──────────┘
                       ▼
                📊 Observabilidade
```

Os desenhos podem evoluir de uma visão mais simples e de alto nível para arquiteturas mais detalhadas.

---

## ☁️ Tecnologias e conceitos

Ao longo do repositório poderão aparecer diferentes tecnologias, serviços e padrões relacionados a:

### ☁️ Cloud

* AWS
* Serviços gerenciados
* Infraestrutura distribuída
* Alta disponibilidade
* Escalabilidade

### 🧩 Arquitetura

* Microsserviços
* APIs
* Event-Driven Architecture
* Processamento assíncrono
* Containers
* Serverless

### 🔐 Segurança

* Controle de acesso
* Gerenciamento de segredos
* Proteção de APIs
* Segurança de rede

### 📊 Observabilidade

* Logs
* Métricas
* Monitoramento
* Auditoria

---

## 🔄 Evolução contínua

Arquitetura não é algo estático.

Os desenhos e soluções presentes neste repositório podem evoluir conforme novos requisitos, conhecimentos, tecnologias e necessidades surgirem.

```text
Ideia
  ↓
Desenho
  ↓
Análise
  ↓
Decisões
  ↓
Evolução
  ↓
Nova arquitetura
```

---

## 🧪 Por que "Lab"?

Porque este repositório não representa apenas arquiteturas finais.

Ele representa um espaço para:

> 💭 Pensar
> 📐 Desenhar
> 🧪 Experimentar
> 🔎 Analisar
> 🔄 Evoluir

---

## 🚀 Cloud Architecture Lab

> **Arquiteturas evoluem. Este repositório também.**
