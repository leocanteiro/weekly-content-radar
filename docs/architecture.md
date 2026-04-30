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
│  (web scan)          │  Returns content + citations[] for last 7 days
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Sheets — Read       │  Read past runs from log sheet (anti-repeat memory)
│  Recent Topics       │  alwaysOutputData: handles empty sheet on first run
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Build Extract Body  │  Code — assembles the Claude payload, including:
│                      │  - Perplexity content (escaped via JSON.stringify)
│                      │  - CITATIONS numbered for grounding
│                      │  - AVOID list (last 12 logged titles)
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Claude — Extract 3  │  Distills 8 signals into 3 actionable opps
│  (Sonnet 4)          │  Returns: { opportunities: [{...}, sources: [n,n]] }
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Parse + Split       │  Code — JSON parse + emit 3 items
│                      │  Resolves citation indices into real URLs per opp
└──────────┬───────────┘
           │  3 items downstream
           ▼
┌──────────────────────┐
│  Build Copy Body     │  Code — per-opp Claude payload with VARIED slot hints:
│                      │  - Opp 1: Reels, early week, evening
│                      │  - Opp 2: Stories, mid week, lunch
│                      │  - Opp 3: Feed/Carousel, late week, morning or evening
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Claude — Write Copy │  Per item: headline, caption, hashtags, image_prompt, next_step
│  (Sonnet 4)          │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Parse Copy          │  Code — parse + carry context (incl. sources URLs)
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Build Image Body    │  Code — per-opp fal.ai payload with brand-safe prompt
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  fal.ai — Image      │  POST /nano-banana-2
│  (Nano Banana 2)     │  Generates 1024×1024 hero image per opp
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Build Card          │  Code — bundle each opp into a 'card' object
└──────────┬───────────┘
           │  3 cards
           ▼
       ┌───┴───┐
       │       │
       ▼       ▼
 ┌─────────┐  ┌─────────────┐
 │ Aggregate│  │ Build Log   │  Code — flatten cards into Sheets row shape,
 │ + Render │  │ Rows        │  pull token usage from Claude calls per opp
 │ Email    │  └──────┬──────┘
 │ (HTML)   │         │
 └────┬─────┘         ▼
      │         ┌──────────────┐
      ▼         │ Sheets —     │  Append 3 rows (1 per opp)
 ┌─────────┐    │ Append Log   │  Auto-mapped via input field names matching
 │ Gmail — │    └──────────────┘  the 18 column headers
 │ Send    │
 │ Digest  │
 └─────────┘
```

16 nodes. ~30–60s end-to-end (image generation dominates). Email and
Sheets logging run in **parallel** after the Build Card step — if one
fails, the other still ships.

## Key design decisions

### Why a "topic memory" via Sheets read

Without anti-repeat, week-2 of a strong trend (e.g. "fresh-cooked dog
food explodes") repeats as opp #1 because Perplexity keeps surfacing
it. The radar would feel dumb after a month.

By reading the last 12 titles from the log and instructing Claude to
AVOID them, the model is forced to find a NEW angle on the same
trend, or surface a different opportunity entirely. This is a small
node but the most impactful quality lever in the pipeline.

### Why citations as numbered indices, not raw URLs

Passing 10 raw URLs to Claude inflates token cost and gives the model
no way to cleanly reference them. By presenting citations as
`[1] url, [2] url ...` and asking for `sources: [1, 3]` per opp, the
model:

- Outputs less (just integers, not URLs)
- Has to commit to which signals ground each opportunity
- Lets the Parse step deterministically map back to URLs

Tokens saved: ~5× per opp on the citation block.

### Why split "extract" and "write copy" into two Claude calls

Could be one call. We split because:

- **Iterability.** Extract is a strategy task; copy is execution. They
  have different failure modes and different prompts to tune.
- **Diversity guarantee.** With one call, Claude correlates copy
  across all three opps in the same voice. Two calls force a fresh
  context per copy, increasing variation.
- **Token budget.** A combined call would push above 4k output tokens
  and slow throughput.

### Why split-then-aggregate instead of a single bulk call

n8n's strength is per-item parallelism. After the split, the
**Write Copy → fal.ai → Build Card** chain runs three times in
parallel. This takes total runtime from ~90s (sequential) to ~30s
(parallel image generation is the bottleneck).

### Why Build Card branches into Email + Sheets

Side-by-side parallel paths after Build Card:

- Aggregate + Render Email → Gmail
- Build Log Rows → Sheets Append

If Sheets has an outage, the email still ships. If Gmail times out,
the log is still written. Both consume the same 3 cards independently.

### Why Nano Banana 2 over Flux

Nano Banana 2 (Google's Gemini 3.1 Flash image model, served via
fal.ai):

- Significantly better at **text rendering** for the optional
  templating mode
- Stronger photorealism and brand consistency across multiple
  generations of the same prompt
- ~$0.08 per image vs ~$0.003 for Flux Schnell

The cost gap (~30×) is real but the email goes to a marketing
audience that judges output by visual quality. Use Flux Schnell when
you want to optimize cost and the images are illustrative rather than
final-asset.

If you swap, change the URL in the **fal.ai** node from
`fal-ai/nano-banana-2` to `fal-ai/flux/schnell` and adjust the body
shape (`image_size: square_hd` instead of `aspect_ratio: 1:1`).

### Why HTML email (not Markdown or plain text)

- HTML renders consistently in Gmail, Outlook, Apple Mail, mobile
  clients.
- Cards look like cards (border, padding) — Markdown can't do that
  reliably across clients.
- Lets us hide "strategist notes" behind a `<details>` toggle so the
  surface stays clean but the metadata is one click away.

### Why three opportunities, not five

- Empirically, opp #4 and #5 from the same week are noticeably weaker
  than #1–3. Including them dilutes the digest.
- Three fits in a glance; five requires scrolling.
- Image cost scales linearly. Three is the cost-quality sweet spot.

## Failure modes and where they're handled

| Failure | Where | Mitigation |
|---|---|---|
| Claude wraps JSON in markdown fences | Parse Opportunities, Parse Copy | Both Code nodes strip fences as fallback |
| Perplexity returns 401 | Perplexity node | Caller sees error in n8n; check `PERPLEXITY_API_KEY` |
| Sheets is empty (first run) | Sheets — Read Recent | `alwaysOutputData: true` lets the run continue with empty topic memory |
| fal.ai safety block | fal.ai node | Returns error in `images` field; Build Card emits empty `imageUrl`; email renders the card text-only |
| Claude returns sources that don't exist | Parse Opportunities | `.filter(Boolean)` drops invalid indices silently |
| All three cards have same headline | Build Copy Body | Slot hints force format/day/time variation; AVOID list forces topic variation |
| Email fails to send | Gmail node | Sheets log was written first via parallel branch — at least the run is recoverable |

## Cost-performance levers

If you need to optimize:

| Lever | Direction | Effect |
|---|---|---|
| Claude `model` for Write Copy | Sonnet → Haiku | -75% cost, slight quality drop |
| Image model | Nano Banana 2 → Flux Schnell | -97% image cost, lower fidelity |
| Image generation per opp | num_images=1 → skip image entirely | -33% cost per run, text-only digest |
| Skip topic memory | remove Sheets Read | -1 API call/run, but content drifts to repetition |
| Skip image generation | remove fal.ai branch | text-only output, cost drops to ~$0.02 |
