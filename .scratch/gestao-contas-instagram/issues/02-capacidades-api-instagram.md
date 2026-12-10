# Capacidades e limites da API oficial do Instagram para o MVP

Type: research
Status: resolved
Blocked by: -
Research: branch `research/api-instagram`, arquivo `.scratch/gestao-contas-instagram/research/api-instagram.md`
Map: [Gestão e crescimento de contas próprias do Instagram](../map.md)

## Question

Para contas profissionais e um app de usuário único: qual via de login usar (Instagram Login vs Facebook Login); fluxo OAuth e validade/renovação de tokens; publicação de imagem, carrossel, Reels e Stories (requisitos de mídia, URL pública, proporções, duração, status de processamento do container); limite de publicações por 24h; quais métricas de conta e de mídia existem e por quanto tempo ficam disponíveis; webhooks de comentários/menções; o que exige App Review ou verificação de empresa num app de uso próprio.

## Answer

Detalhes e citações: branch `research/api-instagram`, `.scratch/gestao-contas-instagram/research/api-instagram.md`.

- **Login**: Instagram API with Instagram Login cobre publicação, insights e comentários sem Página do Facebook; Unified Login é o recomendado pela Meta para novas integrações, mas pede business portfolio e token de System User (descrito como "Tech Providers only"). Escolha virou o ticket [Instagram Login ou Unified Login](11-escolha-do-login.md). Um app não usa os dois ao mesmo tempo.
- **Tokens**: curto 1 h, longo 60 dias; renovar com `refresh_access_token` (token com ≥ 24 h e não expirado), senão novo login.
- **Publicação**: container → `media_publish`, sempre por URL pública (upload resumable só no Facebook Login). Imagem só JPEG ≤ 8 MB, 4:5 a 1,91:1; Reels 3 s–15 min ≤ 300 MB; Story vídeo 3–60 s ≤ 100 MB; carrossel ≤ 20 itens, sem Reels; container expira em 24 h; ≤ 400 containers/24 h; Stories sem stickers. Publicação de Stories via Instagram Login a confirmar com conta de teste.
- **Limite de publicação**: docs dizem 100 e 50 posts/24 h; ler `content_publishing_limit` (`quota_total`) em runtime.
- **Métricas**: conta `reach`, `views`, `accounts_engaged`, interações, demografia (≥ 100 seguidores); mídia `reach`, `views`, `likes`, `saved`, `shares`; sem insights por item de carrossel. `impressions`, `plays` e afins descontinuadas em 2025. Atraso até 48 h; conta 90 dias, mídia 2 anos, Story 24 h → Retrato diário próprio é obrigatório.
- **Comentários**: dá para responder, ocultar, excluir e responder menções. Webhooks exigem Live + Advanced Access + verificação de empresa; em modo de desenvolvimento é polling.
- **App Review**: Standard Access (sem review) basta para publicar, ler insights e moderar comentários de contas próprias adicionadas como testadoras.
- **A confirmar**: escopo exato de publicação (`_publish` vs `_publishing`), limite de `since/until` em métricas de conta.
