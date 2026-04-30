# Prompts

Two prompts drive this workflow:

1. [`extract-opportunities.md`](extract-opportunities.md) — distills the
   web-search output into three actionable opportunities.
2. [`write-copy.md`](write-copy.md) — turns each opportunity into
   ready-to-publish copy + image prompt.

Both are kept here so you can iterate on them outside of n8n.

## A/B testing methodology

When changing either prompt:

1. **Duplicate the relevant Claude node** in the workflow and disable the
   original. Both run side by side against the same input.
2. **Change exactly one thing** in the candidate (e.g. add a constraint).
3. Run the workflow on **3 distinct niches** (pet care, finance, fashion)
   so you don't overfit to one domain.
4. Score each output 0–3 on:
   - **Format compliance** — does it parse? exact field shapes?
   - **Specificity** — would a marketer call this opportunity actionable?
   - **Diversity** — are the three opportunities genuinely different?
5. Keep the variant that wins on at least 2 of 3 dimensions. Document
   the change in a `CHANGELOG.md` here with date, niche tested, and
   before/after sample.

## Why this matters

Prompt changes ship in seconds and have no rollback by default. Without
discipline, prompts accumulate fixes for one-off bad outputs and slowly
get worse on average. Treat prompt edits like code changes: small,
reviewed, logged.

A typical prompt for a workflow like this stabilizes after 5–10
iterations. Capture the journey in Git so future-you can see what was
tried and rejected.

## Model considerations

The workflow uses `claude-sonnet-4-20250514` for both calls.

- **Extract step** — Sonnet is the right tier. Haiku 4 drops format
  compliance below 90%.
- **Copy step** — Haiku 4 works fine here (the task is simpler), and
  saves ~75% on cost. Swap if budget matters more than the marginal
  quality bump from Sonnet.
- **Opus 4** — overkill for both, unless you're targeting long-form
  content (LinkedIn carousels, blog posts).

The workflow's cost analysis in the root README assumes Sonnet for
both. If you switch to Haiku for the copy step, total per-run cost
drops from ~$0.027 to ~$0.018.
