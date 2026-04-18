# Lead Capture → Airtable + Slack + Welcome Email

A drop-in [n8n](https://n8n.io) workflow that turns any contact form on your website into a fully-orchestrated sales pipeline: every lead hits your CRM, pings your sales channel, and gets an instant personalized reply.

> Part of my Fiverr gig series — demo workflows that show what I build.
> Need this plugged into YOUR stack? → [Order on Fiverr](https://www.fiverr.com/bigloudshop/build-you-a-custom-n8n-automation-to-save-you-hours-of-manual-work)

---

## What it does

```
┌───────────────┐    ┌──────────────┐    ┌─────────────┐    ┌──────────────┐
│  Webhook      │──▶ │ Validate +   │──▶ │  Airtable   │──▶ │  Slack       │
│  POST /lead   │    │ Normalize    │    │  CREATE row │    │  #new-leads  │
└───────────────┘    └──────────────┘    └─────────────┘    └───────┬──────┘
                                                                    │
                                         ┌──────────────────────────┘
                                         ▼
                                  ┌──────────────────┐
                                  │ Welcome Email    │
                                  │ (personalized)   │
                                  └──────────────────┘
```

Any form platform works — Webflow, Framer, Tally, Typeform, Google Forms, a hand-rolled HTML form. Point its webhook at n8n and everything downstream runs in under 3 seconds.

## Why it's useful

- No more leads getting lost in inbox noise
- Your sales team sees every lead in Slack with one-click CRM link
- The prospect gets a response inside a minute — huge credibility bump
- All logged in Airtable: email, name, company, source, timestamp, UTM params if present

## Import + setup

1. **Import** `workflow.json` into n8n
2. **Credentials:**
   - Airtable — Personal Access Token
   - Slack — Webhook URL for the target channel (or OAuth for more control)
   - Gmail or SendGrid — your pick for the welcome email
3. **Point your form at the webhook**
   - Copy the n8n webhook URL from the first node (looks like `https://your-n8n.example.com/webhook/abc-123`)
   - Paste that into your form platform's "Submit URL" or webhook integration
4. **Set Airtable base + table**
   - Create an Airtable base with columns: `email`, `name`, `company`, `source`, `created_at`, `utm_source`, `utm_campaign`, `utm_medium`
   - Point the Airtable node at it
5. **Test** — submit your form with fake data → confirm Airtable row, Slack message, welcome email
6. Activate the workflow

## Required credentials

| Service | What you need |
|---|---|
| Airtable | [Personal Access Token](https://airtable.com/create/tokens) with `data.records:write` on the specific base |
| Slack | [Incoming Webhook](https://api.slack.com/messaging/webhooks) for the channel where leads should appear |
| Gmail / SendGrid | For the outbound welcome email. Gmail OAuth is free; SendGrid gives better deliverability for volume |

## What makes this production-ready (not a toy demo)

- **Validates email format** and drops obvious spam submissions (honeypot + regex)
- **Retries** on Airtable or Slack failure so nothing is lost
- **De-dupes** on email address within a 24h window (so one person spamming your form doesn't spam your sales team)
- **Normalizes names** (capitalizes, strips extra whitespace) before insertion
- **Captures UTM params** from the referring URL for marketing attribution

## Variations

- HubSpot or Salesforce instead of Airtable
- Discord instead of Slack
- Twilio SMS to a cell phone instead of (or alongside) Slack
- Lead scoring: pass the submission to Claude/GPT to classify "hot / warm / cold" based on company + role, and route hot leads directly to a phone call queue
- Conditional welcome email: different copy for SMBs vs enterprises based on company size lookup

All buildable in the same n8n instance. [Message me on Fiverr](https://www.fiverr.com/bigloudshop/build-you-a-custom-n8n-automation-to-save-you-hours-of-manual-work) with your stack and I'll scope any of these.

## License

MIT — use, fork, remix freely.
