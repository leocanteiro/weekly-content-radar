# Setup

End-to-end deployment in about 10 minutes.

## 1. Get the API keys

| Service | Where | What to copy |
|---|---|---|
| Anthropic | <https://console.anthropic.com> → Settings → API Keys | Key starting with `sk-ant-` |
| Perplexity | <https://www.perplexity.ai/settings/api> | Key starting with `pplx-` |
| fal.ai | <https://fal.ai/dashboard/keys> | Long alphanumeric token |

Each service has a free tier or trial credits — enough to run the radar
for a couple of weeks while you tune.

## 2. Import the workflow into n8n

1. **Workflows → Import from File**.
2. Select `workflows/weekly-content-radar.json`.
3. n8n will warn that the email node has a missing credential — that's
   expected and we fix it in step 4.

## 3. Set environment variables

### n8n Cloud

Settings → **Variables** → add each of:

```
ANTHROPIC_API_KEY     = sk-ant-...
PERPLEXITY_API_KEY    = pplx-...
FAL_API_KEY           = ...
RADAR_NICHE           = pet care, dog products, cat products, pet wellness
RADAR_PLATFORM        = Instagram
RADAR_TONE            = casual and warm
RADAR_LANGUAGE        = pt-BR
RADAR_RECIPIENT_EMAIL = you@example.com
```

### Self-hosted (Docker)

Pass them as `-e` flags or in `docker-compose.yml`:

```yaml
environment:
  - ANTHROPIC_API_KEY=sk-ant-...
  - PERPLEXITY_API_KEY=pplx-...
  - FAL_API_KEY=...
  - RADAR_NICHE=pet care, dog products, cat products, pet wellness
  - RADAR_PLATFORM=Instagram
  - RADAR_TONE=casual and warm
  - RADAR_LANGUAGE=pt-BR
  - RADAR_RECIPIENT_EMAIL=you@example.com
```

Restart n8n after adding.

## 4. Configure the SMTP credential

The **Send Email Digest** node needs an outbound email account. You have
two options:

**Quick (Gmail with app password, free, rate-limited but fine for 1
weekly run):**

1. Enable 2-step verification on the Gmail account you want to send
   from.
2. <https://myaccount.google.com/apppasswords> → create an app password
   for "n8n".
3. In n8n, open the **Send Email Digest** node → **Credential to connect
   with** → **Create New** → fill in:
   - Host: `smtp.gmail.com`
   - Port: `465`
   - User: your full Gmail address
   - Password: the app password (16 characters)
   - SSL/TLS: enabled

**Production (transactional service, better deliverability):**

Use SendGrid / Postmark / Mailgun / SES — same setup, your provider's
SMTP details. Recommended once you start sending to a list.

## 5. Test the workflow

1. Open the imported workflow.
2. Click the **Cron — Monday 8am** node.
3. Click **Execute Workflow** (top-right).
4. Watch the run. After ~30–60 seconds the email should land in
   `RADAR_RECIPIENT_EMAIL`.

If the run fails, the [`troubleshooting.md`](troubleshooting.md) guide
covers the common cases.

## 6. Activate

Toggle the workflow **Active** in the top-right. The cron will fire every
Monday at 8am UTC. To change the schedule, edit the cron expression in
the trigger node:

| Schedule | Cron expression |
|---|---|
| Every Monday 8am | `0 8 * * 1` |
| Every weekday 8am | `0 8 * * 1-5` |
| First of the month | `0 8 1 * *` |
| Twice a week (Mon, Thu) | `0 8 * * 1,4` |

## 7. Subscribe more recipients (optional)

Out of the box the radar emails one address. To send to a list:

1. Add a **Google Sheets** node before the email step that reads a list
   of subscribers.
2. Replace the static `RADAR_RECIPIENT_EMAIL` with the sheet output —
   either as a comma-separated To: header, or as a per-recipient loop.
3. Consider rate limits and one-click unsubscribe if the list is over
   ~50 people.
