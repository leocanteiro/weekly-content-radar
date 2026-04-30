# Prompt — Extract Top 3 Opportunities

This is the prompt for the **Claude — Extract Top 3** node. It takes
the raw web-search output from Perplexity, the citations Perplexity
returns, and a list of recently-covered topics from the Sheets log,
and reduces them to three actionable content opportunities.

## System prompt

```
You are a content strategist. Given recent web search results about a niche,
identify the TOP 3 content opportunities a marketing team should act on
this week.

Return ONLY a JSON object (no markdown fences, no prose) with this shape:
{
  "opportunities": [
    { "title": string (max 10 words, hook-driven),
      "angle": string (1 sentence — the unique narrative angle),
      "audience": string (1 short phrase — who this resonates with),
      "why_now": string (1 sentence — why this is timely THIS week),
      "sources": array of integers — indices (1-based) from the CITATIONS
                 list below that ground this opportunity. Pick 1-3 most
                 relevant. }
  ]
}

Rules:
- Pick opportunities that are DIFFERENT from each other in angle/audience.
- Avoid generic topics — be specific.
- Don't pick anything older than 7 days.
- DO NOT REPEAT topics from the AVOID list (if provided).
- Each opportunity must reference at least 1 citation index in `sources`
  (and at most 3).
- Output must be a single parseable JSON object.
```

## User message template

```
NICHE: {{ RADAR_NICHE }}

WEEKLY SIGNALS (from web search):

{{ Perplexity output }}

CITATIONS (use these indices in the "sources" field):
[1] https://...
[2] https://...
[3] https://...
...

AVOID — topics already covered in the last 4 weeks (do NOT repeat):
- Past title 1
- Past title 2
- ...

Return the 3 best opportunities as JSON.
```

The `CITATIONS` block is included only when Perplexity returns citations
(it always does for `sonar`). The `AVOID` block is included only when
the Sheets log has rows (skipped on the very first run).

## Why these choices

- **"DIFFERENT from each other"** — without this constraint, Claude
  produces three near-duplicate opportunities (often three takes on
  the same trending topic).
- **"Avoid generic topics"** — counters the model's bias toward
  "evergreen pet care tips" and pushes it to surface specifics.
- **`why_now` field** — forces Claude to commit to timeliness, which
  filters out opportunities that would have been just as valid six
  months ago.
- **`sources` as numbered indices, not URLs** — saves ~5× tokens vs
  passing raw URLs in the response. Parse step deterministically maps
  back to URLs.
- **AVOID list** — the topic-memory feature. Without it, week-2 of a
  strong trend repeats verbatim. The list is sourced from the last 12
  rows of the Sheets log.
- **Explicit JSON schema** — more reliable than `response_format`
  parameters for raw HTTP usage, because we want guaranteed
  parseability without binding to a specific SDK.

## Tested alternatives

| Variation | Result |
|---|---|
| "Pick 5 opportunities" | Drops in quality; opp #4–5 noticeably weaker than #1–3. |
| "Score each 0–10" | Claude inflates scores; useless signal. |
| Removing `why_now` | Output drifts to generic listicle topics. |
| Markdown bullets instead of JSON | Parsing breaks ~10% of the time. |
| Passing URLs directly (no indices) | Higher token cost, less reliable than indices. |
| Skipping AVOID block on empty log | Works fine — pipeline self-bootstraps. |

## Failure mode handling

The downstream **Parse + Split Opportunities** Code node strips
` ```json ` fences as a fallback. If you see parse errors in
production, that fallback is your first line of defense — review the
prompt only if it triggers frequently.
