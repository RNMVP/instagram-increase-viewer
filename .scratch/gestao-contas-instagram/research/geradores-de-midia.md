# Pesquisa: qual gerador de imagem e vídeo integrar

Ticket: "Qual gerador de imagem e vídeo integrar" (mapa `gestao-contas-instagram`)
Data da pesquisa: 2026-12-10. Todos os preços foram lidos nas páginas oficiais nessa data, salvo indicação contrária.

## Resumo

- **Recomendação: Higgsfield API** (`api.higgsfield.ai`). É REST assíncrona com OpenAPI publicado, webhook assinado (Standard Webhooks), `Idempotency-Key`, endpoint de estimativa de custo e cobrança pré-paga em USD por geração. É a mais barata das opções avaliadas: Soul 2 sai a US$ 0,0032 por imagem e Seedance 2.0 a partir de US$ 0,080/s. Também treina personagem (Soul ID) pela própria API.
- **Plano B: fal.ai**. Usa o mesmo padrão de fila (submit → `request_id` → status/resultado), com webhook assinado em ED25519 e o catálogo mais amplo. Custa mais caro: a 720p, o Seedance 2.0 Fast sai a US$ 0,2419/s. Os Termos pedem revisão jurídica para uso comercial.
- **ElevenLabs** tem uma Image & Video API real e documentada (`POST /v1/flows/image` e `/v1/flows/video`, com webhook HMAC). Exige plano Pro, a partir de US$ 99/mês, e não publica o custo em créditos por modelo. Os modelos ByteDance (Seedance) precisam de aprovação. Faz mais sentido como fornecedor de **áudio** (voz e música) para os Reels do que como gerador principal de imagem e vídeo.
- **Não usar OpenAI Sora nem Veo via Gemini API.** A Videos API da OpenAI (Sora 2) foi desligada em 2026-09-24, e o Veo 3.1 Preview na Gemini API foi desligado em 2026-10-22.
- **Nenhum modelo gera 60 s num único clipe.** O teto é 30 s (Seedance 2.5 e Wan 3.0). Para vídeos de cerca de 60 s, o backend precisa encadear clipes, pelo endpoint `video-extend` ou com concatenação via ffmpeg.
- **4:5 nem sempre é suportado nativamente** em vídeo. O Seedance 2.5 aceita 16:9, 4:3, 1:1, 3:4, 9:16 e 21:9. Para o Feed 4:5, gerar em 3:4 ou 1:1 e recortar/compor.
- **Nenhum fornecedor documenta o tempo típico de geração.** É preciso medir num spike antes de definir timeouts.

## Tabela comparativa

