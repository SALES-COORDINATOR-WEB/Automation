# Social-Media Lead Automation → Coordinator CRM

Goal: every social-media lead (Facebook, Instagram, LinkedIn, Google, WhatsApp, Website)
lands automatically in the Coordinator CRM → Lead Management, 24/7.

All channels post to ONE secured endpoint on your CRM:

```
POST  http://<YOUR_PUBLIC_URL>/api/leads/intake
Header:  x-api-key: 3365b7eeab445045673deb819bf5876b72b4b7766e780f67cb1a0c9ed1a57bf5
Content-Type: application/json

Body:
{
  "fullName": "John Doe",
  "email": "john@example.com",
  "phone": "+91 90000 00000",
  "message": "Interested in PEB shed",
  "source": "meta_ads",        // see source values below
  "campaign": "Summer PEB Campaign",
  "receivedAt": "2026-06-27T10:00:00Z"
}
```

Recognised `source` values → how they show in the CRM:
- `meta_ads` / `meta` → **Meta Leads** (use for Facebook AND Instagram lead ads)
- `linkedin` → **LinkedIn Leads**
- `google_ads` → **Meta Leads** group
- `website` → **Website Enquiry**
- `whatsapp` → **WhatsApp**
- `referral` → **Referral**
- `cold` → **Cold Calling**
- `email` (default) → **Email**

The endpoint returns `{ success: true, id: "LD-1042" }` and the lead appears in
Lead Management immediately (status "New Lead", Unassigned).

---

## ⚠️ IMPORTANT: n8n Cloud cannot reach `localhost`

Your n8n is cloud-hosted (tescodigitals2026projects.app.n8n.cloud). It CANNOT call
`http://localhost:5000`. You must expose the CRM backend with a public URL first:

**Option A – Quick tunnel (for testing):** install cloudflared or ngrok and run:
```
ngrok http 5000           # gives e.g. https://abc123.ngrok-free.app
```
Then use `https://abc123.ngrok-free.app/api/leads/intake` as the URL in n8n.

**Option B – Production:** deploy the backend (Render/Railway/VPS) and use that
HTTPS URL. Also add the public URL to the backend `.env` `CLIENT_URL` / CORS if needed.

Whichever you pick, replace `<YOUR_PUBLIC_URL>` everywhere below.

---

## Facebook / Instagram (native n8n node — easiest)

1. n8n → **Add workflow**.
2. **+** → search **Facebook Lead Ads Trigger** → add it.
3. Connect your Facebook account, pick the **Page** and the **lead form**.
4. **+** → add **HTTP Request** node:
   - Method: **POST**
   - URL: `https://<YOUR_PUBLIC_URL>/api/leads/intake`
   - Authentication: None
   - **Send Headers: ON** → add `x-api-key` = `3365b7eeab445045673deb819bf5876b72b4b7766e780f67cb1a0c9ed1a57bf5`
   - **Send Body: ON**, Body Content Type: **JSON**, and map:
     ```
     fullName  =  {{ $json.full_name || $json.field_data.full_name }}
     email     =  {{ $json.email || $json.field_data.email }}
     phone     =  {{ $json.phone_number || $json.field_data.phone_number }}
     source    =  meta_ads
     campaign  =  {{ $json.ad_name || $json.campaign_name }}
     receivedAt=  {{ $json.created_time }}
     ```
     (Field names depend on your lead form — open the trigger's test output to see the exact keys.)
5. Draw a line from the Facebook node → HTTP Request node.
6. Test with Facebook's **Lead Ads Testing Tool**, confirm the lead shows in the CRM.
7. Toggle **Active** ON.

Instagram lead ads flow through the same Facebook Lead Ads Trigger (same Page) — keep `source: meta_ads`.

---

## Any other channel (LinkedIn, Google, Website form, WhatsApp) — universal webhook

Use one **Webhook** workflow that accepts leads from anywhere and forwards them.

1. New workflow → **+** → **Webhook** node:
   - HTTP Method: **POST**, Path: `social-lead`
   - Copy the **Production URL** n8n gives you (e.g. `.../webhook/social-lead`).
2. **+** → **HTTP Request** node, same config as above (URL, `x-api-key` header, JSON body),
   but map from the incoming webhook fields, e.g.:
   ```
   fullName  =  {{ $json.body.name }}
   email     =  {{ $json.body.email }}
   phone     =  {{ $json.body.phone }}
   source    =  {{ $json.body.source }}      // sender sends "linkedin" / "google_ads" / "website" ...
   campaign  =  {{ $json.body.campaign }}
   ```
3. Connect Webhook → HTTP Request. Activate.
4. Point each platform at the webhook URL:
   - **LinkedIn Lead Gen** → Zapier/Make → POST to the webhook with `source: "linkedin"`.
   - **Google Ads lead form extension** → webhook with `source: "google_ads"`.
   - **Website contact form** → POST directly to the webhook with `source: "website"`.
   - **WhatsApp** (Cloud API/Twilio) → webhook with `source: "whatsapp"`.

---

## Verify

- Send a test lead from each channel.
- Open Coordinator CRM → **Lead Management** — the new lead appears at the top with the
  correct source tag, status "New Lead", Unassigned. The coordinator then assigns it to a manager.

A starter workflow you can import is in this folder: `n8n-lead-intake.workflow.json`
(Workflow → ⋯ → Import from File). After import, set the URL to your public URL and
reconnect the Facebook credential.
