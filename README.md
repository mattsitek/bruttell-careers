# Bruttell Roofing — Hiring Strategy & Careers Page

A two-page static site:
- `/` — Hiring strategy document (internal, for Darren's team)
- `/careers` — Public-facing careers landing page for recruiting

## Deploy to Vercel

1. Push this repo to GitHub
2. Import to Vercel (vercel.com/new)
3. Framework: **Other** (static site)
4. Output directory: `public`
5. Deploy

The `vercel.json` handles clean URL routing (`/careers` → `careers.html`).

## Wiring Up the Apply Form

The form currently logs to console. To receive applications:

**Option A: Google Forms**
Create a Google Form with matching fields, then set the form action to the Google Form URL.

**Option B: Webhook (n8n, Zapier, Make)**
Uncomment the `fetch()` call in the script tag and point it to your webhook URL.

**Option C: Formspree**
Replace the form action with `https://formspree.io/f/YOUR_FORM_ID`.
