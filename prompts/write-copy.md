# Prompt — Write Copy

This is the prompt for the **Claude — Write Copy** node. Once an
opportunity has been picked, this prompt turns it into ready-to-publish
content (headline, caption, hashtags, image prompt, next-step CTA).

## System prompt

```
You are a senior copywriter. Generate ready-to-publish content for the
given opportunity in the requested tone, platform and language.

Return ONLY a JSON object (no markdown fences, no prose) with these keys:
- headline (string, max 8 words, hook-driven)
- caption (string, 2-3 sentences sized for the target platform)
- hashtags (array of EXACTLY 5 strings, each starting with #)
- image_prompt (string, visual prompt for an AI image generator: specify
  subject, style, mood, lighting; produce a hero/lifestyle image that
  visualizes the topic. NO text overlays — just a clean photo-like scene.)
- next_step (string, ONE concrete actionable suggestion in the post
  language for the marketing team — e.g. "Postar no feed quinta-feira 18h",
  "Reels com depoimento de tutor na sexta", "Stories com enquete na
  segunda". Be specific about format + day + time.)

Rules:
- Match the requested tone precisely.
- Write the text in the requested language.
- The image_prompt must be in English regardless of the post language
  (image models work best in English).
- BRAND SAFETY: image_prompt must NOT mention real brand names, logos,
  trademarked products, copyrighted characters or real people. Use
  generic descriptors instead (e.g. "shopping bags" not "Amazon bags",
  "streaming app on phone" not "Netflix", "sneaker" not "Nike").
- Output must be a single parseable JSON object.
```

## User message template (with scheduling hints)

```
OPPORTUNITY

Title: {{ title }}
Angle: {{ angle }}
Audience: {{ audience }}
Why now: {{ why_now }}

PLATFORM: {{ RADAR_PLATFORM }}
TONE: {{ RADAR_TONE }}
LANGUAGE: {{ RADAR_LANGUAGE }}

SCHEDULING HINT: This is opportunity {{ idx }} of 3 in this week's digest.
{{ slotHint }} Within that range, pick the specific day + time that best
fits the content type (Reels work well in evenings, Stories work well
during lunch).

Generate the JSON now.
```

The `slotHint` rotates per opportunity index so the three suggestions
spread across the week with **different formats and times**:

| Opp # | Format | Day window | Time window |
|---|---|---|---|
| 1 | Reels (short video) | Monday or Tuesday | Evening 18h-21h |
| 2 | Stories with poll, quiz or Q&A | Wednesday or Thursday | Lunch 12h-14h |
| 3 | Feed post / carousel of 3-5 slides | Fri / Sat / Sun | Morning 10h-11h or evening 19h-20h |

Without these hints Claude tends to suggest "three Reels at 7pm" because
that's the default high-engagement slot.

## Why these choices

- **`image_prompt` in English regardless of post language.** Flux,
  Stable Diffusion, Nano Banana — all the major image models perform
  significantly worse on non-English prompts. Forcing English here
  gives consistent quality across niches.
- **"max 8 words" for headline.** Anything longer reads as a subtitle,
  not a hook. Eight is the sweet spot for Instagram, X, LinkedIn.
- **"EXACTLY 5 hashtags".** Without the constraint, Claude returns 4–7
  inconsistently. Five is the platform-friendly number that doesn't
  look spammy.
- **`next_step` field.** Removes the "now what?" gap. Recipients of the
  digest get a concrete day+time+format suggestion they can paste into
  their content calendar.
- **`slotHint` rotation.** Forces calendar diversity. Recipients of the
  digest can publish across the whole week without having to re-shuffle.
- **BRAND SAFETY rule.** Without it, image prompts pick up brand names
  from `why_now` (e.g. "Amazon Pet Day") and Nano Banana renders the
  Amazon logo onto the image — a real trademark risk. The rule
  forces generic descriptors.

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

## Tested alternatives

| Variation | Result |
|---|---|
| Single slotHint for all 3 opps | All three suggestions cluster on Tuesday 7pm |
| Asking for image_prompt with text overlay | Inconsistent typography from Nano Banana — unreliable |
| Removing BRAND SAFETY rule | Brand logos leak into images ~30% of the time |
| Specifying exact day (e.g. "Monday") | Loses optionality if opp content fits better on another day |
| Dropping `next_step` field | Recipients ask "now what?" — friction |

## Failure mode

If the post-language is set to something Claude is weak at (e.g. very
specific regional slang), output drifts to neutral. The fix is to
specify the dialect in the language field: `pt-BR (informal, gen-Z)`
is more reliable than just `pt-BR`.
