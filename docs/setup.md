# Setup

End-to-end deployment in about 15 minutes.

## 1. Get the API keys

| Service | Where | What to copy |
|---|---|---|
| Anthropic | <https://console.anthropic.com> → Settings → API Keys | Key starting with `sk-ant-` |
| Perplexity | <https://www.perplexity.ai/settings/api> | Key starting with `pplx-` |
| fal.ai | <https://fal.ai/dashboard/keys> | Long alphanumeric token |

Each service has a free tier or trial credits — enough to run the
radar for a few weeks while you tune.

## 2. Create the Google Sheets log

The radar logs every run to a Google Sheet (one row per opportunity,
3 rows per execution). The same sheet is read at the start of each
run for anti-repeat memory.

### 2.1 Create the sheet

1. Go to <https://sheets.new>.
2. Rename the file to `Weekly Content Radar Logs` (or whatever you
   prefer).
3. Rename the default tab to **`Runs Log`** (case-sensitive).

### 2.2 Add the 18 column headers in row 1

Paste this row exactly into A1 (use tab as separator, or split into
columns):

```
Timestamp	Run ID	Niche	Language	Platform	Opp #	Title	Headline	Audience	Why Now	Caption	Hashtags	Image Prompt	Image URL	Next Step	Tokens In	Tokens Out	Status
```

That's columns **A through R** — 18 in total.

### 2.3 Polish the sheet

- **Bold row 1** (`Ctrl+B` after selecting `A1:R1`)
- **Apply a light gray background** to row 1 (Format → Fill color → light gray)
- **Freeze row 1** (View → Freeze → 1 row) so the header stays visible

### 2.4 Grab the sheet ID

From the URL `https://docs.google.com/spreadsheets/d/SHEET_ID/edit`,
copy `SHEET_ID`. You'll set this as `SHEET_ID` env var below.

## 3. Import the workflow into n8n

1. **Workflows → Import from File**.
2. Select `workflows/weekly-content-radar.json`.
3. n8n will warn that some credentials are missing — that's expected
   and we wire them in step 5.

## 4. Set environment variables

### n8n Cloud

Settings → **Variables** → add each of:

```
ANTHROPIC_API_KEY     = sk-ant-...
PERPLEXITY_API_KEY    = pplx-...
FAL_API_KEY           = ...
SHEET_ID              = <your-sheet-id-from-step-2.4>
RADAR_NICHE           = pet care, dog products, cat products, pet wellness
RADAR_PLATFORM        = Instagram
RADAR_TONE            = casual and warm
RADAR_LANGUAGE        = pt-BR
RADAR_RECIPIENT_EMAIL = you@example.com
```

### Self-hosted (Docker)

Pass them as `-e` flags or in `docker-compose.yml`. Restart n8n after.

## 5. Wire the credentials

The imported workflow has placeholder credential references. Open
each node below and either pick an existing credential or create one:

### 5.1 Claude (used by 2 nodes: `Claude — Extract Top 3`, `Claude — Write Copy`)

Type: **HTTP Header Auth (Generic Credential Type)**

- Name: `Claude API`
- Header name: `x-api-key`
- Header value: your `sk-ant-...` key

The same credential is used by both Claude nodes.

### 5.2 fal.ai (used by `fal.ai — Nano Banana 2`)

Type: **HTTP Header Auth**

- Name: `fal.ai`
- Header name: `Authorization`
- Header value: `Key <your-fal-key>` (literal `Key ` prefix + space + key)

### 5.3 Gmail (used by `Gmail — Send Digest`)

Type: **Gmail OAuth2 API**

- Click **Connect my account** and authorize n8n on the Gmail account
  you want to send from.

If you'd rather use SMTP (Gmail with app password, SendGrid, etc),
swap the Gmail node for the **Send Email** node — the message body
shape is identical.

### 5.4 Google Sheets (used by 2 nodes: `Sheets — Read Recent Topics`, `Sheets — Append Log`)

Type: **Google Sheets OAuth2 API**

- Click **Connect my account** and authorize n8n. Make sure the
  account has access to the sheet you created in step 2.

Both Sheets nodes use the same credential.

## 6. Test the workflow

1. Open the imported workflow.
2. Click the **Cron — Monday 8am** node.
3. Click **Execute Workflow** (top-right).
4. Watch the run. After ~30–60 seconds:
   - The email lands in `RADAR_RECIPIENT_EMAIL`
   - 3 new rows appear at the bottom of `Runs Log` in Google Sheets

If the run fails, see [`troubleshooting.md`](troubleshooting.md).

## 7. Activate

Toggle the workflow **Active** in the top-right. The cron will fire
every Monday at 8am UTC. To change the schedule, edit the cron
expression in the trigger node:

| Schedule | Cron expression |
|---|---|
| Every Monday 8am | `0 8 * * 1` |
| Every weekday 8am | `0 8 * * 1-5` |
| First of the month | `0 8 1 * *` |
| Twice a week (Mon, Thu) | `0 8 * * 1,4` |
