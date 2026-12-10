# Postgres como banco e fila, Drizzle como adaptador, api e worker separados

Um único Postgres guarda os dados e a fila de jobs (pg-boss). Assim, o job de publicar, gerar ou coletar é enfileirado na mesma transação que grava o estado que o motiva: não existe Rascunho aprovado sem job de publicação, nem job apontando para um Rascunho que não foi gravado. O Drizzle é só o adaptador de persistência por trás dos repositórios, com um `schema.ts` por bounded context. Isso mantém cada tabela dentro do contexto dono, sem chave estrangeira entre contextos. A mesma imagem roda dois processos que nunca se chamam: a `api` (HTTP, inclusive webhooks de terceiros) só lê estado e enfileira jobs, e o `worker` (sem porta) executa os handlers declarados na `infrastructure/` de cada contexto.

## Considered Options

- **BullMQ + Redis**: rejeitado porque o enfileiramento não seria transacional com o Postgres e porque traria um serviço a mais para operar, sem ganho no volume de um usuário único.
- **`@nestjs/schedule` + tabela própria**: rejeitado porque atraso, retentativa com backoff, deduplicação e fila de mortos teriam de ser escritos à mão.
- **Prisma**: um schema e um client gerado únicos para todos os contextos diluiriam a posse das tabelas por contexto.
- **TypeORM**: as entidades com decorators puxam a entidade de domínio para dentro do ORM, contra o modelo de domínio em classes puras.

## Consequences

- O pg-boss entra na lista fechada do `src/shared/`, ao lado da conexão com o banco. Os nomes das filas e os handlers pertencem a cada contexto.
- As migrações (`drizzle-kit migrate`) rodam num passo de deploy separado, antes de subir `api` e `worker`, e não no boot da aplicação.
- Os horários são gravados em UTC; os crons do pg-boss e a interface usam `America/Sao_Paulo`.
