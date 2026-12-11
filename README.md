# Sunrise Realty: Property Enquiry Website

A single-page real estate website for a Hyderabad-based agency. Visitors fill in an enquiry form, the data is sent to an **n8n** workflow through a webhook, and the agent instantly receives the lead as a **Telegram** message.

> Sunrise Realty is a demo brand used to showcase an enquiry-automation workflow. Stats, testimonials and claims on the page are placeholders.

## How it works

```
Visitor fills form  →  index.html (fetch POST)  →  n8n Webhook  →  Telegram message to agent
```

1. The visitor submits their name, phone/email, property type and requirements.
2. The page sends the data as JSON to an n8n webhook.
3. The n8n workflow formats the lead and sends it to the agent's Telegram chat.

## Features

- Responsive single-page design (desktop, tablet, mobile)
- Light and dark mode support
- Sections: hero, property categories, how it works, why us, testimonials, enquiry form
- Enquiry form with validation, loading state, and success/error messages
- Sticky mobile "Enquire now" bar
- No frameworks or build step. Just one HTML file.

## Tech stack

- HTML, CSS, vanilla JavaScript
- [n8n](https://n8n.io) for workflow automation
- Telegram Bot API for lead notifications
- Cloudflare Tunnel (`cloudflared`) to expose local n8n during development

## Form payload

The form posts this JSON to the webhook:

```json
{
  "name": "Ravi Kumar",
  "contact": "98765 43210",
  "propertyType": "Villa",
  "message": "Looking for a villa in Kokapet, budget around 3 crore, within 3 months."
}
```

`propertyType` is one of: `Open plot`, `Villa`, `Independent house`, `Flat / apartment`, `Not sure yet`.

## Setup

### 1. Create the n8n workflow

1. Add a **Webhook** node:
   - Method: `POST`
   - Under Options, set **Allowed Origins (CORS)** to `*` (or your site's domain)
2. Add a **Telegram** node (Send Message):
   - Create a bot with [@BotFather](https://t.me/BotFather) and add its token as credentials
   - Set the agent's **Chat ID** (group chat IDs are negative)
   - Message text example:
     ```
     New enquiry
     Name: {{ $json.body.name }}
     Contact: {{ $json.body.contact }}
     Type: {{ $json.body.propertyType }}
     Message: {{ $json.body.message }}
     ```
3. Connect the nodes and toggle the workflow to **Active**.

### 2. Run n8n locally with a public URL

Open two terminals (PowerShell):

```powershell
# Terminal 1: start the tunnel and copy the https://xxxx.trycloudflare.com URL it prints
cloudflared tunnel --url http://localhost:5678

# Terminal 2: start n8n using that same URL
$env:WEBHOOK_URL="https://xxxx.trycloudflare.com"; npx n8n
```

Open the n8n editor at http://localhost:5678.

> The free `trycloudflare.com` URL changes every time the tunnel restarts. After each restart, repeat the steps above and update the URL in `index.html`. For a permanent URL, use a named Cloudflare tunnel or n8n Cloud.

### 3. Connect the website

1. In the Webhook node, copy the **Production URL**. It contains `/webhook/`, not `/webhook-test/`.
2. Open `index.html` and set it near the bottom of the file:
   ```js
   var N8N_WEBHOOK_URL = "https://xxxx.trycloudflare.com/webhook/your-id";
   ```
3. Open `index.html` in a browser (or host it anywhere static) and submit the form to test.

## Deployment

The site is a single static file, so it can be hosted for free on GitHub Pages, Netlify, Vercel or Cloudflare Pages. Make sure the n8n webhook URL is publicly reachable and CORS allows your site's domain.

## Project structure

```
.
├── index.html   # entire website (HTML + CSS + JS)
└── README.md
```

## Before going live

- [ ] Replace placeholder testimonials, stats and brand details with real ones
- [ ] Only keep claims (such as RERA verification) that are true
- [ ] Add a real phone number, WhatsApp link and address
- [ ] Use a stable webhook URL (named tunnel, own server or n8n Cloud)
- [ ] Add a privacy note near the form, since it collects phone numbers
- [ ] Consider spam protection (honeypot field or CAPTCHA)

## License

Add a license of your choice (for example MIT) before publishing.