| Critério | Higgsfield | ElevenLabs (Image & Video API) | fal.ai |
|---|---|---|---|
| API REST documentada | Sim, com OpenAPI 2.0.0 e base `https://api.higgsfield.ai` | Sim: `POST https://api.elevenlabs.io/v1/flows/image` (e `/flows/video`) | Sim: fila em `https://queue.fal.run/{owner}/{app}` |
| Autenticação | `Authorization: Key ID:SECRET` | `xi-api-key: <key>` (key com permissão Image & Video ou Flows) | `Authorization: Key $FAL_KEY` |
| Plano mínimo | Pré-pago, sem assinatura | **Pro (US$ 99/mês)**. Abaixo disso, `402 paid_plan_required` | Créditos pré-pagos |
| Modelos de imagem | SOUL v1/v2/Cinema, Soul ID, Marketing Studio, Seedream 5 Pro, Kling Image 4, Recraft, Ideogram, Qwen, Z-Image… | GPT Image 2/2.5/2.6, Gemini (Nano Banana) 2.5/3/3.1, Seedream 5 | Nano Banana 1/2/Pro/2.1, FLUX 1/2/3, entre outros |
| Modelos de vídeo | Seedance 2.0/2.5, Kling 2.5–4.0/O3, Wan 2.6–3.0, MiniMax, LTX, Genjutsu… (67 entradas no catálogo) | Veo 3.1 / 3.1 Fast, Seedance 2/2.5, Creatify Aurora | Veo 3.1 Fast, Kling 2.5–3/O3, Seedance 2/2.5, Wan 3, FLUX 3 |
| Proporções (imagem) | SOUL v1: inclui 1:1, **4:5**, 9:16. SOUL V2: 1:1, 3:4, 9:16 (sem 4:5) | Varia por modelo. GPT Image: 15 proporções | Nano Banana 2: inclui 1:1, **4:5**, 9:16 |
| Proporções (vídeo) | Seedance 2.5: 16:9, 4:3, 1:1, 3:4, 9:16, 21:9 | Veo: 16:9 e 9:16. Seedance: 7 proporções | Kling v3/O3: 16:9, 9:16, 1:1. Seedance 2.0 Fast: inclui 3:4 e 9:16 |
| Duração máx. por clipe | Seedance 2.5: 4–30 s; Seedance 2.0: 4–15 s; Wan 3.0: 2–30 s | Veo: 4/6/8 s; Seedance 2.5: 4–30 s | Kling v3/O3: 3–15 s; Seedance 2.0 Fast: 4–15 s |
| Tempo típico | Não documentado | Não documentado. Só "1–2 s" para Nano Banana 2 | Não documentado |
| Assíncrono | Polling (`status_url`) e webhook `?hf_webhook=` assinado | Webhook (evento `flows_generation`, HMAC) ou polling (≥ 2 s para imagem, ≥ 10 s para vídeo) | Polling, SSE ou webhook `?fal_webhook=` assinado (ED25519) |
| Preço de imagem (lista) | Soul 2: US$ 0,0032; Soul Standard: US$ 0,0938; Seedream 5 Pro: US$ 0,054 | Em créditos, sem tabela pública (veja os detalhes) | Nano Banana 2: US$ 0,08 (1K); FLUX 2: US$ 0,012/MP |
| Preço de vídeo (lista) | Seedance 2.0: a partir de US$ 0,080/s; Seedance 2.5: a partir de US$ 0,118/s; Kling 3.0: a partir de US$ 0,071/s | Em créditos, sem tabela pública | Kling v3 Pro: US$ 0,112–0,196/s; Seedance 2.0 Fast 720p: US$ 0,2419/s; Veo 3.1 Fast: US$ 0,15/s |
| Uso comercial | Permitido, sem depender do plano. Higgsfield pode treinar modelos com o conteúdo (exceto Enterprise) | Permitido nos planos pagos. Termos de modelos de terceiros também se aplicam | Termos: uso "personal or internal business use" + termos de cada modelo. **Pedir validação jurídica** |
| Consistência de personagem/estilo | **Soul ID via API** (`POST /v1/custom-references` → `custom_reference_id`). Seedance 2.5 reference-to-video: até 30 imagens | `images` com `role` subject/style (Veo); referências no Seedance (até 30 imagens no 2.5); Templates | Kling O3 reference-to-video: Elements `@Element1`; Nano Banana: até 14 referências |
| Retenção do output | 7 dias (`expires_at`) | URL assinada expira em cerca de 1 h (é possível buscar de novo) | Depende da configuração de expiração de mídia |

## Detalhes com citações

### 1. Higgsfield

**API e autenticação**
- A base é `https://api.higgsfield.ai`. Há OpenAPI publicado ("Higgsfield API", versão 2.0.0): https://docs.higgsfield.ai/docs/openapi.json
- O cabeçalho é `Authorization: Key YOUR_KEY_ID:YOUR_KEY_SECRET`. Os cabeçalhos legados `hf-api-key`/`hf-secret` ainda são aceitos: https://docs.higgsfield.ai/docs/authentication.md
- O índice da documentação, com páginas de lifecycle, polling, webhooks, erros, rate limits, billing e SDKs Python/TypeScript, está em https://docs.higgsfield.ai/docs/llms.txt
- O cabeçalho `Idempotency-Key` vale para os endpoints de geração, e reenviar com a mesma chave devolve o request original: https://docs.higgsfield.ai/docs/llms-full.txt (seção Headers/Idempotency)

**Modelo assíncrono**
- O submit devolve `request_id`, `status_url`, `cancel_url` e `expires_after`. Status não terminais: `queued` e `in_progress`. Terminais: `completed`, `failed`, `nsfw` e `canceled`. O status fica em `GET /requests/{request_id}/status`: https://docs.higgsfield.ai/docs/concepts/requests.md
- Para usar webhook, passe a URL HTTPS em `?hf_webhook=`. As entregas são POST nos estados `completed`, `failed` e `nsfw`. Falhas de rede e respostas 5xx são retentadas por até 2 h, e respostas 4xx não são retentadas. A assinatura segue o Standard Webhooks (`webhook-id`, `webhook-timestamp`, `webhook-signature`, segredo `whsec_`). Enquanto o segredo não for revelado no Console, as entregas saem sem assinatura: https://docs.higgsfield.ai/docs/how-to/webhooks.md

