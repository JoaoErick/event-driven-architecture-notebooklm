# 📚 Mastering Event-Driven Architecture and Microservices Scaling

> [**Notebook**](https://notebooklm.google.com/notebook/50d147c4-a87d-433c-a4d5-9c6ba14d93e5) desenvolvido para consolidar conhecimentos sobre Arquitetura Orientada a Eventos (EDA), mensageria e escalabilidade de microsserviços.

## 🎯 Objetivos

Este projeto tem como objetivo utilizar o **NotebookLM** como ferramenta de estudo ativo para aprofundar conhecimentos em Arquitetura Orientada a Eventos (Event-Driven Architecture - EDA), entendendo seus benefícios, principais padrões de mensageria e como projetar microsserviços escaláveis e resilientes.

Durante o estudo foram explorados conceitos como:

- Arquitetura Orientada a Eventos (EDA)
- Comunicação síncrona x assíncrona
- RabbitMQ
- Apache Kafka
- Redis Pub/Sub
- AWS SNS
- AWS SQS
- Fanout Pattern
- Escalabilidade de microsserviços
- Resiliência e desacoplamento

---

# 📖 Fontes utilizadas

As seguintes fontes foram utilizadas como base para alimentar o NotebookLM.

## Artigos

- AWS — O que é Event-Driven Architecture
- IBM — O que é Arquitetura Baseada em Eventos
- Akamai — Arquitetura Orientada por Eventos
- AWS — RabbitMQ vs Kafka
- DataCamp — SQS vs SNS
- Medium — Artigos relacionados à arquitetura de microsserviços

## Cursos e vídeos

- Arquitetura Orientada a Eventos | O Guia Completo para Escalar Microsserviços
- Integração entre Sistemas: Kafka vs RabbitMQ
- Mensageria com Java: RabbitMQ e Kafka (Alura)
- System Design: Escalando uma Arquitetura do Zero ao Primeiro Milhão de Usuários

---

# 🤖 Engenharia de Prompts

Durante o estudo foram elaboradas perguntas para explorar o conhecimento sintetizado pelo NotebookLM.

## Prompt 1

> Quais as principais limitações do protocolo HTTP em microsserviços?

### Principais aprendizados

- Comunicação síncrona aumenta a latência.
- Threads ficam bloqueadas aguardando resposta.
- Alto acoplamento entre serviços.
- Falhas em cascata.
- Dificuldade de escalabilidade.
- Auto Scaling não resolve gargalos imediatos.

---

## Prompt 2

> Como funciona a arquitetura orientada a eventos para microsserviços?

### Principais aprendizados

A arquitetura orientada a eventos funciona através de três componentes principais:

- Publisher (Produtor)
- Broker (RabbitMQ, Kafka, SNS, EventBridge)
- Consumer (Consumidor)

Ao invés de um microsserviço chamar diretamente outro via HTTP, ele apenas publica um evento.

Os demais serviços reagem ao evento quando necessário.

Benefícios:

- Baixo acoplamento
- Alta disponibilidade
- Processamento paralelo
- Resiliência
- Escalabilidade

---

## Prompt 3

> Como escolher entre RabbitMQ, Kafka e Redis?

### Resumo

### RabbitMQ

Ideal para:

- Filas de tarefas
- Integração entre sistemas
- Garantia de entrega
- Prioridade de mensagens

### Kafka

Ideal para:

- Big Data
- Event Streaming
- Event Sourcing
- Milhões de eventos por segundo
- Replay de mensagens

### Redis

Ideal para:

- Baixíssima latência
- Mensagens em tempo real
- Cache
- Dados temporários

---

## Prompt 4

> O que é AWS SNS e SQS?

### SNS

- Modelo Pub/Sub
- Push
- Muitos consumidores
- Baixa latência
- Sem persistência

### SQS

- Filas
- Pull
- Persistência
- Retry
- Dead Letter Queue
- Processamento em lote

---

## Prompt 5

> Como implementar o padrão Fanout usando SNS e SQS?

### Fluxo

```
Aplicação
      │
      ▼
   SNS Topic
      │
 ┌────┼─────┐
 ▼    ▼     ▼
SQS1 SQS2 SQS3
 │     │     │
 ▼     ▼     ▼
Email PDF Estatísticas
```

Cada consumidor trabalha de forma independente e processa apenas sua fila.

---

# 🩹 Troubleshooting (Cicatrizes)

Durante a utilização do NotebookLM alguns desafios surgiram.

## Desafio 1

As primeiras perguntas retornavam respostas muito genéricas.

### Solução

Utilizar perguntas específicas sobre:

- arquitetura
- padrões
- comparações
- cenários reais

---

## Desafio 2

Grande volume de informações.

### Solução

Dividir os estudos por temas:

- EDA
- RabbitMQ
- Kafka
- SNS
- SQS
- Fanout

---

## Desafio 3

Comparação entre tecnologias.

### Solução

Criar prompts comparativos.

Exemplo:

> Compare Kafka, RabbitMQ e Redis mostrando vantagens, desvantagens e casos de uso.

---

# 📒 Miniguia de Estudos

## O que é Event-Driven Architecture

É um modelo arquitetural onde os sistemas se comunicam através de eventos em vez de chamadas diretas entre serviços.

Cada serviço reage apenas aos eventos do seu interesse.

---

## Comunicação HTTP x EDA

| HTTP | Event-Driven |
|-------|--------------|
| Síncrona | Assíncrona |
| Alto acoplamento | Baixo acoplamento |
| Alta latência | Processamento paralelo |
| Falhas em cascata | Alta resiliência |
| Escalabilidade limitada | Alta escalabilidade |

---

## RabbitMQ

Ideal para:

- filas
- processamento assíncrono
- integração entre microsserviços
- garantia de entrega

---

## Kafka

Ideal para:

- Big Data
- Streaming
- Event Sourcing
- Auditoria
- Replay de eventos

---

## Redis Pub/Sub

Ideal para:

- comunicação extremamente rápida
- cache
- mensagens temporárias

---

## AWS SNS

Modelo:

Publisher → Topic → Subscribers

Características:

- Push
- Pub/Sub
- Milhões de assinantes
- Sem persistência

---

## AWS SQS

Características:

- Filas persistentes
- Pull
- Retry
- Dead Letter Queue
- FIFO
- Standard Queue

---

## Fanout Pattern

Fluxo:

```
Sistema

     │

     ▼

SNS Topic

 ├──────────────► SQS Email

 ├──────────────► SQS Estatísticas

 ├──────────────► SQS Processamento

 └──────────────► Lambda
```

Permite distribuir um único evento para vários consumidores independentes.

---

# 📚 Glossário

**EDA (Event-Driven Architecture)**

Arquitetura baseada em eventos.

**Publisher**

Serviço que publica eventos.

**Consumer**

Serviço que consome eventos.

**Broker**

Intermediário responsável pela distribuição das mensagens.

**Queue**

Fila de mensagens.

**Topic**

Canal de publicação utilizado em sistemas Pub/Sub.

**Dead Letter Queue**

Fila utilizada para armazenar mensagens que falharam após várias tentativas.

**Retry**

Nova tentativa automática de processamento.

**Fanout**

Distribuição de um evento para múltiplos consumidores.

**Event Streaming**

Fluxo contínuo de eventos.

**Event Sourcing**

Persistência do histórico completo dos eventos.

---

# 💡 Prompts reutilizáveis

Durante futuras revisões, estes prompts podem ser reutilizados:

- Explique Event-Driven Architecture como se eu fosse um desenvolvedor júnior.
- Compare RabbitMQ, Kafka e Redis em uma tabela.
- Quando devo utilizar SNS e quando utilizar SQS?
- Quais problemas o HTTP apresenta em arquiteturas distribuídas?
- Explique o padrão Fanout utilizando um exemplo de e-commerce.
- Quais são os principais padrões utilizados em microsserviços orientados a eventos?
- Como evitar falhas em cascata em uma arquitetura distribuída?
- Mostre um fluxo completo de processamento utilizando SNS + SQS + Lambda.

---

# 🚀 Conclusão

O NotebookLM mostrou-se uma excelente ferramenta para transformar diversas fontes de estudo em um material organizado e interativo. A possibilidade de realizar perguntas específicas, comparar tecnologias e consolidar o conhecimento acelerou significativamente o aprendizado sobre Arquitetura Orientada a Eventos e escalabilidade de microsserviços.

Além de servir como guia de estudos, este material também funciona como referência para consultas futuras durante projetos envolvendo sistemas distribuídos.

---

## 🛠 Tecnologias

- Google NotebookLM
- GitHub
- Markdown

---

## 📄 Licença

Projeto desenvolvido para fins educacionais durante os desafios da **Digital Innovation One (DIO)**.
