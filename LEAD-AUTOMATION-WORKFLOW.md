# Sales Coordinator CRM — Lead Automation Workflow (n8n)

This document describes how leads flow from external sources into the CRM through n8n,
how they are saved, and how the team and the lead are notified. It pairs with the
importable workflow at `automation/n8n/leads-automation.workflow.json`.

## 1. Architecture

```mermaid
flowchart LR
    subgraph Sources
      W[Website Form]
      A[Meta / Google Ads]
      M[WhatsApp / Email]
    end

    subgraph n8n["n8n — Lead Automation"]
      WH1[/Webhook: lead-website/]
      WH2[/Webhook: lead-ads/]
      WH3[/Webhook: lead-messaging/]
      N[Normalize to common schema]
      S[Save Lead to CRM<br/>POST /api/leads]
      T[Notify Sales Team]
      R{Has email?}
      AR[Auto-Reply to Lead]
      OK[Respond 200 to source]
    end

    subgraph CRM["Sales CRM Backend"]
      API[Express API]
      DB[(MongoDB)]
    end

    W --> WH1 --> N
    A --> WH2 --> N
    M --> WH3 --> N
    N --> S --> API --> DB
    S --> T
    S --> R
    R -- yes --> AR
    R -- no --> X[skip]
    S --> OK
```

## 2. Lead sources & webhook endpoints

Each source posts JSON to its own n8n webhook (production URLs look like
`https://<your-n8n-host>/webhook/<path>`):

| Source | Webhook path | Who calls it |
|--------|--------------|--------------|
| Website form | `lead-website` | Your site's form submit handler |
| Meta / Google ads | `lead-ads` | Meta Lead Ads / Google Lead Form webhook (or a Zapier/Make bridge) |
| WhatsApp / Email | `lead-messaging` | WhatsApp Business API / email parser |

> The three webhooks all feed the same downstream path, so adding a new source later
> only means adding one webhook + one normalize node.

## 3. Common lead schema

Every source is normalized into this shape before saving:

```json
{
  "fullName": "string",
  "email": "string",
  "phone": "string",
  "message": "string",
  "source": "website | meta_ads | google_ads | whatsapp | email",
  "campaign": "string",
  "receivedAt": "ISO-8601 timestamp"
}
```

Field mapping per source (edit the **Normalize** nodes if your real payloads differ):

| Common field | Website | Ads | Messaging |
|--------------|---------|-----|-----------|
| fullName | `body.name` / `body.full_name` | `body.full_name` | `body.name` / `body.profile_name` |
| email | `body.email` | `body.email` | `body.email` |
| phone | `body.phone` | `body.phone_number` | `body.from` |
| message | `body.message` | `body.message` | `body.text` |
| campaign | `body.campaign` / page | `body.campaign_name` | `inbound-message` |

## 4. CRM API contract

n8n saves the lead with a single authenticated call:

```
POST {{CRM_BASE_URL}}/api/leads
Headers:
  x-api-key: {{CRM_API_KEY}}
  Content-Type: application/json
Body: <common lead schema above>
```

Your backend needs to expose this route. A minimal Express handler:

```js
// routes/lead.routes.js
router.post('/', verifyApiKey, async (req, res, next) => {
  try {
    const lead = await Lead.create(req.body);
    res.status(201).json({ id: lead._id });
  } catch (err) { next(err); }
});
```

`verifyApiKey` simply checks `req.headers['x-api-key'] === process.env.N8N_API_KEY`.

## 5. Notifications & auto-reply

After a successful save the workflow fans out to three branches:

- **Notify Sales Team** — sends an HTML summary email to `SALES_TEAM_EMAIL`.
  Swap this node for Slack / WhatsApp if you prefer.
- **Auto-Reply to Lead** — only runs when the lead has an email (the `Has Email?`
  gate). Sends an acknowledgement. For WhatsApp-only leads, replace this with the
  WhatsApp Business node keyed on `phone`.
- **Respond OK** — returns `200 { status: "received" }` to the original source so
  forms and ad platforms get a clean acknowledgement.

## 6. Environment variables (set in n8n)

| Variable | Example | Used by |
|----------|---------|---------|
| `CRM_BASE_URL` | `https://api.yourcrm.com` | Save Lead to CRM |
| `CRM_API_KEY` | `long-random-secret` | Save Lead to CRM (header) |
| `SALES_TEAM_EMAIL` | `sales@yourcompany.com` | Notify Sales Team |
| `NOTIFY_FROM_EMAIL` | `no-reply@yourcompany.com` | Notifications + auto-reply |

In n8n: **Settings → Variables** (or host env). The email nodes also need an SMTP /
Gmail credential configured once in **Credentials**.

## 7. Setup steps

1. In n8n: **Workflows → Import from File** → select `leads-automation.workflow.json`.
2. Open each **Send Email** node and attach your SMTP/Gmail credential.
3. Set the environment variables from section 6.
4. Add the `POST /api/leads` route + API-key check to the CRM backend (section 4).
5. **Activate** the workflow, then copy the three production webhook URLs.
6. Point each source at its webhook:
   - Website form `action` / fetch → `lead-website` URL.
   - Meta/Google lead webhook (or bridge) → `lead-ads` URL.
   - WhatsApp/email parser → `lead-messaging` URL.
7. Test each source with a sample submission and confirm: lead in MongoDB, team email
   received, auto-reply sent.

## 8. Recommended next iterations

- **Dedupe**: before save, query the CRM by email/phone and update instead of insert.
- **Validation**: reject obviously invalid email/phone in a normalize step.
- **Auto-assignment**: round-robin a `assignedTo` field across coordinators.
- **Retry/queue**: enable n8n's error workflow so a CRM outage doesn't drop leads.
```
