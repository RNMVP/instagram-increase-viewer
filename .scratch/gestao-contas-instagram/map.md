Labels: wayfinder:map

# Mapa: Gestão e crescimento de contas próprias do Instagram

## Destination

Um conjunto de ADRs (em `docs/adr/` e `instagram-increase-viewer-api/src/<bc>/docs/adr/`) que fixa a arquitetura do MVP: conectar Contas Conectadas pela API oficial, gerar Rascunhos com IA (legenda, imagem, vídeo) a partir de um Perfil Editorial, aprovar, agendar e publicar todos os formatos, e coletar Retratos diários de métricas. Pronto quando nada mais precisar ser decidido antes de fatiar a implementação.

## Notes

- Domínio: monorepo pnpm — `instagram-increase-viewer-api` (NestJS 12, esqueleto) e `instagram-increase-viewer-client` (Next.js 16, esqueleto). Docs de domínio: `docs/agents/domain.md`.
- Usuário único (o dono do repo). Sem multi-tenant, sem workspaces.
- Só contas profissionais (Business/Creator), conectadas por OAuth oficial do dono. Nunca senha armazenada, nunca automação de navegador.
- Todo conteúdo gerado por IA passa por aprovação humana antes de publicar.
- Formatos: imagem, carrossel, Reels, Stories.
- IA: Claude para texto; gerador externo de imagem/vídeo (Higgsfield, ElevenLabs ou similar).
- Hospedagem: VPS com Docker (Postgres, `api`, `worker`; sem Redis).
- Skills por sessão: tickets `grilling` chamam `grilling` + `domain-modeling`; `research` chama `research`.
- Vocabulário acordado (vai para os `GLOSSARY.md` quando os bounded contexts forem decididos):
  - **Conta Conectada**: conta profissional própria autorizada via OAuth; o sistema publica nela e lê suas métricas.
  - **Conta Observada**: conta de terceiros só analisada com dados públicos; nenhuma ação sobre ela.
  - **Perfil Editorial**: configuração de uma Conta Conectada (tom, temas, público, palavras proibidas, frequência) que guia a geração.
  - **Rascunho**: conteúdo gerado aguardando Aprovação; nunca publicado sem ela.
  - **Retrato**: registro diário das métricas de uma Conta Conectada e de seus posts.

## Decisions so far

<!-- uma linha por ticket resolvido -->

- [Capacidades e limites da API oficial do Instagram para o MVP](issues/02-capacidades-api-instagram.md): Standard Access basta para contas próprias; publicação só por URL pública; limite de posts lido em runtime; métricas somem em 24 h–90 dias (Retrato diário obrigatório); webhooks exigem Live + verificação de empresa.
- [Qual gerador de imagem e vídeo integrar](issues/03-geradores-de-midia.md): Higgsfield (assíncrona, Soul ID, mais barata) com fal.ai de plano B; ElevenLabs só para áudio; clipes ≤ 30 s e URLs de resultado expiram → baixar para storage próprio.
- [Banco, ORM e mecanismo de agendamento](issues/04-persistencia-e-filas.md): Postgres + Drizzle (schema por contexto) + pg-boss como fila transacional, sem Redis; `api` e `worker` da mesma imagem conversam só pelo banco (ADR 0001).

## Not yet specified

- **Caixa de comentários e menções**: responder comentários nos posts das Contas Conectadas e menções, pela API oficial. Em modo de desenvolvimento só por polling; webhooks exigiriam Live + App Review + verificação de empresa.
- **Análise de Contas Observadas**: o que dá para ler de terceiros (ex.: business discovery) e como comparar com as Contas Conectadas.
- **Experiência do front**: calendário de agendamento, tela de aprovação de Rascunhos, dashboard de métricas — provável ticket `prototype` quando o ciclo de vida do Rascunho estiver decidido.
- **Áudio dos Reels**: narração, música e efeitos (ElevenLabs é candidato) e como combinar com o vídeo gerado.
- **Controle de custo da geração**: orçamento por conta/mês, o que fazer quando estoura.
- **Notificações**: como você fica sabendo de Rascunhos pendentes e falhas de publicação.
- **Operação na VPS**: composição dos serviços Docker, backup, TLS, observabilidade.

## Out of scope

- **Interação automatizada com outras contas** (curtir, comentar, salvar, compartilhar via Playwright ou qualquer automação de navegador/API não oficial): engajamento inautêntico coordenado, desenhado para evitar detecção; não será planejado neste nem em outro mapa.
- **Multi-tenant / agência / SaaS**: ferramenta de usuário único.
- **Publicação sem aprovação humana**.
