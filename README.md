# Weekly Content Radar

An autonomous **content opportunity scanner** that runs every Monday at 8am.
It scans the web for trends in your niche, picks the three timeliest content
opportunities, and emails you a ready-to-publish digest with copy, hashtags
and a hero image for each one.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![n8n](https://img.shields.io/badge/n8n-v1.x-orange.svg)](https://n8n.io)
[![Claude](https://img.shields.io/badge/Claude-Sonnet%204-7aa2f7.svg)](https://docs.anthropic.com)
[![Perplexity](https://img.shields.io/badge/Perplexity-Sonar-teal.svg)](https://docs.perplexity.ai)

## What it does

```
Monday 8am cron
       │
       ▼
Perplexity (web scan, last 7 days for your niche)
       │
       ▼
Claude — extract top 3 content opportunities (JSON)
       │
       ▼
For each opportunity:
   ├─ Claude — write headline, caption, hashtags, image prompt
   └─ fal.ai Flux Schnell — generate hero image
       │
       ▼
Aggregate 3 cards into one HTML email and send it
```

End-to-end runtime: ~30–60 seconds (3 image generations dominate).

## Why this exists

If your job touches content marketing, you know the loop: scroll three feeds,
read four newsletters, eyeball the trends, brief the designer, write the
caption, generate the image, ship. Half a day, every week, every niche.

This radar runs all of that on Monday morning before you sit down. By 8:01am
you have three pre-baked content opportunities in your inbox — copy and
image included — that you can publish, edit, or discard. The job moves from
"do it from scratch" to "approve or skip."

## Demo niche

The default `.env` is configured for **pet care** — universal, visually
rich, and a good test for image generation. Change one line to point it at
any niche: specialty coffee, fintech, sustainable fashion, B2B SaaS,
whatever. The pipeline doesn't care.

```bash
RADAR_NICHE="pet care, dog products, cat products, pet wellness"
# RADAR_NICHE="specialty coffee, third-wave coffee, espresso equipment"
# RADAR_NICHE="personal finance, budgeting apps, investing basics"
```

## Quick start

1. **Import the workflow:** in n8n, **Workflows → Import from File** →
   pick [`workflows/weekly-content-radar.json`](workflows/weekly-content-radar.json).
2. **Set environment variables** in n8n (Settings → Variables on Cloud, or
   `-e` flags on Docker):

   ```bash
   ANTHROPIC_API_KEY=sk-ant-...     # https://console.anthropic.com
   PERPLEXITY_API_KEY=pplx-...      # https://www.perplexity.ai/settings/api
   FAL_API_KEY=...                  # https://fal.ai/dashboard/keys
   RADAR_NICHE=pet care, dog products, cat products, pet wellness
   RADAR_PLATFORM=Instagram
   RADAR_TONE=casual and warm
   RADAR_LANGUAGE=pt-BR
   RADAR_RECIPIENT_EMAIL=you@example.com
   ```

3. **Configure the SMTP credential** on the **Send Email Digest** node
   (Gmail with app password, SendGrid, Mailgun, etc).
4. **Activate** the workflow. Monday at 8am you'll get the first digest.

To test immediately, click the cron node and hit **Execute Workflow** to
trigger a run on demand.

Full setup walkthrough in [`docs/setup.md`](docs/setup.md).

## What an output looks like

A single email with **three cards**, each shaped like:

```
┌─────────────────────────────────────────────┐
│ OPPORTUNITY 1                               │
│ ─────────                                   │
│ Headline (8 words max, hook-driven)         │
│ Audience: <segment> · Why now: <reason>     │
│                                             │
│ ┌──────────────────────────────────┐        │
│ │  AI-generated hero image          │       │
│ │  (1024×1024, brand-neutral)       │       │
│ └──────────────────────────────────┘        │
│                                             │
│ Caption (2-3 sentences for the platform)    │
│ #5 #relevant #hashtags                      │
│                                             │
│ ▾ Strategist notes                          │
│   Title · Angle · Image prompt              │
└─────────────────────────────────────────────┘
```

A sample run for the pet-care niche is in [`examples/sample-run.md`](examples/sample-run.md).

## Configuration

Everything is driven by environment variables. To re-target the radar at a
different niche, audience or platform, change one line and re-run.

| Variable | Purpose | Default |
|---|---|---|
| `RADAR_NICHE` | Comma-separated keywords for the weekly web scan | pet care, dog products, cat products, pet wellness |
| `RADAR_PLATFORM` | Target platform (Instagram, LinkedIn, TikTok, blog) | Instagram |
| `RADAR_TONE` | Tone of voice for the copywriter | casual and warm |
| `RADAR_LANGUAGE` | Language for the post copy | pt-BR |
| `RADAR_RECIPIENT_EMAIL` | Where the digest is sent | (required) |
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
| fal.ai Flux Schnell (×3 images) | ~$0.009 |
| **Total per weekly run** | **~$0.027** |

Roughly **$1.40 per year** to keep the radar running. Compare with the time
saved per week by skipping the manual scan-write-design loop.

## Project structure

```
weekly-content-radar/
├── workflows/
│   └── weekly-content-radar.json   # Importable n8n workflow (10 nodes)
├── prompts/
│   ├── extract-opportunities.md    # Prompt for the "top 3" extraction step
│   ├── write-copy.md               # Prompt for headline + caption + hashtags
│   └── README.md                   # A/B testing methodology
├── docs/
│   ├── setup.md                    # End-to-end deploy in ~10 minutes
│   ├── architecture.md             # Flow diagram, design decisions
│   └── troubleshooting.md          # Known failure modes and fixes
├── examples/
│   └── sample-run.md               # Sample output (pet-care niche)
├── LICENSE
└── README.md
```

## Extending this

Common extensions, in increasing order of effort:

- **Multi-recipient.** Replace the single recipient with a Sheets lookup
  and BCC the digest to a subscriber list.
- **Multi-niche.** Loop over an array of niches in the `.env`, run one
  pipeline per niche, send segmented digests.
- **Approval workflow.** Insert a Telegram / Slack approval step between
  generation and email — only approved cards ship.
- **Auto-publish.** Replace email with a direct post to Instagram / X /
  LinkedIn via their respective APIs (or via Buffer / Hootsuite).
- **Better image model.** Swap Flux Schnell for Flux Pro (4× cost, sharper
  detail) or Nano Banana (better at typography in images).

## When this is the wrong tool

- You need **brand-perfect output**. The image model produces generic
  hero images. If you have a strict brand kit, treat the output as a
  starting point, not a final asset.
- You need **fact-checked content**. Claude grounds on the Perplexity
  search results but doesn't verify them. Don't publish anything you
  haven't read.
- You're in a **regulated niche** (medical, legal, financial advice).
  Generated content can hallucinate claims; ship with a human reviewer.

## License

MIT. See [LICENSE](LICENSE).

---

Built by [Leonardo Canteiro](https://github.com/leocanteiro). If you fork
this and run it for a niche I haven't tried, open a PR with your `.env`
recipe — I'm collecting them.
