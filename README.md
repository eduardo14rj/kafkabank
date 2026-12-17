# kafkabank

Projeto de estudo de **Apache Kafka** com Node.js e TypeScript: uma simulação de transferências bancárias entre contas fictícias.

## Como funciona

- **Gateway (Fastify):** recebe as transferências e publica no tópico `transfers.requested`.
- **Processor:** 3 consumers no mesmo consumer group (`transfer-processor`) processam as transferências e gravam os saldos em SQLite.
  - Transferência aprovada → `transfers.completed`
  - Saldo insuficiente → `transfers.rejected`
  - Mensagem duplicada → ignorada
- **Retry e DLQ:** cada mensagem tem até 5 tentativas com espera crescente. Depois disso, vai intacta para `transfers.dlq`, com o erro, a origem (partição/offset) e o número de tentativas nos headers.
- **Painel web (React + Vite):** acompanha os eventos em tempo real via SSE.
- **Kafka UI** em `http://localhost:8080` para inspecionar tópicos e mensagens.

## Stack

`TypeScript` `Node.js` `Apache Kafka (KRaft)` `@confluentinc/kafka-javascript` `Fastify` `SQLite` `React` `Vite` `SSE` `Docker Compose`

## Como rodar

Requer Docker e Node.js.

```bash
npm install
npm --prefix web install
npm run dev                # sobe Kafka + Kafka UI, cria o tópico e inicia gateway e painel
npx tsx src/processor.ts   # em outro terminal: inicia os consumers
```

## O que pratiquei

Producer e consumer, consumer groups e partições, chave de mensagem por conta de origem, idempotência (descarte de duplicatas), retry com backoff e dead letter queue.
