# Prompt — Extract Top 3 Opportunities

This is the prompt for the **Claude — Extract Top 3** node. It takes the
raw web-search output from Perplexity and reduces it to three actionable
content opportunities.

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
      "why_now": string (1 sentence — why this is timely THIS week) }
  ]
}

Rules:
- Pick opportunities that are DIFFERENT from each other in angle/audience.
- Avoid generic topics — be specific.
- Don't pick anything older than 7 days.
- Output must be a single parseable JSON object.
```

## User message

```
NICHE: {{ RADAR_NICHE }}

WEEKLY SIGNALS (from web search):

{{ Perplexity output }}

Return the 3 best opportunities as JSON.
```

## Why these choices

- **"DIFFERENT from each other"** — without this constraint, Claude tends
  to produce three near-duplicate opportunities (e.g. three takes on the
  same trending topic).
- **"Avoid generic topics"** — counters the model's bias toward "evergreen
  pet care tips" and pushes it to surface specifics.
- **`why_now` field** — forces Claude to commit to timeliness, which
  filters out opportunities that would have been just as valid six months
  ago.
- **Explicit JSON schema in the prompt** — more reliable than
  `response_format` parameters for n8n use, because we want guaranteed
  parseability without binding to a specific SDK.

## Tested alternatives

| Variation | Result |
|---|---|
| "Pick 5 opportunities" | Drops in quality; 5 doesn't surface a new tier of insight after 3. |
| "Score each 0–10" | Claude inflates scores; useless signal. |
| Removing `why_now` | Output drifts to generic listicle topics. |
| Markdown bullets instead of JSON | Parsing breaks ~10% of the time. |

## Failure mode handling

The downstream **Parse + Split Opportunities** Code node strips ` ```json `
fences as a fallback. If you see parse errors in production, that fallback
is your first line of defense — review the prompt only if it triggers
frequently.