**Modelos, proporções e durações**
- O catálogo tem 84 entradas: 17 de imagem e 67 de vídeo. Inclui SOUL, Soul ID, Marketing Studio, Seedance, Kling, Wan, MiniMax, LTX, PixVerse e Grok: https://docs.higgsfield.ai/docs/models.md e https://docs.higgsfield.ai/docs/llms-full.txt
- SOUL (v1, `/higgsfield-ai/soul/standard`) aceita as proporções 1:1, 4:3, 3:4, 3:2, 2:3, 5:4, **4:5**, 16:9, 9:16 e 21:9, em resolução 2K ou 4K: https://docs.higgsfield.ai/docs/openapi.json
- SOUL V2 (`/higgsfield-ai/soul/v2/standard`) aceita 9:16, 16:9, 4:3, 3:4, 1:1, 2:3 e 3:2 (sem 4:5), em 720p ou 1080p, com `batch_size` 1 ou 4: https://docs.higgsfield.ai/docs/models/soul-2/generate (trecho em llms-full.txt)
- O Seedance 2.5 tem os endpoints text-to-video, image-to-video, reference-to-video, video-edit e **video-extend**: https://docs.higgsfield.ai/docs/models/seedance-2-5
- No reference-to-video do Seedance 2.5, a duração vai de 4 a 30 s (padrão 5). As proporções são 16:9, 4:3, 1:1, 3:4, 9:16 e 21:9, em 480p, 720p ou 1080p. O áudio vem ligado por padrão (`generate_audio` true). As referências admitem até 30 imagens, 10 vídeos e 10 áudios: https://docs.higgsfield.ai/docs/models/seedance-2-5/reference-to-video

**Preço** (lista vista em 2026-12-10, sem data explícita na página)
- A cobrança é pré-paga em USD, e só gerações concluídas são cobradas: `failed` e `nsfw` são reembolsados. O saldo expira em 1 ano. Existe o endpoint `POST /estimate/{model}`, que devolve `{"usd": ...}`: https://docs.higgsfield.ai/docs/concepts/billing-and-retention.md
- Preços de vídeo por segundo: Seedance 2.5 a partir de US$ 0,118; Seedance 2.0 a partir de US$ 0,080; Wan 3.0 a partir de US$ 0,038; Kling 3.0 a partir de US$ 0,071; Kling 4.0 a partir de US$ 0,126. Kling Image 4.0 custa a partir de US$ 0,063 por imagem. A mesma página traz uma comparação com o fal "as of 16 September, 2026" e define concorrência por saldo depositado: 2 de base, 10 com US$ 25 ou mais, 20 com US$ 100 ou mais e 40 com US$ 1.000 ou mais: https://open.higgsfield.ai/pricing
- Preços por imagem: Soul 2 a US$ 0,0032, Soul Standard a US$ 0,0938, Seedream 5.0 Pro a US$ 0,054, AI Influencer a US$ 0,05 e Marketing Studio Image a US$ 0,0126. Em vídeo, Seedance 2.0 a US$ 0,0804/s e Seedance 2.5 a US$ 0,1177/s: https://higgsfield.ai/higgsfield-api
- **Incerteza:** as duas páginas acima divergem no limite de concorrência inicial (2 contra 20 por key) e mostram ofertas de lançamento sem data. Um post do blog da Higgsfield cita valores diferentes para o Seedance (não verificado). Por isso, chame `/estimate` antes de gerar e trate a página de preços como indicativa.

**Licença**
- A Higgsfield "does not claim ownership of your inputs … or your outputs" (seção 4.4 dos Termos). "The Terms of Use do not restrict commercial use of outputs" e não vinculam esse direito a plano. Ela pode treinar modelos com o conteúdo, exceto no Enterprise. Indenização de propriedade intelectual só existe no Enterprise. A marca d'água é embutida na geração, e os planos pagos baixam sem ela: https://higgsfield.ai/creator-hub/help-center/account-and-privacy/who-owns-my-generations-and-can-i-use-them-commercially
- **Incerteza:** essa página de ajuda não tem data, e não confirmei se a saída gerada pela API recebe marca d'água.

