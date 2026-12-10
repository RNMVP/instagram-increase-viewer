# Pesquisa: capacidades e limites da API oficial do Instagram para o MVP

Ticket: "Capacidades e limites da API oficial do Instagram para o MVP"
Data da consulta: 2026-12-10. Fontes: só documentação oficial da Meta (developers.facebook.com). A Meta está migrando as páginas de `/docs/` para `/documentation/`, e as duas URLs aparecem abaixo.
Contexto: app de usuário único. O dono conecta as próprias contas profissionais (Business/Creator) por OAuth oficial para agendar e publicar conteúdo aprovado por humano e ler métricas.

## Resumo (respostas diretas)

1. **Via de login:** para o MVP, **Instagram API with Instagram Login** (Business Login for Instagram). Não exige Página do Facebook nem business portfolio, usa token de usuário Instagram em `graph.instagram.com` e cobre publicação, comentários, menções e insights. A Meta hoje **recomenda "Unified Login" para integrações novas**, e só ela recebe features novas. Ela exige business portfolio e usa token de System User (BISU), que a página do Facebook Login for Business descreve como "Tech Providers only". Isso pesa demais para um app de uso próprio, então fica como alternativa a reavaliar. *Facebook Login* (com Página) só se precisarmos de hashtag search, product tagging ou do webhook `story_insights`.
2. **Tokens (Instagram Login):** o código de autorização vale 1 h e é de uso único. O token curto vale 1 h. O token longo vale 60 dias e é renovável por `refresh_access_token` quando tem ≥ 24 h, ainda não expirou e tem `instagram_business_basic`. Um token não renovado em 60 dias expira e não pode mais ser renovado.
3. **Publicação:** é feita em duas etapas (container → `media_publish`) a partir de uma **URL pública** (o upload resumable é só para Facebook Login). Imagem: só JPEG, ≤ 8 MB, proporção entre 4:5 e 1,91:1. Reels: MP4/MOV, 3 s a 15 min, ≤ 300 MB, 9:16 recomendado. Story em vídeo: 3–60 s, ≤ 100 MB. Carrossel: até 20 itens, sem Reels. Consulte `status_code` 1×/min por até 5 min. O container expira em 24 h. **Stories não aceitam stickers** (link, enquete, localização).
4. **Limite:** a documentação se contradiz (100 posts/24 h na página do guia, 50 na referência de `content_publishing_limit` e na seção de carrossel). Leia `quota_total` em runtime. Há também um limite de 400 containers por 24 h por conta.
5. **Métricas:** a conta tem `reach`, `views`, `accounts_engaged`, `total_interactions`, `likes`, `comments`, `saves`, `shares`, `replies`, `reposts`, `follows_and_unfollows`, `profile_links_taps` e demografia. A mídia tem `reach`, `views`, `likes`, `comments`, `saved`, `shares`, `total_interactions`, `profile_visits`, `follows`, métricas de Reels e de Story. `impressions`, `plays`, `clips_replays_count`, `ig_reels_aggregated_all_plays_count` e `video_views` foram descontinuadas (abril/2025 para todas as versões). Os dados atrasam até 48 h. A mídia fica disponível por até 2 anos, as métricas de conta por 90 dias e as de Story só por 24 h. Colete por snapshot periódico.
6. **Webhooks:** existem `comments`, `live_comments` e menções (no Instagram Login as menções chegam dentro de `comments`). Para responder: reply a comentário, ocultar/excluir e reply a menção em comentário ou legenda. Menções em Stories não são suportadas. **Webhooks exigem app Live + Advanced Access (via App Review) + verificação de empresa.** Em modo de desenvolvimento, o MVP precisa fazer **polling** de `/<media>/comments`.
7. **App Review:** com **Standard Access** (padrão, sem review), um app que serve só contas próprias/gerenciadas e adicionadas no App Dashboard já publica, lê comentários e lê insights. App Review, Advanced Access e verificação de empresa só passam a ser exigidos para atender contas de terceiros, para colocar o app em Live e para receber webhooks.

## 1. Qual via de login usar

### As três configurações hoje

| | Unified Login | Instagram Login | Facebook Login |
|---|---|---|---|
| Página do Facebook | não exige | não exige | exige |
| Business portfolio | exige | não exige | (Página/Business) |
| Token | Business Integration System User (BISU) | Instagram User | Facebook User/Page |
| Host | graph.facebook.com | graph.instagram.com | graph.facebook.com |
| Hashtag search / product tagging / partnership ads | sim | **não** | sim |
| Publicação, comentários, menções, insights | sim | sim | sim |
| Webhook `story_insights` | sim | **não** | sim |

