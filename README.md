# Weekly Content Radar

[🇺🇸 English](README.md) · [🇧🇷 Português](README.pt-BR.md)

An autonomous **content opportunity radar** that runs every Monday at 8am.
It scans the web for trends in your niche, picks the three timeliest
content opportunities, generates copy + a hero image for each, and emails
you a ready-to-publish digest. Every run is logged to Google Sheets with
per-opportunity token usage so cost stays observable.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![n8n](https://img.shields.io/badge/n8n-v1.x-orange.svg)](https://n8n.io)
[![Claude](https://img.shields.io/badge/Claude-Sonnet%204-7aa2f7.svg)](https://docs.anthropic.com)
[![Perplexity](https://img.shields.io/badge/Perplexity-Sonar-teal.svg)](https://docs.perplexity.ai)
[![fal.ai](https://img.shields.io/badge/fal.ai-Nano%20Banana%202-purple.svg)](https://fal.ai)

## What it does

```
Monday 8am cron
       │
       ▼
Sheets — read last 4 weeks of topics  (anti-repeat memory)
       │
       ▼
Perplexity Sonar — last-7-days scan for the niche  (returns content + citations)
       │
       ▼
Claude — extract TOP 3 opportunities, grounded in citations, avoiding repeats
       │
       ▼
For each opportunity (3 in parallel):
   ├─ Claude — write headline, caption, 5 hashtags, image_prompt, next_step
   └─ fal.ai Nano Banana 2 — generate hero image
       │
       ▼
Build 3 cards, then fan out:
   ├─ Aggregate + Render HTML  →  Gmail — send digest
   └─ Build Log Rows           →  Sheets — append per-opp log (timestamp, tokens, cost signal)
```

End-to-end runtime: ~30–60 seconds. Cost per run: ~$0.27 at default models.

## Why this exists

If your job touches content marketing, you know the loop: scroll three
feeds, read four newsletters, eyeball the trends, brief the designer,
write the caption, generate the image, ship. Half a day, every week,
every niche.

This radar runs all of that on Monday morning before you sit down. By
8:01am you have three pre-baked content opportunities in your inbox —
copy and image included — that you can publish, edit, or discard. The
job moves from "do it from scratch" to "approve or skip".

## Features

The pipeline ships with several quality features that take it beyond a
"hello world" content generator:

- **🧠 Topic memory (anti-repeat)** — before each run, the radar reads
  the last 12 logged titles from Google Sheets and instructs Claude to
  AVOID those exact themes. Two-week-old fresh-cooked-food trend won't
  resurface as opportunity #1 next Monday.
- **📚 Source citations** — Perplexity returns numbered URLs with each
  scan. Claude must cite at least one citation index per opportunity.
  The email shows clickable `[1] [2] [3]` links per card so the
  recipient can verify the trend in seconds.
- **🗓️ Format + time variation** — opportunities #1/#2/#3 are forced
  into different formats (Reels / Stories / Feed) and different
  day+time slots across the week. No more "three Reels at 7pm".
- **🎨 Brand-safe images** — image prompts are constrained to never
  reference real brand names, logos, trademarked products or real
  people. Default output is a clean lifestyle/hero photo a designer
  can finish in Canva.
- **📊 Per-opportunity logging** — Google Sheets row per opp with all
  18 fields including token usage and image URL. You can compute
  weekly cost, track topic coverage, or feed engagement data back as
  signal.
- **💸 Cost-aware design** — token tracking surfaces real per-run cost
  (~$0.27 at defaults). Swap to Haiku 4 + Flux Schnell to drop below
  $0.03 if budget matters more than the quality bump.

## Demo niche

The default `.env` is configured for **pet care** — universal, visually
rich, and a good test for image generation. Change one env var to point
it at any niche: specialty coffee, fintech, sustainable fashion, B2B
SaaS, whatever. The pipeline doesn't care.

```bash
RADAR_NICHE="pet care, dog products, cat products, pet wellness"
# RADAR_NICHE="specialty coffee, third-wave coffee, espresso equipment"
# RADAR_NICHE="personal finance, budgeting apps, investing basics"
```

## Quick start

1. **Import the workflow** — in n8n, **Workflows → Import from File** →
   pick [`workflows/weekly-content-radar.json`](workflows/weekly-content-radar.json).
2. **Create the Google Sheets log** — copy the structure from
   [`docs/setup.md`](docs/setup.md) (one tab named `Runs Log`, 18
   columns).
3. **Set env vars** in n8n:

   ```bash
   ANTHROPIC_API_KEY=sk-ant-...
   PERPLEXITY_API_KEY=pplx-...
   FAL_API_KEY=...
   SHEET_ID=<your-sheet-id-from-the-url>
   RADAR_NICHE=pet care, dog products, cat products, pet wellness
   RADAR_PLATFORM=Instagram
   RADAR_TONE=casual and warm
   RADAR_LANGUAGE=pt-BR
   RADAR_RECIPIENT_EMAIL=you@example.com
   ```

4. **Wire credentials** on the Claude / fal.ai / Gmail / Sheets nodes
   (the JSON ships with placeholder IDs).
5. **Activate** the workflow. Monday at 8am you'll get the first digest.

To test immediately, click the cron node and hit **Execute Workflow**
to trigger a run on demand. Full setup walkthrough in
[`docs/setup.md`](docs/setup.md).

## What an output looks like

A single email with **three cards**, each shaped like:

```
┌─────────────────────────────────────────────┐
│ OPPORTUNITY 1                               │
│ Headline (8 words max, hook-driven)         │
│ Audience: <segment> · Why now: <reason>     │
│                                             │
│ ┌──────────────────────────────────┐        │
│ │  AI-generated hero image          │       │
│ │  (1024×1024, brand-neutral)       │       │
│ └──────────────────────────────────┘        │
│                                             │
│ Caption (2-3 sentences, platform-sized)     │
│ #5 #relevant #hashtags                      │
│                                             │
│ ┌─────────────────────────────────┐         │
│ │ 📌 NEXT STEP                     │        │
│ │ Reels Tuesday 7pm                │        │
│ └─────────────────────────────────┘         │
│                                             │
│ Sources: [1] [2]                            │
│                                             │
│ ▾ Strategist notes                          │
│   Title · Angle · Image prompt              │
└─────────────────────────────────────────────┘
```

A sample run for the pet-care niche is in
[`examples/sample-run.md`](examples/sample-run.md).

## Configuration

Everything is driven by environment variables. To re-target the radar
at a different niche, audience, language or platform, change one line
and re-run.

| Variable | Purpose | Default |
|---|---|---|
| `RADAR_NICHE` | Comma-separated keywords for the weekly web scan | pet care, dog products, cat products, pet wellness |
| `RADAR_PLATFORM` | Target platform | Instagram |
| `RADAR_TONE` | Tone of voice | casual and warm |
| `RADAR_LANGUAGE` | Language of post copy | pt-BR |
| `RADAR_RECIPIENT_EMAIL` | Where the digest is sent | (required) |
| `SHEET_ID` | Google Sheets document ID for logs | (required) |
| `ANTHROPIC_API_KEY` | Claude API key | — |
| `PERPLEXITY_API_KEY` | Perplexity Sonar API key | — |
| `FAL_API_KEY` | fal.ai key for image generation | — |

## Cost per run

Approximate (April 2026 pricing):

| Component | Cost |
|---|---|
| Perplexity Sonar (1 search) | ~$0.005 |
| Claude Sonnet 4 — extract step | ~$0.004 |
| Claude Sonnet 4 — copy step (×3) | ~$0.009 |
| Nano Banana 2 (×3 images) | ~$0.24 |
| **Total per weekly run** | **~$0.26** |

About $13.50 per year to keep the radar running. Nano Banana 2 is the
most expensive line item; if you don't need its quality (typography in
images, photorealistic detail), swap to Flux Schnell at ~$0.003/image
and total drops to ~$0.027/run.

## Image generation — current vs production-grade

Out of the box the radar generates a **clean hero/lifestyle image** for
each opportunity — a brand-neutral photo-like scene that visualizes the
topic, with no text or logos baked in. This works well as a starting
asset that a designer can finish in Canva or Figma, or for
content-marketing flows where the team prefers to overlay copy in
post-production.

For teams that want the digest to ship **fully designed, publish-ready
posts**, there are two upgrade paths in the roadmap:

### Brand kit mode (intermediate)

Add four env vars: `BRAND_NAME`, `BRAND_LOGO_URL`, `BRAND_COLORS`,
`BRAND_STYLE` (e.g. `"modern, dark, gradient"`). Switch the fal.ai
endpoint from `fal-ai/nano-banana-2` to `fal-ai/nano-banana-2/edit` and
pass the logo URL as an input image. Nano Banana then composites the
brand asset into the scene with consistent placement and palette.
Cost stays around $0.08/image.

This is the right path when one team owns the radar and ships under a
single brand. Needs real brand assets — without them the demo looks
fake.

### Templating mode (production)

Replace the in-image text rendering with a templating layer. The image
model generates only the visual scene (background, subject), and a
tool like [Bannerbear](https://www.bannerbear.com/),
[Placid](https://placid.app/) or
[htmlcsstoimage](https://htmlcsstoimage.com/) overlays:

- Pixel-perfect headline typography (your exact brand font)
- Logo at fixed position
- Stat callouts in branded colors
- Optional CTA button graphics

This is the right path for agencies serving multiple brands or for
content that needs to look indistinguishable from a designer's output.
Cost adds ~$0.05–$0.20 per image depending on the templating tool.

## Project structure

```
weekly-content-radar/
├── workflows/
│   └── weekly-content-radar.json   # Importable n8n workflow (16 nodes)
├── prompts/
│   ├── extract-opportunities.md    # Prompt for the "top 3" extraction step
│   ├── write-copy.md               # Prompt for headline + caption + hashtags + next_step
│   └── README.md                   # A/B testing methodology
├── docs/
│   ├── setup.md                    # End-to-end deploy + Sheets schema
│   ├── architecture.md             # Flow diagram, design decisions, scaling notes
│   └── troubleshooting.md          # Known failure modes and fixes
├── examples/
│   └── sample-run.md               # Sample output (pet-care niche)
├── LICENSE
├── README.md                       # English (this file)
└── README.pt-BR.md                 # Portuguese
```

## Roadmap

In rough priority order:

- **Multi-recipient** — replace the single recipient with a Sheets
  lookup and BCC the digest to a subscriber list.
- **Multi-niche** — loop over an array of niches in the env, run one
  pipeline per niche, send segmented digests.
- **Brand kit (intermediate)** — pass logo + brand palette to Nano
  Banana via edit mode for consistent branded output.
- **Templating (production)** — Bannerbear / Placid layer for
  pixel-perfect branded posts.
- **Approval workflow** — insert a Telegram / Slack approval step
  between generation and email — only approved cards ship.
- **Auto-publish to Instagram** — replace email with direct
  publishing via Meta Graph API. Listen for an "approve" reply on the
  digest email and trigger the post automatically.
- **Engagement feedback loop** — track which suggested cards got
  published and how they performed; feed back into the next week's
  prompt as positive/negative signal.
- **Cheaper image model** — swap Nano Banana 2 for Flux Schnell (~30×
  cheaper, faster, lower fidelity on text-in-image and photorealism).

## When this is the wrong tool

- You need **brand-perfect output**. The default mode produces generic
  hero images. If you have a strict brand kit, treat the output as a
  starting point or upgrade to brand-kit / templating modes above.
- You need **fact-checked content**. Claude grounds on Perplexity's
  search results but doesn't verify them. Don't publish anything you
  haven't read.
- You're in a **regulated niche** (medical, legal, financial advice).
  Generated content can hallucinate claims; always ship with a human
  reviewer.

## License

MIT. See [LICENSE](LICENSE).

---

Built by [Leonardo Canteiro](https://github.com/leocanteiro). If you
fork this and run it for a niche I haven't tried, open a PR with your
`.env` recipe — I'm collecting them.