**Consistência**
- O Soul ID é exposto pela API em `POST https://api.higgsfield.ai/v1/custom-references`, que recebe de 1 a 100 imagens e `model_version` v1, v2 ou cinema. O progresso é consultado em `GET /v1/custom-references/{id}`. Depois do treino, o `custom_reference_id` vai para o endpoint SOUL correspondente: https://docs.higgsfield.ai/docs/models/soul-id/create-character (trecho em llms-full.txt)
- Pela ajuda da Higgsfield, o Soul ID funciona na família Soul e "carry over to Seedance video generation as Elements". A página recomenda de 20 a 80 fotos (atualizada em 2026-11-11). **Não confirmei** que essa ponte para o Seedance funciona pela API: https://higgsfield.ai/creator-hub/help-center/ai-models/how-do-i-create-and-use-a-soul-id-character

### 2. ElevenLabs (Image & Video API)

**API e autenticação**
- A API é assíncrona, com endpoints separados para imagem e vídeo e o mesmo formato de requisição e resposta. O SDK expõe `flows.image.create/get/list` e `flows.video.create/get`: https://elevenlabs.io/docs/eleven-api/guides/cookbooks/image-and-video
- O create de imagem é `POST https://api.elevenlabs.io/v1/flows/image`. Recebe `model_id`, `prompt`, `aspect_ratio`, `images[]` (5, 10 ou 14 conforme o modelo), `resolution`, `seed` e `webhook`, e responde `{id, status: "pending"}`: https://elevenlabs.io/docs/api-reference/flows/image/create
- O cabeçalho de autenticação é `xi-api-key`: https://elevenlabs.io/docs/api-reference/authentication
- A API exige o **plano Pro ou superior**; abaixo disso, a resposta é `402 paid_plan_required`. Os modelos ByteDance vêm desativados e precisam de aprovação (`model_access_denied`). O `gpt-image-1` foi aposentado em 2026-10-23: https://elevenlabs.io/docs/eleven-api/guides/cookbooks/image-and-video
- A API foi lançada no post de 2026-09-26, atualizado em 2026-11-23, que fala em modelos do Google, OpenAI, ByteDance e Creatify "at the same pricing as the app" e em Templates reutilizáveis: https://elevenlabs.io/blog/introducing-the-image-video-and-templates-apis

**Modelos, proporções e durações**
- Imagem: `gpt-image-2`, `gpt-image-2.5-sunburst/flare`, `gemini-2.5-flash-image`, `gemini-3-pro-image`, `gemini-3.1-flash-image`, `gemini-3.1-flash-lite-image` e `bytedance-seedream-5-lite/pro`. Vídeo: `veo-3.1-generate-001`, `veo-3.1-fast-generate-001`, `bytedance-seedance-v2` (mais fast e mini), `bytedance-seedance-v2.5` e `creatify-aurora`. No Veo, a duração é 4, 6 ou 8 s, com proporção 16:9 ou 9:16. No Seedance v2, vai de 4 a 15 s, e no v2.5 de 4 a 30 s, com 7 proporções: https://elevenlabs.io/docs/eleven-api/guides/cookbooks/image-and-video
- A página de capacidades, que também cobre o app, lista mais modelos, como Kling 3.0, Runway e LTX. Isso **não garante** que estejam disponíveis na API: https://elevenlabs.io/docs/overview/capabilities/image-video

**Modelo assíncrono**
- O webhook é recomendado. É preciso criar o webhook no workspace, assinar o evento `flows` e enviar `webhook: {"type": "all"}` no create. O evento `flows_generation` chega com o cabeçalho `elevenlabs-signature` (HMAC). A documentação não informa a política de retry, e falhas repetidas desativam o webhook: https://elevenlabs.io/docs/eleven-api/guides/how-to/image-and-video/webhooks
- No polling, consulte no máximo a cada 2 s para imagem e a cada 10 s para vídeo. Os status são `pending`, `generating`, `completed` e `failed`. A `content_url` expira em cerca de 1 h. Gerações que falham não são cobradas: https://elevenlabs.io/docs/eleven-api/guides/cookbooks/image-and-video