Fontes:
- Visão geral e recomendação ("Unified Login" para novas integrações; Instagram Login "for existing Instagram Login integrations"): https://developers.facebook.com/documentation/instagram-platform/overview e https://developers.facebook.com/docs/instagram-platform/overview
- Unified Login: exige business portfolio, usa token BISU, e "New Instagram API features are released only for this setup": https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login
- Instagram Login "cannot access ads or tagging": https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-instagram-login
- `story_insights` não está disponível com Instagram Login: https://developers.facebook.com/documentation/instagram-platform/webhooks/fields

### Recomendação e porquê

- **Instagram Login** é a via mais simples para o nosso caso. Não pede Página nem business portfolio, tem um fluxo OAuth padrão com token renovável e cobre as funções do MVP (publicar, ler insights, moderar comentários). Teste e uso nas contas próprias funcionam com Standard Access (ver seção 7).
- **Unified Login** é o caminho "estratégico" da Meta. Exige business portfolio dono do app e use case "Manage messaging & content on Instagram". O token BISU tem expiração definida na configuração e pode não expirar. Dá para testar com a própria conta em Development mode via "Generate access tokens" (https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/get-started).
  - **Incerteza:** a página do Facebook Login for Business diz que tokens BISU são "Tech Providers only" (https://developers.facebook.com/documentation/facebook-login/facebook-login-for-business). As páginas de Unified Login não repetem essa restrição. Não ficou claro se um app de uso próprio consegue usar Unified Login em produção sem virar Tech Provider.
- **Um app não pode usar os dois:** "Your app can either use Facebook Login or Instagram Login but not both" (https://developers.facebook.com/documentation/instagram-platform/app-review.md). A escolha precisa ficar isolada atrás de um adaptador.
- A conta precisa ser profissional. Conta pessoal dá o erro `(#10) Access is denied because the instagram account type is not business or creator` (https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/eligibility-and-troubleshooting.md).

## 2. Fluxo OAuth e tokens (Instagram Login)

Fonte: https://developers.facebook.com/docs/instagram-platform/instagram-api-with-instagram-login/business-login

1. Redirecione para `https://www.instagram.com/oauth/authorize?client_id=…&redirect_uri=…&response_type=code&scope=…&state=…`. Os opcionais são `enable_fb_login` e `force_reauth`.
2. O `code` volta na redirect URI. **Vale 1 h e é de uso único.** Remova o `#_` do final.
3. `POST https://api.instagram.com/oauth/access_token` (`client_id`, `client_secret`, `grant_type=authorization_code`, `redirect_uri`, `code`) devolve o **token curto** (1 h, segundo https://developers.facebook.com/documentation/instagram-platform/overview), o `user_id` e as `permissions`.
4. `GET https://graph.instagram.com/access_token?grant_type=ig_exchange_token&client_secret=…&access_token=…` devolve o **token longo de 60 dias**. Chame só no servidor, porque leva o app secret.
5. Renovação: `GET https://graph.instagram.com/refresh_access_token?grant_type=ig_refresh_token&access_token=…` estende por mais 60 dias. Condições: token com ≥ 24 h, ainda não expirado e `instagram_business_basic` concedido. **Um token não renovado em 60 dias expira e não pode ser renovado** (exige novo login).
6. Tokens gerados no App Dashboard também valem 60 dias (https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-instagram-login/get-started.md).

Escopos: `instagram_business_basic`, `instagram_business_content_publish`, `instagram_business_manage_comments`, `instagram_business_manage_messages` e `instagram_business_manage_insights`. O último aparece nas tabelas de insights (https://developers.facebook.com/docs/instagram-platform/reference/instagram-media/insights). Os nomes antigos `business_*` foram descontinuados em 27/01/2025.
- **Incerteza:** a página de App Review escreve `instagram_business_content_publishing` e a de Business Login escreve `instagram_business_content_publish`. Confirme no App Dashboard.
- **Incerteza:** o changelog diz que `enable_fb_login` foi descontinuado em 14/06/2025 e "adicionado" de novo em 06/02/2026 (https://developers.facebook.com/docs/instagram-platform/changelog).

Unified Login, para comparação: o código é trocado em `GET https://graph.facebook.com/v27.0/oauth/access_token` com o app ID/secret da Meta. "Whether the access token expires depends on your configuration". O ID da conta vem de `/me/assigned_instagram_accounts`. O token para de funcionar se o cliente remover o app do portfolio (https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-unified-login/authentication).

## 3. Publicação

Fontes: https://developers.facebook.com/docs/instagram-platform/content-publishing e https://developers.facebook.com/docs/instagram-platform/instagram-graph-api/reference/ig-user/media

**Fluxo:** `POST /<IG_ID>/media` (`image_url`/`video_url`, `media_type`) cria o container. Depois consulte `GET /<CONTAINER_ID>?fields=status_code` e publique com `POST /<IG_ID>/media_publish?creation_id=…`.
- `status_code` pode ser `IN_PROGRESS`, `FINISHED`, `PUBLISHED`, `ERROR` ou `EXPIRED`. Consulte **1×/min por no máximo 5 min**. **O container expira se não for publicado em 24 h.**
- **A mídia precisa estar numa URL pública no momento da publicação** ("Meta cURLs the URL"). O upload resumable (`rupload.facebook.com`) existe só para Facebook Login. As URLs devem usar caracteres US-ASCII.
- Limite de criação: **400 containers por conta em 24 h móveis**.

**Requisitos por tipo**

| Tipo | Formato | Tamanho | Proporção | Duração / outros |
|---|---|---|---|---|
| Imagem (feed) | JPEG apenas (sem MPO/JPS), sRGB | ≤ 8 MB | 4:5 a 1,91:1; largura 320–1440 px | `alt_text` até 1000 caracteres |
| Reels | MOV/MP4, moov atom no início, H.264/HEVC, 23–60 fps, ≤ 1920 px de largura, ≤ 25 Mbps; áudio AAC ≤ 48 kHz, 128 kbps | ≤ 300 MB | 0,01:1 a 10:1 (9:16 recomendado) | 3 s a 15 min; capa via `cover_url` (JPEG ≤ 8 MB) ou `thumb_offset`; `share_to_feed`; `trial_params` |
| Story imagem | JPEG, sRGB | ≤ 8 MB | 9:16 recomendado | — |
| Story vídeo | igual a Reels | ≤ 100 MB | 0,1:1 a 10:1 (9:16 recomendado) | 3 s a 60 s |
| Carrossel | filhos com `is_carousel_item=true`, depois `media_type=CAROUSEL` + `children` | — | todas recortadas pela 1ª imagem (padrão 1:1) | até 20 itens, imagem/vídeo misturados, **sem Reels**; legenda e localização só no container pai |

**Legenda:** até 2200 caracteres, 30 hashtags e 20 @. `collaborators`: até 3, não em Stories.

**Stories, limitações:** "Publishing stickers (link, poll, location) is not supported". É possível mencionar usuários sem sticker. Stories expiram em 24 h. **Incerteza:** a tabela de permissões do guia não exclui Stories do Instagram Login, mas a frase da seção de Stories tem um erro ("publish a reel"). Valide com uma conta de teste.

**Outros não suportados:** shopping tags e filtros. Música só com áudio original.

**Novidades do changelog** (https://developers.facebook.com/docs/instagram-platform/changelog): `DELETE /{ig_media_id}` (03/12/2025), Trial Reels (03/12/2025), rótulo de parceria paga (22/04/2026), `is_ai_generated` (22/06/2026) e Audio API para Reels (01/06/2026).

**Permissões de publicação:** `instagram_business_basic` + `instagram_business_content_publish`. Funciona com Standard ou Advanced Access (guia de content publishing).

## 4. Limite de publicações via API (24 h)

- O guia diz: "100 API-published posts per 24-hour moving period", e um carrossel conta como 1. Consulte com `GET /<IG_ID>/content_publishing_limit` (https://developers.facebook.com/docs/instagram-platform/content-publishing).
- **Conflito:** a referência do endpoint diz `quota_total` "(currently 50)", com `quota_duration` de 86400 s (https://developers.facebook.com/docs/instagram-platform/instagram-graph-api/reference/ig-user/content_publishing_limit). A seção de carrossel do guia também cita 50.
- **Ação:** o agendador deve ler `config.quota_total` e `quota_usage` em runtime em vez de usar uma constante fixa. Para o MVP (poucos posts/dia) qualquer um dos valores sobra.

## 5. Métricas (insights)

### Conta: `GET /<IG_ID>/insights`
Fonte: https://developers.facebook.com/docs/instagram-platform/api-reference/instagram-user/insights

- Métricas (`period=day`, `metric_type=total_value` salvo indicação): `accounts_engaged`, `comments`, `likes`, `saves`, `shares`, `replies`, `reposts`, `total_interactions`, `profile_links_taps`, `follows_and_unfollows`, `views` (em desenvolvimento) e `reach`. Só `reach` aceita também `time_series`. Breakdowns: `media_product_type`, `follow_type` e `contact_button_type`.
- Demografia: `follower_demographics` e `engaged_audience_demographics` (`period=lifetime`, breakdown `age`/`city`/`country`/`gender`, top 45). `timeframe` aceita `this_week` e `this_month`. `last_14/30/90_days` e `prev_month` não são mais suportados desde a v20.
- Limiares: `follower_demographics`, `follows_and_unfollows` e `follower_count` não retornam com < 100 seguidores. `engaged_audience_demographics` não retorna com < 100 engajamentos.
- Sem `since`/`until`, a consulta olha as últimas 24 h. `online_followers` só cobre os últimos 30 dias.

### Mídia: `GET /<MEDIA_ID>/insights`
Fonte: https://developers.facebook.com/docs/instagram-platform/reference/instagram-media/insights

- Feed: `reach`, `views`, `likes`, `comments`, `saved`, `shares`, `reposts`, `total_interactions`, `profile_visits`, `profile_activity` e `follows`.
- Reels: `reach`, `views`, `likes`, `comments`, `saved`, `shares`, `total_interactions`, `ig_reels_avg_watch_time`, `ig_reels_video_view_total_time` e `reels_skip_rate`. `crossposted_views` e `facebook_views` só se a mídia for compartilhada no Facebook.
- Story: `reach`, `views`, `shares`, `replies` (0 na Europa/Japão), `navigation`, `link_clicks`, `profile_visits`, `profile_activity`, `follows` e `total_interactions`.
- `total_likes`, `total_comments` e `total_views` (que incluem anúncios) são **só para Facebook Login**.
- **Mídia dentro de álbum (carrossel) não tem insights.** Story com < 5 visualizações retorna o erro `(#10)`.

### Janelas de disponibilidade
- Atraso de até 48 h (refs. de conta e mídia).
- Métricas de mídia: "stored for up to 2 years" (https://developers.facebook.com/docs/instagram-platform/reference/instagram-media/insights).
- Métricas de conta: "User Metrics data is stored for up to 90 days" (https://developers.facebook.com/documentation/instagram-platform/insights.md). **Incerteza:** a referência de conta não cita limite de `since`/`until`. Conferir empiricamente.
- **Stories: métricas só por 24 h.** O webhook `story_insights` resolveria isso, mas não existe no Instagram Login. Para o MVP, faça polling das stories ativas antes de expirarem.
- **Consequência para o produto:** gravar snapshots próprios (diários) para construir histórico além de 90 dias.

### Descontinuadas
Fonte: https://developers.facebook.com/docs/instagram-platform/changelog
- `impressions` (conta e mídia), `plays`, `clips_replays_count` e `ig_reels_aggregated_all_plays_count`: descontinuadas na v22 (21/01/2025) e em todas as versões a partir de 21/04/2025. O substituto é `views`. `impressions` ainda vale para mídia criada antes de 02/07/2024.
- `video_views` (mídia) e algumas métricas time-series de conta: v21 (02/10/2024) e todas as versões a partir de 08/01/2025.
- Métricas marcadas "in development" (`views`, `total_interactions`, `reels_skip_rate`…) podem mudar.

## 6. Webhooks e respostas a comentários/menções

### Campos (https://developers.facebook.com/documentation/instagram-platform/webhooks/fields)
- Instagram Login: `comments` e `live_comments` (com `instagram_business_basic` + `instagram_business_manage_comments`). **Menções chegam dentro de `comments`**, sem campo `mentions` separado. Também há os campos de mensagens. `story_insights` não existe nessa via.
- Payload no Instagram Login: `id`, `from.id`, `from.username`, `text`, `media.id` e `media.media_product_type` (https://developers.facebook.com/documentation/instagram-platform/webhooks/examples).

### Requisitos (https://developers.facebook.com/documentation/instagram-platform/webhooks/setup)
- "Your app must be published or **Live** to receive notifications for app users."
- Instagram Login: "Advanced Access". "Advanced Access is required for `comments` and `live_comments` notifications."
- Verificação de empresa: "Required for production access".
- A conta dona da mídia precisa ser **pública**.
- A verificação usa `hub.challenge`/`hub.verify_token`, e a assinatura vem em `X-Hub-Signature-256` (HMAC-SHA256 com o app secret). A inscrição é feita com `POST https://graph.instagram.com/v27.0/<IG_ID>/subscribed_apps?subscribed_fields=comments,…`. Notificações que falham são reenviadas por até 36 h e chegam em lotes de até 1000.
- **Implicação:** em Development mode com Standard Access não há notificação real de comentários. O MVP faz **polling** de `GET /<MEDIA_ID>/comments`, que funciona com Standard Access (https://developers.facebook.com/docs/instagram-platform/comment-moderation). **Incerteza:** a documentação não diz explicitamente se o app em dev mode recebe o "Test" do dashboard. Não é útil em produção de qualquer forma.

### O que dá para fazer (https://developers.facebook.com/docs/instagram-platform/comment-moderation)
- Ler comentários (`/<MEDIA_ID>/comments`) e respostas (`/<COMMENT_ID>/replies`). `ordered_comments` e comentários de colaboração **não** estão disponíveis no Instagram Login.
- Responder com `POST /<COMMENT_ID>/replies?message=…`. Ocultar/reexibir com `POST /<COMMENT_ID>` (`hide`). Excluir com `DELETE /<COMMENT_ID>`. Ligar/desligar comentários na mídia com `POST /<MEDIA_ID>`.
- Menções: `GET /<IG_ID>/tags` lista mídias em que a conta foi marcada. `POST /<IG_ID>/mentions` responde a um comentário ou legenda que @mencionou a conta. "Mentions on Stories are not supported". "Commenting on photos in which you were tagged is not supported" (https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-instagram-login/mentions).
- Resposta privada por DM ao autor do comentário existe via Private Replies (750 chamadas/h para comentários de posts/reels) e exige permissão de mensagens (https://developers.facebook.com/docs/instagram-platform/overview, https://developers.facebook.com/documentation/instagram-platform/private-replies). Está fora do escopo do MVP.

## 7. App Review, Advanced Access, verificação de empresa e modo de desenvolvimento

- **Standard Access** é o padrão. Ele "may be enough if your app serves only accounts you own or manage" e é "intended for people with roles on the app" (https://developers.facebook.com/documentation/instagram-platform/overview). "Some features might not work properly under Standard Access."
- **App Review não é exigido** para "Apps for a business you own or manage, with Standard Access" (https://developers.facebook.com/documentation/instagram-platform/app-review.md).
- Publicação, insights, comentários e menções valem com Standard Access para contas "you own or manage and have added to your app in the App Dashboard" (guias de content publishing, insights, comment moderation e mentions citados acima).
- **Setup do app** (https://developers.facebook.com/documentation/instagram-platform/create-an-instagram-app.md): tipo Business, use case "Other" e produto Instagram. Adicione a(s) conta(s) Instagram em *App Roles > Roles* ou *Instagram > API setup with Instagram login*. "This account must be public". Gere o token no dashboard.
- **Advanced Access** é exigido para contas de terceiros ou usuários sem papel no app, e **para webhooks de comentários**. Pede App Review (screencast por permissão, política de privacidade, ícone 1024×1024, pelo menos 1 chamada bem-sucedida, plataforma web) mais **Business Verification** (https://developers.facebook.com/documentation/instagram-platform/app-review.md e overview).
- **Live mode:** para publicar o app é preciso conectá-lo a uma empresa com Business Verification concluída (https://developers.facebook.com/documentation/instagram-platform/create-an-instagram-app.md). A mesma página diz que "Instagram requires successful completion of the App Review process before your app can access live data". **Incerteza:** isso parece contradizer a regra de Standard Access para contas próprias. Na prática, o MVP fica em Development mode com as contas do dono como testadoras.
- **Rate limit geral:** 4800 × impressões por 24 h por par app/usuário (Business Use Case rate limiting) (https://developers.facebook.com/docs/instagram-platform/overview).

## Decisões abertas para o humano
1. Instagram Login (simples, token de 60 dias, sem portfolio) ou Unified Login (recomendada pela Meta, recebe as features novas, exige business portfolio, ressalva "Tech Providers only")?
2. Aceitamos polling de comentários no MVP, ou vamos buscar Business Verification + App Review para ter webhooks?
3. Onde hospedar a mídia com URL pública e temporária (ex.: bucket com URL assinada válida até a publicação)?
