# AGENTS.md

## Production data: NestJS Observe

This app reports its traces, errors, logs and metrics to [NestJS Observe](https://observe.nestjs.com) through `ObserveModule` in the root module. Its key pair comes from `OBSERVE_APP_KEY` and `OBSERVE_APP_SECRET` in `.env`, which `npx @nestjs/observe link` writes.

When a task depends on how the app behaves in production - an error users hit, a slow endpoint, a failing job, whether a release made things worse - work from that data, not from the code alone:

- The Observe MCP server answers those questions directly: errors with their traces and logs, slow operations, jobs, and what a release changed (`find_regressions`, `diff_release`). It is included on the Pro plan and above. In Claude Code: `claude mcp add observe --transport http https://observe-api.nestjs.com/mcp`, and the client opens a browser to approve. Other clients: https://www.observe.nestjs.com/documentation/mcp
- Without it, the user can open the request or error in the Observe dashboard and click **Copy agent prompt**, which hands over that page's trace, stack and logs as text.

## Modelagem DDD orientada a objetos

- Todo o backend é orientado a objetos. Entity, Aggregate Root e Value Object são **classes**, não tipos soltos nem funções sobre objetos literais.
- **Um arquivo, no máximo uma classe.**
- Só é Entity ou Aggregate Root o que tem **id**. Sem id é Value Object: imutável, comparado por valor.
- Invariantes e regras de negócio ficam nas entidades (e nos Value Objects). Fora do modelo de domínio, ficam na camada de lógica de negócio.
- **Construtor com no máximo 4 parâmetros.** Com mais de 4, receba um único objeto de props tipado (`XxxProps`). Props de entity ou aggregate é um tipo nomeado no mesmo arquivo da classe.
- **Nada sem tipagem.** Proibido `any`, `unknown` solto e objeto literal anônimo no modelo. `unknown` só na borda de entrada (Presentation), e vira tipo do domínio já na primeira validação. Dados de entrada validados viram Value Object, não `string` ou `boolean` soltos.
- **Conceito de domínio vira classe.** Se o termo está no `GLOSSARY.md` do contexto, crie-o como Value Object, Entity ou Aggregate Root, conforme ter id ou não. Não represente conceito de domínio com `string`, `number`, `boolean` ou grupo de parâmetros que andam juntos.

## Arquitetura por bounded context

Os bounded contexts (BCs) e o subdomínio de cada um ficam no `GLOSSARY-MAP.md` da raiz do workspace (`instagram-invrease-viewer/`, onde ficam as skills), que aponta um `GLOSSARY.md` por contexto em `instagram-increase-viewer-api/src/<bc>/`. O `GLOSSARY.md` é só glossário, sem detalhe de implementação. A arquitetura de cada BC segue o subdomínio de maior nível que ele contém (Core > Supporting > Generic).

| Subdomínio            | Arquitetura                                                                        |
| --------------------- | ---------------------------------------------------------------------------------- |
| Core                  | Modelo de domínio + arquitetura hexagonal                                          |
| Supporting ou Generic | **Pergunte ao usuário**: Active Record ou Transaction Script? Não escolha sozinho. |

- **Modelo de domínio (hexagonal)**: o domínio (entities, aggregates, value objects) não depende de nada; portas ficam no domínio/aplicação e adaptadores (HTTP, banco, filesystem, APIs externas) dependem delas.
- **Active Record**: `Presentation → Service Layer → Business Logic (Active Records) + Data Access`. Os Active Records são como entidades, mas integrados ao gerenciador de dados. A Service Layer só orquestra vários Active Records.
- **Transaction Script**: `Presentation → Business Logic (scripts) + Data Access`. Os scripts orquestram por si, sem Service Layer.
- As setas são a direção de dependência: camada de negócio nunca chama Presentation.
- Registre a arquitetura escolhida num ADR do contexto, em `src/<bc>/docs/adr/`.

## Pastas e módulo único por bounded context

Cada BC tem uma pasta por camada da sua arquitetura e, dentro dela, uma pasta por tipo DDD. Os nomes são em inglês e kebab-case, e uma pasta só existe quando tem arquivo. Na raiz do BC ficam apenas o módulo Nest, o `GLOSSARY.md` e o `docs/adr/`.

Cada BC tem **um único módulo Nest**, `<bc>.module.ts`, na raiz, ao lado do `GLOSSARY.md`. Módulos entre BCs não formam ciclo. Quando uma dependência fecharia um ciclo, analise primeiro mover o trecho que o causa para um contexto existente ou novo, simples, que dependa dos dois lados. `forwardRef` entre módulos só com aprovação explícita do usuário.

| Arquitetura        | Pastas                                                                                                                                                                                                                       |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Hexagonal          | `domain/{entities,value-objects,domain-services,ports,errors,events}`, `application/{services,queries}`, `adapters/<tecnologia ou BC vizinho>` (controllers e error filters em `adapters/http`)                              |
| Active Record      | `presentation/` (controllers, error filters, guards), `service-layer/`, `business-logic/{entities,value-objects,errors,events}`, `data-access/` (os `*Records`, só para onde os dados ficam guardados), `integration/` (anticorrupção para outros contextos e serviços externos), `infrastructure/` (laços periódicos) |
| Transaction Script | `presentation/`, `business-logic/` (os scripts), `data-access/` (só para onde os dados ficam guardados), `integration/` (serviços externos), `infrastructure/` (laços periódicos)                                            |

- Aggregate root fica em `entities/`. `application/queries/` guarda as portas de leitura que outros BCs consomem, junto com seus views.
- Cada tabela é lida e escrita só pelo contexto dono. Quem precisa do dado de outro contexto pede a ele, pela porta, pela query ou pelo serviço dele, e não há chave estrangeira entre contextos.
- O `src/shared/` é o núcleo compartilhado, de lista fechada (banco, fila de jobs pg-boss, relógio, validação do ambiente, envelope de erro). Nada entra nele sem decisão do usuário, ele não importa de nenhum contexto e fica fora da regra do módulo único.
- O laço periódico de um contexto (varredura, sincronização) mora na `infrastructure/` do próprio contexto e é provider do módulo único dele, nunca um módulo avulso.
- Em `src/` só há as pastas dos contextos do `GLOSSARY-MAP.md` e o `shared/`, além da raiz de composição (`main.ts`, `app.module.ts`), que pode importar de todos os contextos.

## Configuração por ambiente

- Tudo que muda conforme o ambiente (URL do client, endpoint, credencial, chave de API) é variável de ambiente: validada em `src/shared/environment.ts`, documentada no `.env.example` e lida pelo `ConfigService`. Nada disso fica fixo no código.
