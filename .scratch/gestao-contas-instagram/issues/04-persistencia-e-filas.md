# Banco, ORM e mecanismo de agendamento

Type: grilling
Status: resolved
Blocked by: -
Map: [Gestão e crescimento de contas próprias do Instagram](../map.md)

## Question

Qual banco e ORM (ex.: Postgres + Prisma/Drizzle/TypeORM) e qual mecanismo executa publicações agendadas, geração periódica de Rascunhos e coleta diária de Retratos (ex.: BullMQ + Redis, pg-boss, cron do Nest), considerando VPS com Docker e se o worker roda separado da API.

## Answer

Registrado em [ADR 0001: Postgres como banco e fila, Drizzle como adaptador, api e worker separados](../../../docs/adr/0001-postgres-drizzle-pg-boss.md).

- **Banco**: Postgres 17 em container, com volume persistente, guardando dados e fila.
- **ORM**: Drizzle como adaptador de persistência, com um `schema.ts` por bounded context e um `drizzle.config.ts` com glob; conexão no `shared/`.
- **Jobs**: pg-boss (sem Redis). `send` com `startAfter` para publicação agendada, `retryLimit` + `retryBackoff` + `deadLetter` para falhas, `schedule` com `tz` e `key` por Conta Conectada para geração periódica e Retrato diário, `singletonKey` contra duplicidade, envio na mesma transação do estado.
- **Processos**: a mesma imagem roda `api` (HTTP, recebe webhooks, só enfileira) e `worker` (sem porta, registra os handlers da `infrastructure/` de cada contexto). Eles se comunicam só pelo Postgres.
- **Migrações**: `drizzle-kit migrate` num passo de deploy separado, antes de `api` e `worker`.
- **shared/**: o pg-boss entra na lista fechada (decisão do usuário; `instagram-increase-viewer-api/AGENTS.md` atualizado).
- **Fuso**: UTC no banco; crons e interface em `America/Sao_Paulo`.
