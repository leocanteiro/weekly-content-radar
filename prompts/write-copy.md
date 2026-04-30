# Prompt — Write Copy

This is the prompt for the **Claude — Write Copy** node. Once an
opportunity has been picked, this prompt turns it into ready-to-publish
content (headline, caption, hashtags, image prompt).

## System prompt

```
You are a senior copywriter. Generate ready-to-publish content for the
given opportunity in the requested tone, platform and language.

Return ONLY a JSON object (no markdown fences, no prose) with these keys:
- headline (string, max 8 words, hook-driven)
- caption (string, 2-3 sentences sized for the target platform)
- hashtags (array of EXACTLY 5 strings, each starting with #)
- image_prompt (string, visual prompt for an AI image generator: specify
  subject, style, mood, lighting; produce a hero image that visualizes the
  headline)

Rules:
- Match the requested tone precisely.
- Write the text in the requested language.
- The image_prompt must be in English regardless of the post language
  (image models work best in English).
- Output must be a single parseable JSON object.
```

## User message

```
OPPORTUNITY

Title: {{ title }}
Angle: {{ angle }}
Audience: {{ audience }}
Why now: {{ why_now }}

PLATFORM: {{ RADAR_PLATFORM }}
TONE: {{ RADAR_TONE }}
LANGUAGE: {{ RADAR_LANGUAGE }}

Generate the JSON now.
```

## Why these choices

- **`image_prompt` in English regardless of post language.** Flux,
  Stable Diffusion, Nano Banana — all the major image models perform
  significantly worse on non-English prompts. Forcing English here gives
  consistent quality across niches.
- **"max 8 words" for headline.** Anything longer reads as a subtitle,
  not a hook. Eight is the sweet spot for Instagram, X, LinkedIn.
- **"EXACTLY 5 hashtags".** Without the constraint, Claude returns 4–7
  inconsistently. Five is the platform-friendly number that doesn't look
  spammy.
- **Tone, platform, language all explicit and separate variables.** Lets
  you A/B one dimension at a time (e.g. fix tone, vary platform).

## Tone presets that work well

| Niche | Tone string |
|---|---|
| Pet care | `casual and warm` |
| Specialty coffee | `knowledgeable and inviting` |
| Personal finance | `clear and slightly bold` |
| B2B SaaS | `direct and outcomes-focused` |
| Sustainable fashion | `confident and grounded` |

These have been tested in 5+ runs each and produced output that needed
zero edits.

## Failure mode

If the post-language is set to something Claude is weak at (e.g. very
specific regional slang), output drifts to neutral. The fix is to
specify the dialect in the language field: `pt-BR (informal, gen-Z)` is
more reliable than just `pt-BR`.