**Preço**
- A cobrança é em créditos que "varies by model, resolution, and length". O Pro custa US$ 99/mês com 600 mil créditos, o Scale US$ 299/mês com 1,8 milhão e o Business US$ 990/mês com 6 milhões: https://elevenlabs.io/pricing
- **Incerteza:** nenhuma página pública traz créditos por imagem ou por segundo de vídeo. No Pro, o crédito sai a cerca de US$ 0,000165 (cálculo meu: 99 ÷ 600.000), mas não dá para converter isso em custo por geração sem testar. A página de preços da API (https://elevenlabs.io/pricing/api) nem lista Image & Video.

**Licença**
- Nos Termos de Imagem e Vídeo, "Rights in Output remain subject to the Underlying ElevenLabs Agreement" e aos termos de cada modelo. Quando o provedor do modelo publica termos próprios, eles se aplicam, e a indenização de propriedade intelectual da ElevenLabs não cobre esses terceiros. Última atualização: 2026-10-09: https://elevenlabs.io/image-and-video-terms
- A página de preços inclui "Commercial License" a partir do Starter: https://elevenlabs.io/pricing
- **Incerteza:** a ajuda que diz que conteúdo de Beta não pode ser usado comercialmente devolveu 403 no fetch e só foi vista em snippet de busca.

**Consistência**
- Há três tipos de referência: `generation`, `asset` e `inline_base64`. O Veo 3.1 aceita até 3 `images` com `role` `subject` ou `style`, que exigem duração de 8 s. O Seedance 2.5 aceita até 30 imagens, 10 vídeos e 10 áudios. Também há `start_frame` e `end_frame`: https://elevenlabs.io/docs/eleven-api/guides/how-to/image-and-video/references
- Templates (pipelines reutilizáveis com referências de marca): https://elevenlabs.io/blog/introducing-the-image-video-and-templates-apis

### 3. fal.ai (alternativa e plano B)

**API, autenticação e modelo assíncrono**
- O submit é `POST https://queue.fal.run/{owner}/{app}`. O status fica em `GET .../requests/{id}/status` (também há stream SSE) e o resultado em `GET .../requests/{id}`. Os status são `IN_QUEUE`, `IN_PROGRESS` e `COMPLETED`. O webhook é passado em `?fal_webhook=`, e a autenticação é `Authorization: Key $FAL_KEY`: https://fal.ai/docs/model-apis/model-endpoints/queue
- O webhook entrega `status` `OK` ou `ERROR` e faz até 31 retries com backoff, enquanto o resultado existir (cerca de 1 h). A assinatura é ED25519, nos cabeçalhos `X-Fal-Webhook-*`, com JWKS em `https://rest.fal.ai/.well-known/jwks.json`: https://fal.ai/docs/model-apis/model-endpoints/webhooks

**Modelos e preços** (página sem data; a própria fal diz que o preço atual fica em `fal.ai/models/<id>/llms.txt`)
- Por segundo de vídeo: Veo 3.1 Fast a US$ 0,15; Kling v2.5 Turbo Pro e v2.6 Pro a US$ 0,07; Kling v3 e O3 a US$ 0,14; Wan 3.0 a US$ 0,05. Por imagem: Nano Banana 2 a US$ 0,08 e Nano Banana Pro a US$ 0,15. FLUX 2 custa US$ 0,012 por megapixel. Erros de servidor não são cobrados: https://fal.ai/pricing
- Kling v3 Pro text-to-video: US$ 0,112/s sem áudio e US$ 0,168/s com áudio, proporção 16:9, 9:16 ou 1:1, duração de 3 a 15 s: https://fal.ai/models/fal-ai/kling-video/v3/pro/text-to-video/llms.txt
- Seedance 2.0 Fast: US$ 0,2419/s a 720p (cobrado por tokens), proporção 21:9, 16:9, 4:3, 1:1, 3:4 ou 9:16, duração de 4 a 15 s, resolução 480p ou 720p: https://fal.ai/models/bytedance/seedance-2.0/fast/text-to-video/llms.txt
- Nano Banana 2: US$ 0,08 em 1K, 1,5× em 2K e 2× em 4K. Proporções incluem **4:5**, 1:1 e 9:16. Aceita até 14 referências: https://fal.ai/models/fal-ai/nano-banana-2/llms.txt

**Licença**
- Termos atualizados em 2026-09-08. A seção 4(a) concede uso "for your own personal or internal business use". A 4(b) permite expor o serviço a usuários finais por meio de uma "Customer Solution". A 14(b) diz que modelos de terceiros podem ter termos adicionais. **Os Termos não cedem expressamente a propriedade do output.** É preciso validação jurídica antes de publicar comercialmente: https://fal.ai/terms

**Consistência**
- O Kling O3 reference-to-video aceita Elements (imagem frontal mais referências, chamados como `@Element1` no prompt), até 4 no total quando há vídeo, com duração de 3 a 15 s. Custa US$ 0,112/s sem áudio e US$ 0,14/s com áudio: https://fal.ai/models/fal-ai/kling-video/o3/pro/reference-to-video/llms.txt

### 4. Descartados: OpenAI (Sora) e Google (Veo via Gemini API)

- **OpenAI:** "The Sora 2 models and Videos API were shut down on September 24, 2026", "No one-to-one replacement API is available": https://developers.openai.com/api/docs/guides/video-generation. As imagens GPT Image continuam disponíveis, cobradas por token (US$ 30 por 1M de tokens de saída de imagem): https://developers.openai.com/api/docs/pricing. Também dá para usá-las pela ElevenLabs.
- **Google:** "The Veo 3.1 Preview in the Gemini API has been shut down" em 2026-10-22. A recomendação é migrar para o Gemini Omni Flash (clipes de 3 a 15 s) ou para a Gemini Enterprise Agent Platform: https://aistudio.google.com/docs/video. As imagens Nano Banana seguem na Gemini API, por exemplo Gemini 3.1 Flash Image a US$ 0,067 em 1K: https://aistudio.google.com/docs/pricing. **Não aprofundei** a Omni Flash nem a Enterprise Agent Platform.

## Pontos que valem para qualquer fornecedor

- **Vídeos de cerca de 60 s:** nenhum modelo passa de 30 s por clipe (Seedance 2.5 e Wan 3.0, com 30 s, são os maiores). Para chegar a 60 s, use `video-extend` (Higgsfield Seedance 2.5) ou gere 2 a 4 clipes e concatene com ffmpeg num worker.
- **Feed 4:5 em vídeo:** os principais modelos de vídeo não aceitam 4:5. Gere em 3:4 ou 1:1 e recorte ou faça letterbox.
- **Tempo de geração:** nenhum fornecedor publica valores típicos. A OpenAI dizia "several minutes" para o Sora, o que serve de ordem de grandeza (não verificado para os outros). Meça num spike antes de definir timeouts e o TTL dos jobs.
- **Retenção:** baixe o output para storage próprio (S3/R2) assim que o job terminar. A URL dura cerca de 1 h na ElevenLabs e 7 dias na Higgsfield.

## Recomendação

**Integrar a Higgsfield API como gerador principal.**

1. É a opção mais barata nos preços de lista. Por exemplo, 60 s de Seedance 2.0 saem por cerca de US$ 4,80 (60 × US$ 0,080, a partir de, a 480p) contra cerca de US$ 14,50 no fal (60 × US$ 0,2419, a 720p). As resoluções não são iguais, então a comparação é só indicativa.
2. O contrato de API está maduro: OpenAPI, `Idempotency-Key`, `/estimate`, webhook com Standard Webhooks e fallback de polling. Encaixa direto numa fila BullMQ do NestJS.
3. O Soul ID via API garante consistência de personagem, e o Seedance 2.5 aceita referências e extend para vídeos longos.
4. O uso comercial não depende do plano.

**Riscos:** a Higgsfield treina modelos com o conteúdo fora do Enterprise; as páginas de preço são inconsistentes; não há SLA público fora do Enterprise.

**Plano B: fal.ai.** Usa o mesmo padrão submit → `request_id` → webhook/polling (a Higgsfield até se diz compatível com o fluxo fal/Replicate em https://higgsfield.ai/higgsfield-api), e o catálogo é muito parecido (Seedance, Kling, Wan, Nano Banana). Atrás de uma porta `MediaGenerator` com dois adapters, a troca fica barata. Antes de usar em produção, valide juridicamente a cláusula 4(a) dos Termos.

**ElevenLabs** fica como complemento para narração, música e efeitos sonoros dos Reels. Como gerador de imagem e vídeo, só se houver motivo para centralizar tudo num fornecedor e aceitar o Pro mais o custo em créditos não publicado.

## Próximos passos sugeridos

- Fazer um spike com cerca de US$ 25 na Higgsfield: SOUL v1 em 4:5, Seedance 2.0 em 9:16 a 720p por 15 s e Soul ID. Medir latência e custo real com `/estimate`, e verificar se sai marca d'água.
- Repetir o mesmo prompt no fal para ter a base do plano B.
