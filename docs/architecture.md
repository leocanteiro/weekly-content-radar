# Architecture

## The full pipeline

```
┌──────────────────────┐
│  Cron — Monday 8am   │  Schedule trigger (configurable)
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Perplexity Sonar    │  POST /chat/completions
│  (web scan)          │  Surfaces last-7-days signals for the niche
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Claude — Extract 3  │  Distills 8 signals into 3 actionable opps
│  (Sonnet 4)          │  Returns: { opportunities: [...3] }
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Parse + Split       │  Code node — JSON parse + emit 3 items
│  (Code)              │
└──────────┬───────────┘
           │  3 items downstream
           ▼
┌──────────────────────┐
│  Claude — Write Copy │  Per item: headline, caption, hashtags, image_prompt
│  (Sonnet 4)          │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Parse Copy          │  Code node — parse + carry context
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  fal.ai — Image      │  POST /flux/schnell
│  (Flux Schnell)      │  Generates 1024×1024 hero image per opp
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Build Card          │  Code node — bundle each opp into a "card"
└──────────┬───────────┘
           │
           ▼  3 cards
┌──────────────────────┐
│  Aggregate + Render  │  Code node — collect 3 cards, build HTML email
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Send Email Digest   │  SMTP — single email, three cards inside
└──────────────────────┘
```

10 nodes, ~30–60s end-to-end (image generation dominates).

## Key design decisions

### Why separate "extract" and "write copy" Claude calls

Could be one call (`take search results, return 3 ready-to-publish posts`).
We split it because:

- **Iterability.** Extract is a strategy task; copy is an execution
  task. They have different failure modes and different prompts to
  tune. Splitting makes A/B faster.
- **Diversity guarantee.** With one call, Claude often correlates copy
  to all three opps in the same voice. Two calls force a fresh context
  per copy, increasing variation.
- **Token budget.** A combined call would push above 4k output tokens
  and slow throughput.

### Why split-then-aggregate instead of a single bulk call

n8n's strength is per-item parallelism. After the split, the **Write
Copy → fal.ai → Build Card** chain runs three times in parallel. This
takes total runtime from ~90s (sequential) to ~30s (parallel image
generation is the bottleneck).

### Why Flux Schnell over Flux Pro

Schnell:
- ~$0.003 per image vs ~$0.025 for Pro
- ~2s generation vs ~6s
- Quality drop is small for hero-image use; the difference shows in
  fine detail (text in image, photographic realism)

For a weekly digest where images are illustrative, Schnell is the
right call. Switch to Pro when the email is going to a paying customer.

### Why HTML email (not Markdown or plain text)

- HTML renders the same in Gmail, Outlook, Apple Mail, mobile clients.
- Cards look like cards (border, padding) — Markdown can't do that
  reliably across clients.
- Lets us hide "strategist notes" behind a `<details>` toggle so the
  surface stays clean but the metadata is one click away.

### Why three opportunities, not five

- Empirically, opp #4 and #5 from the same week are usually noticeably
  weaker than #1–3. Including them dilutes the digest.
- Three fits in a glance; five requires scrolling.
- Token cost for the extract step doesn't change much, but copy + image
  cost would scale linearly. Three is the cost-quality sweet spot.

## Failure modes and where they're handled

| Failure | Where | Mitigation |
|---|---|---|
| Claude wraps JSON in markdown fences | Parse + Split, Parse Copy | Both Code nodes strip fences as fallback |
| Perplexity returns 401 | Perplexity node | Caller sees error in n8n; check `PERPLEXITY_API_KEY` |
| fal.ai safety block | fal.ai node | Returns error in `images` field; Build Card emits empty `imageUrl`; email renders the card text-only |
| Empty `cards` array reaches email | Aggregate node | Email still sends with "no opportunities this week" if all 3 fail |
| SMTP timeout | Send Email | n8n retries automatically; manual re-trigger of the workflow re-uses the same data if cached |

## Cost-performance levers

If you need to optimize:

| Lever | Direction | Effect |
|---|---|---|
| `model` in Write Copy | Sonnet → Haiku | -75% cost, slight quality drop |
| Flux Schnell → Schnell w/ smaller `image_size` | square_hd → square (1024 → 512) | -30% time |
| Flux → Stable Diffusion XL | Schnell → SDXL | comparable cost, different style |
| `num_images=1` → `num_images=2` | Pick best of 2 in a Code node | +100% image cost, ~30% better visuals |
| Skip image generation for nicies that don't need them | Add IF node | -33% cost, text-only digest |
