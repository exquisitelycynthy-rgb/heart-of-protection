# Onebridge Waitlist Funnel

Start with **`FUNNEL-STRATEGY.md`** (analysis, funnel stages, timeline, KPIs, compliance, and questions for the founder).

| File | What it is |
|---|---|
| `index.html` | Landing / waitlist page (persona switcher, savings calculator, rewards, FAQ, countdown) |
| `thank-you.html` | Post-sign-up referral page (share link, WhatsApp/X/LinkedIn/etc., milestone tracker) |
| `email-sequences.md` | Welcome, launch and activation emails + WhatsApp templates |
| `ad-copy.md` | Meta, TikTok, LinkedIn, Google and creator scripts |

Both pages are static HTML with no build step, and they work on any host (Firebase, Netlify, Vercel, Webflow embed, or `join.useonebridge.com`).

## 1. Connect the form
In `index.html`, set `CONFIG.WAITLIST_ENDPOINT`. The form POSTs JSON:

```json
{ "email":"", "live_in":"", "send_to":"", "persona":"diaspora|remote|student|expat|business",
  "marketing_consent":true, "referred_by":"abc123|null", "landing_variant":"",
  "utm_source":"", "utm_medium":"", "utm_campaign":"", "utm_content":"", "utm_term":"", "page":"", "ts":"" }
```

If it responds with `{"position":1234,"ref_code":"abc123"}`, the thank-you page shows the real queue position and uses that code. Leaving it empty runs **demo mode**: nothing is sent, no position is shown, and the referral code is generated in the browser.

Backend options, from easiest to best:
- **Zapier/Make webhook → Google Sheet + ESP.** Fast, but there's no live queue position.
- **Waitlist SaaS** (GetWaitlist, Viral Loops, Prefinery). Queue position and referral counting come built in; point the endpoint at their API.
- **Supabase/Firebase function.** Full control: store sign-ups, assign `position`, generate `ref_code`, credit `referred_by` after email confirmation, and expose `REFERRAL_STATS_ENDPOINT` (in `thank-you.html`) returning `{"referrals":n,"position":n}`.

Anti-fraud: credit referrals only after double opt-in, dedupe by email/IP/device, and grant rewards only after KYC at launch.

## 2. Before going live
- Replace every `[CONFIRM]` and `[bracketed]` placeholder (trust section, footer legal text, `CONFIG.LEGAL`, `CONFIG.LAUNCH_DATE`, `LANDING_URL`, reward values).
- Swap the CSS colour tokens in `:root` and the inline SVG logo for official brand assets.
- Add an OG share image (1200×630) and the `og:image` tag.
- Add analytics (GTM / GA4 / PostHog / Meta Pixel). The pages already push these events to `dataLayer`, `gtag` and `posthog`:
  `page_view_landing`, `persona_select`, `form_start`, `waitlist_signup` (fires Meta `Lead`), `cta_click`, `calc_use`, `page_view_thankyou`, `referral_share`.

## 3. Persona variants for ads
`?p=diaspora | remote | student | expat` switches the hero copy and pre-selects the form. Referral links use `?ref=CODE`.

## 4. UTM convention
`utm_source` = meta | tiktok | google | linkedin | creator | community | referral | email | whatsapp
`utm_medium` = paid_social | cpc | organic | share | partner
`utm_campaign` = waitlist_q1 | holiday_remit | launch
`utm_content` = <persona>_<angle>_<version> (or the creator handle)
