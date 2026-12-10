# Qual gerador de imagem e vídeo integrar

Type: research
Status: resolved
Blocked by: -
Research: branch `research/geradores-de-midia`, arquivo `.scratch/gestao-contas-instagram/research/geradores-de-midia.md`
Map: [Gestão e crescimento de contas próprias do Instagram](../map.md)

## Question

Comparar Higgsfield, ElevenLabs e 1–2 alternativas com API pública: existe API programática estável; autenticação; modelos de imagem e vídeo disponíveis; proporções e durações compatíveis com Feed, Reels e Stories; tempo de geração; modelo assíncrono (webhook ou polling); preço por imagem e por segundo de vídeo; licença de uso comercial do conteúdo gerado; consistência de estilo/personagem entre posts.

## Answer

Detalhes, tabela e citações: branch `research/geradores-de-midia`, `.scratch/gestao-contas-instagram/research/geradores-de-midia.md` (preços vistos em 10/12/2026).

- **Recomendado: Higgsfield API** — REST assíncrona com OpenAPI, auth `Authorization: Key ID:SECRET`, webhook assinado ou polling, `Idempotency-Key`, `/estimate` de custo prévio. Soul 2 ~US$ 0,0032/imagem; Seedance 2.0 a partir de US$ 0,080/s, 2.5 a partir de US$ 0,118/s. Soul ID treinável por API (consistência de personagem). Uso comercial em qualquer plano; fora do Enterprise o conteúdo pode treinar modelos.
- **Plano B: fal.ai** — mesmo padrão assíncrono, mais caro (Seedance 2.0 Fast US$ 0,2419/s 720p); termos falam em "personal or internal business use" → validar antes.
- **ElevenLabs** — imagem/vídeo exige plano Pro e não publica custo por geração; melhor como fonte de áudio (narração, música, efeitos) para Reels.
- **Descartados**: OpenAI Sora 2 API (desligada 24/09/2026), Veo 3.1 Preview na Gemini API (desligado 22/10/2026).
- **Impacto no desenho**: clipes máximos de 30 s → vídeos longos exigem extensão ou concatenação (ffmpeg); sem 4:5 em vídeo → gerar 3:4 e recortar; tempo de geração não documentado → medir (ticket [Medir tempo e custo reais da Higgsfield](12-medir-higgsfield.md)); URLs de resultado expiram (Higgsfield 7 dias, ElevenLabs ~1 h) → baixar para storage próprio ao concluir.
- **A confirmar**: marca d'água na saída via API, Soul ID combinado com Seedance via API, divergência de limites de concorrência entre páginas de preço.
