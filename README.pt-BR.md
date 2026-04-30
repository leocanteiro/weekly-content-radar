# Weekly Content Radar

[🇺🇸 English](README.md) · [🇧🇷 Português](README.pt-BR.md)

Um **radar autônomo de oportunidades de conteúdo** que roda toda
segunda-feira às 8h. Escaneia a web atrás de tendências do nicho que
você definir, escolhe as três oportunidades mais oportunas, gera copy
+ imagem hero pra cada uma, e te manda um digest pronto pra publicar
por e-mail. Cada execução é registrada no Google Sheets com uso de
tokens por oportunidade — assim o custo fica observável.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![n8n](https://img.shields.io/badge/n8n-v1.x-orange.svg)](https://n8n.io)
[![Claude](https://img.shields.io/badge/Claude-Sonnet%204-7aa2f7.svg)](https://docs.anthropic.com)
[![Perplexity](https://img.shields.io/badge/Perplexity-Sonar-teal.svg)](https://docs.perplexity.ai)
[![fal.ai](https://img.shields.io/badge/fal.ai-Nano%20Banana%202-purple.svg)](https://fal.ai)

## O que faz

```
Cron segunda 8h
       │
       ▼
Sheets — lê últimas 4 semanas de tópicos  (memória anti-repetição)
       │
       ▼
Perplexity Sonar — scan dos últimos 7 dias do nicho  (retorna conteúdo + citations)
       │
       ▼
Claude — extrai TOP 3 oportunidades, embasadas nas citations, evitando repetições
       │
       ▼
Para cada oportunidade (3 em paralelo):
   ├─ Claude — escreve headline, caption, 5 hashtags, image_prompt, next_step
   └─ fal.ai Nano Banana 2 — gera imagem hero
       │
       ▼
Monta 3 cards e bifurca:
   ├─ Aggregate + Render HTML  →  Gmail — envia digest
   └─ Build Log Rows           →  Sheets — append do log por opp (timestamp, tokens, custo)
```

Tempo total de execução: ~30–60 segundos. Custo por execução: ~$0,27
nos modelos default.

## Por que existe

Se seu trabalho toca marketing de conteúdo, você conhece o ciclo:
scrolla três feeds, lê quatro newsletters, eyebola as tendências,
brifa o designer, escreve a caption, gera a imagem, publica. Meio
expediente, toda semana, todo nicho.

Esse radar roda tudo isso na manhã de segunda antes de você sentar.
Às 8h01 você tem três oportunidades de conteúdo prontas no e-mail —
copy e imagem incluídos — pra publicar, editar ou descartar. O
trabalho deixa de ser "fazer do zero" e vira "aprovar ou pular".

## Funcionalidades

A pipeline já vem com features que tiram ela do nível "hello world":

- **🧠 Memória de tópicos (anti-repetição)** — antes de cada execução,
  o radar lê os últimos 12 títulos logados no Google Sheets e instrui
  o Claude a EVITAR esses temas. Tendência de comida fresh-cooked de
  duas semanas atrás não volta como oportunidade #1 na próxima
  segunda.
- **📚 Source citations** — o Perplexity retorna URLs numeradas a
  cada scan. O Claude é obrigado a citar pelo menos um índice de
  citation por oportunidade. O e-mail mostra `[1] [2] [3]` clicáveis
  em cada card pra quem recebe verificar a tendência em segundos.
- **🗓️ Variação de formato + horário** — as oportunidades #1/#2/#3
  caem em formatos diferentes (Reels / Stories / Feed) e em
  dia+hora diferentes ao longo da semana. Sem mais "três Reels às
  19h".
- **🎨 Imagens brand-safe** — os prompts de imagem são restritos a
  nunca mencionar marcas reais, logos, produtos com trademark ou
  pessoas reais. Saída padrão é uma foto lifestyle limpa que um
  designer finaliza no Canva.
- **📊 Log por oportunidade** — uma linha no Google Sheets por opp
  com 18 colunas, incluindo uso de tokens e URL da imagem. Dá pra
  calcular custo semanal, rastrear cobertura de tópicos ou
  realimentar com dados de engajamento.
- **💸 Design consciente de custo** — o tracking de tokens expõe o
  custo real por execução (~$0,27 nos defaults). Trocar pra Haiku 4
  + Flux Schnell baixa pra menos de $0,03 se orçamento importa mais
  que o salto de qualidade.

## Nicho de demo

O `.env` default está configurado pra **pet care** — universal,
visualmente rico, e bom teste pra geração de imagens. Trocar uma env
var aponta pra qualquer nicho: café especial, fintech, moda
sustentável, B2B SaaS, o que for. A pipeline não liga.

```bash
RADAR_NICHE="pet care, dog products, cat products, pet wellness"
# RADAR_NICHE="café especial, third wave, equipamentos espresso"
# RADAR_NICHE="finanças pessoais, apps de orçamento, investimentos"
```

## Quick start

1. **Importe o workflow** — no n8n: **Workflows → Import from File**
   → escolha [`workflows/weekly-content-radar.json`](workflows/weekly-content-radar.json).
2. **Crie a planilha de log** — siga a estrutura em
   [`docs/setup.md`](docs/setup.md) (uma aba `Runs Log`, 18 colunas).
3. **Configure as env vars** no n8n:

   ```bash
   ANTHROPIC_API_KEY=sk-ant-...
   PERPLEXITY_API_KEY=pplx-...
   FAL_API_KEY=...
   SHEET_ID=<id-da-sua-planilha-na-url>
   RADAR_NICHE=pet care, dog products, cat products, pet wellness
   RADAR_PLATFORM=Instagram
   RADAR_TONE=casual and warm
   RADAR_LANGUAGE=pt-BR
   RADAR_RECIPIENT_EMAIL=voce@exemplo.com
   ```

4. **Vincule as credentials** dos nodes Claude / fal.ai / Gmail /
   Sheets (o JSON vem com IDs placeholder).
5. **Ative** o workflow. Segunda 8h chega o primeiro digest.

Pra testar imediatamente, clica no node Cron e em **Execute Workflow**
pra disparar uma execução sob demanda. Walkthrough completo em
[`docs/setup.md`](docs/setup.md).

## Como o output se parece

Um único e-mail com **três cards**, cada um no formato:

```
┌─────────────────────────────────────────────┐
│ OPPORTUNITY 1                               │
│ Headline (máx 8 palavras, hook-driven)      │
│ Audience: <segmento> · Why now: <motivo>    │
│                                             │
│ ┌──────────────────────────────────┐        │
│ │  Imagem hero gerada por IA        │       │
│ │  (1024×1024, brand-neutral)       │       │
│ └──────────────────────────────────┘        │
│                                             │
│ Caption (2-3 frases, dimensionada)          │
│ #5 #hashtags #relevantes                    │
│                                             │
│ ┌─────────────────────────────────┐         │
│ │ 📌 PRÓXIMO PASSO                 │        │
│ │ Reels terça 19h                  │        │
│ └─────────────────────────────────┘         │
│                                             │
│ Fontes: [1] [2]                             │
│                                             │
│ ▾ Strategist notes                          │
│   Title · Angle · Image prompt              │
└─────────────────────────────────────────────┘
```

Exemplo de execução pro nicho pet-care em
[`examples/sample-run.md`](examples/sample-run.md).

## Configuração

Tudo via variáveis de ambiente. Pra apontar o radar pra outro nicho,
audiência, idioma ou plataforma, muda uma linha e roda de novo.

| Variável | Função | Default |
|---|---|---|
| `RADAR_NICHE` | Palavras-chave do scan semanal | pet care, dog products, cat products, pet wellness |
| `RADAR_PLATFORM` | Plataforma alvo | Instagram |
| `RADAR_TONE` | Tom de voz | casual and warm |
| `RADAR_LANGUAGE` | Idioma do post | pt-BR |
| `RADAR_RECIPIENT_EMAIL` | Pra quem o digest vai | (obrigatório) |
| `SHEET_ID` | ID da planilha de logs | (obrigatório) |
| `ANTHROPIC_API_KEY` | Chave Claude | — |
| `PERPLEXITY_API_KEY` | Chave Perplexity Sonar | — |
| `FAL_API_KEY` | Chave fal.ai pra imagens | — |

## Custo por execução

Aproximado (preços abril/2026):

| Componente | Custo |
|---|---|
| Perplexity Sonar (1 busca) | ~$0,005 |
| Claude Sonnet 4 — etapa extract | ~$0,004 |
| Claude Sonnet 4 — etapa copy (×3) | ~$0,009 |
| Nano Banana 2 (×3 imagens) | ~$0,24 |
| **Total por execução semanal** | **~$0,26** |

Cerca de $13,50/ano pra manter o radar rodando. Nano Banana 2 é o
maior custo; se você não precisa da qualidade dele (tipografia em
imagens, fotorealismo), troca pra Flux Schnell a ~$0,003/imagem e o
total cai pra ~$0,027/execução.

## Geração de imagem — atual vs production-grade

Por padrão o radar gera uma **foto hero/lifestyle limpa** pra cada
oportunidade — uma cena foto-realista brand-neutral que visualiza o
tópico, sem texto ou logos. Funciona bem como asset inicial que um
designer finaliza no Canva ou Figma, ou pra fluxos onde o time
prefere sobrepor a copy em pós-produção.

Pra times que querem o digest entregando **posts 100% finalizados,
prontos pra publicar**, há dois caminhos no roadmap:

### Brand kit mode (intermediário)

Adicionar quatro env vars: `BRAND_NAME`, `BRAND_LOGO_URL`,
`BRAND_COLORS`, `BRAND_STYLE` (ex.: `"moderno, dark, gradiente"`).
Trocar o endpoint da fal.ai de `fal-ai/nano-banana-2` para
`fal-ai/nano-banana-2/edit` e passar a URL do logo como input image.
O Nano Banana compõe o asset da marca na cena com posicionamento e
paleta consistentes. Custo segue ~$0,08/imagem.

Caminho certo quando uma equipe usa o radar pra uma única marca.
Precisa de assets reais — sem eles a demo parece fake.

### Templating mode (produção)

Substituir a renderização de texto-na-imagem por uma camada de
templating. O modelo de imagem gera só a cena visual (fundo,
subject), e uma ferramenta como
[Bannerbear](https://www.bannerbear.com/),
[Placid](https://placid.app/) ou
[htmlcsstoimage](https://htmlcsstoimage.com/) sobrepõe:

- Tipografia da headline pixel-perfect (sua fonte de marca exata)
- Logo em posição fixa
- Callouts de stats em cores da marca
- Gráficos opcionais de CTA

Caminho certo pra agências atendendo várias marcas ou conteúdo que
precisa parecer indistinguível de output de designer. Custo extra
~$0,05–$0,20 por imagem dependendo da ferramenta.

## Estrutura do projeto

```
weekly-content-radar/
├── workflows/
│   └── weekly-content-radar.json   # Workflow n8n importável (16 nodes)
├── prompts/
│   ├── extract-opportunities.md    # Prompt da etapa "top 3"
│   ├── write-copy.md               # Prompt headline + caption + hashtags + next_step
│   └── README.md                   # Metodologia A/B
├── docs/
│   ├── setup.md                    # Deploy end-to-end + schema da planilha
│   ├── architecture.md             # Diagrama, decisões de design, escala
│   └── troubleshooting.md          # Modos de falha e fixes
├── examples/
│   └── sample-run.md               # Output exemplo (nicho pet-care)
├── LICENSE
├── README.md                       # Inglês
└── README.pt-BR.md                 # Português (este arquivo)
```

## Roadmap

Em ordem aproximada de prioridade:

- **Multi-recipient** — substituir o destinatário único por busca em
  Sheets e mandar o digest pra lista de assinantes (BCC).
- **Multi-niche** — loop em um array de nichos no env, uma pipeline
  por nicho, digests segmentados.
- **Brand kit (intermediário)** — passar logo + paleta da marca pro
  Nano Banana via edit mode pra output branded consistente.
- **Templating (produção)** — camada Bannerbear / Placid pra posts
  branded pixel-perfect.
- **Workflow de aprovação** — inserir step Telegram / Slack entre
  geração e e-mail — só os cards aprovados são enviados.
- **Auto-publish no Instagram** — substituir e-mail por publicação
  direta via Meta Graph API. Escutar "aprovado" no e-mail do digest
  e disparar o post automaticamente.
- **Loop de feedback de engajamento** — rastrear quais cards foram
  publicados e como performaram; realimentar como sinal positivo /
  negativo no prompt da semana seguinte.
- **Modelo de imagem mais barato** — trocar Nano Banana 2 por Flux
  Schnell (~30× mais barato e rápido, qualidade menor em texto e
  fotorealismo).

## Quando isso NÃO é a ferramenta certa

- Você precisa de **output brand-perfect**. O modo default produz
  imagens hero genéricas. Se você tem brand kit estrito, trate o
  output como ponto de partida ou suba pro modo brand-kit / templating
  acima.
- Você precisa de **conteúdo verificado por fato**. O Claude embasa
  em resultados do Perplexity mas não verifica. Não publique nada
  que você não leu.
- Você está em **nicho regulado** (médico, jurídico, conselho
  financeiro). Conteúdo gerado pode alucinar claims; sempre publique
  com revisor humano.

## Licença

MIT. Ver [LICENSE](LICENSE).

---

Construído por [Leonardo Canteiro](https://github.com/leocanteiro). Se
você forkar isso e rodar pra um nicho que não testei, abre PR com sua
receita de `.env` — estou colecionando.
