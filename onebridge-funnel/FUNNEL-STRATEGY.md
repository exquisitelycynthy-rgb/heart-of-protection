# Onebridge Financial — Pre-Launch → Launch Marketing Funnel

> **Brief (from the founder's message):** Onebridge Financial — *"One account. Every life you live."* — one account for every dimension of your financial life, wherever you live it (multi-currency). Website: useonebridge.com · Waitlist: join.useonebridge.com · Global go-live: **early 2027** (≈ 8–14 weeks from today, 27 Nov 2026).
>
> **Note:** the live site could not be reached from the build environment, so this plan works from the message and the link preview. Anything marked `[CONFIRM]` needs a fact from the founder before it goes public.

---

## 1. Analysis

### What Onebridge is really selling
Not "a multi-currency account" (Wise, Revolut, Payoneer and banks already say that). The tagline sells **identity**: *"every life you live."* The customer has more than one financial life: they earn in one country, support family in another, save in a third, and travel or study in a fourth. Today that takes 3–6 apps and banks. Onebridge's promise is **one place for a life that crosses borders.**

**Positioning statement**
> For people whose lives cross borders, Onebridge is the one account that holds, moves and grows money in every currency they live in, so they stop juggling banks, apps and fees.

### Who to target first (beachhead segments)
| # | Segment | Pain | Hook | Where they are |
|---|---|---|---|---|
| 1 | **Diaspora & remitters** (e.g. Nigeria/Ghana/Kenya ↔ UK/US/CA; India/Philippines ↔ Gulf) | FX markups, slow transfers, family support costs | "Send home without the hidden spread" | WhatsApp groups, community orgs, churches/mosques, diaspora creators, Facebook groups |
| 2 | **Remote workers & freelancers paid in USD/EUR/GBP** | Lost value converting income; platforms take a cut | "Get paid like a local, anywhere" | LinkedIn, X, Upwork/Deel communities, YouTube "remote work" creators |
| 3 | **International students & their parents** | Tuition payments, living money, parents sending funds | "One account for both sides of the tuition bill" | Student unions, university groups, education agents, TikTok |
| 4 | **Expats & digital nomads** | Local banking access, multiple cards | "Live in any country, bank in one place" | Nomad communities, Reddit, expat Facebook groups |
| 5 | **Globally mobile professionals / founders** (later: business accounts) | Payroll, invoicing, multi-entity | "Run your global life and business from one bridge" | LinkedIn, founder communities |

**Recommendation:** lead with **Segments 1 & 2**. They have the highest frequency and the clearest money-saving story, and they spread products by word of mouth inside tight communities, which suits a referral waitlist. `[CONFIRM]` which corridors and currencies are live on day one, then pick the top 3 corridors and focus spend there.

### Main risks the funnel must handle
1. **Trust.** A new fintech asking for money has to earn it. Every stage needs proof: licensing/partner bank, safeguarding, team, and security. `[CONFIRM]` regulatory status. **Never claim "bank", "insured" or "licensed" until legal confirms the exact wording.**
2. **Waitlist decay.** Sign-ups made 3 months before launch go cold. A nurture and engagement layer is required (Section 4).
3. **"Why not Wise/Revolut?"** The answer must fit in one line on every page (see Messaging).
4. **Global launch = diluted spend.** "Go live globally" should be the PR message, but paid spend should go into 3 priority corridors.

---

## 2. Funnel Architecture

```
 AWARENESS ─▶ INTEREST ─▶ WAITLIST ─▶ ENGAGED ─▶ ACTIVATED ─▶ FUNDED ─▶ ADVOCATE
 (content,    (landing    (email +    (referral,  (app        (first     (referral
  creators,    page +      persona     quiz, beta  download +  deposit /  rewards,
  community,   calculator) tag)        invites)    KYC done)   transfer)  reviews)
  paid)
```

| Stage | Asset (built in this folder) | Primary KPI | Target |
|---|---|---|---|
| Awareness | Content pillars, creator program, paid social | CTR to landing page | ≥1.2% paid social, ≥3% creator links |
| Interest → Waitlist | `index.html` landing page (persona selector, savings calculator, FAQ) | Visitor → sign-up conversion | **≥25%** (good pre-launch pages get 20–40%) |
| Waitlist → Engaged | `thank-you.html` (queue position + referral sharing) + email sequence | % who share; viral coefficient (K) | ≥30% share; **K ≥ 0.4** |
| Engaged → Activated | Launch-day email/SMS/WhatsApp drop, wave-based invites | Invite → KYC-complete | ≥45% |
| Activated → Funded | Onboarding sequence + first-transfer incentive | KYC → first funded transaction (7 days) | ≥55% |
| Funded → Advocate | Referral rewards, review prompts | Referred users per active user | ≥0.3 / quarter |

### The core growth mechanic: **"Cross the bridge early"**
- Everyone who joins gets a **queue position** and a **personal referral link**.
- Each verified referral moves you up the queue (suggested: **+100 places each**).
- Milestone rewards (`[CONFIRM]` with finance; examples below are cheap to give and valued by users):
  - **1 referral** → Founding Member badge plus early access to the app's first release wave
  - **3 referrals** → First **[3] international transfers fee-free**
  - **5 referrals** → **Metal/Founders card** or 0% FX markup for the first 3 months
  - **10 referrals** → Founders' Circle: product council, launch-event invite, lifetime perk
- Invites go out in **waves** by queue position and corridor. Scarcity drives sharing, and waves also let ops and KYC scale safely.

---

## 3. Messaging Framework

**Master headline:** One account. Every life you live.
**Sub-headline:** Hold, send, spend and save in multiple currencies from one account built for lives that cross borders.

**The one-line answer to "why not X?":**
> Other apps were built to move money *between* countries. Onebridge is built for people who *live* in more than one.

**Message pillars (each needs a proof point `[CONFIRM]`):**
1. **Every currency, one home.** Multi-currency balances, local account details. `[CONFIRM: which currencies]`
2. **Fair by design.** Transparent FX, fees shown up front. `[CONFIRM: pricing model]`
3. **Move at the speed of life.** Fast transfers to family, landlords, schools. `[CONFIRM: speeds]`
4. **Safe and regulated.** `[CONFIRM: licence / partner institution / safeguarding wording]`

**Persona-specific headlines (used by the landing page's persona switcher):**
- Diaspora: *"Your family is in one country. Your paycheck is in another. Your money shouldn't be stuck in between."*
- Remote worker: *"Earn in dollars. Live anywhere. Keep more of every payment."*
- Student/parent: *"Tuition, rent and pocket money across borders, all from one account."*
- Expat/nomad: *"New country, same account. Land and start living."*

---

## 4. Channel Plan & 14-Week Timeline (to early-2027 launch)

### Phase 1: Foundations (Weeks 1–2 · now → mid-Dec)
- Ship the landing page and thank-you/referral page (this folder). Connect to the waitlist backend (see `README.md`).
- Install analytics: GA4 or PostHog, Meta Pixel, TikTok Pixel, LinkedIn Insight. Turn on UTM discipline (naming in `README.md`).
- Set up the ESP (Customer.io, Loops, Klaviyo or Brevo) with persona and country tags from the form.
- WhatsApp Business account and broadcast list. **WhatsApp is the #1 channel for the diaspora segment.**
- Legal review of every claim, plus a financial-promotions sign-off process for each market.

### Phase 2: Seed & Community (Weeks 3–6 · mid-Dec → mid-Jan)
- **Founder-led content:** 3 LinkedIn posts/week from the founder ("building Onebridge in public"), framed around the problem rather than the product.
- **Community partnerships:** 20 diaspora associations, student unions and remote-work communities. Give each a co-branded referral link and a group perk.
- **Creator seeding:** 15–30 micro-creators (5k–100k followers) in the priority corridors. Pay per waitlist sign-up (CPA ≈ $1–3), not flat fees.
- **"Hidden cost" content series:** short videos showing what a real remittance costs on high-street banks once the FX spread is included. Strong at the top of the funnel.
- **Holiday hook (December):** "Sending money home for the holidays? Here's what it really costs." This is peak remittance season.

### Phase 3: Paid Amplification (Weeks 7–11 · mid-Jan → Feb)
- Meta and TikTok paid against the top 3 corridors, with lookalikes from the waitlist.
- Google Search: intent terms ("send money to Nigeria from UK", "multi-currency account", "best way to receive USD in Kenya"), driven to persona variants of the landing page via `?p=`.
- Retargeting: landing-page visitors who didn't join get a calculator-led ad; joiners with no referrals get a "you're #X, move up" ad.
- Suggested test budget: **$5–10k** for the first 4 weeks. Kill ad sets above a **$2.50 CPL** in emerging markets or **$6 CPL** in UK/US, and scale winners.

### Phase 4: Launch (Week 12–14 · early 2027)
- **Wave invites** in queue order: top referrers first, then by corridor.
- Launch-day PR: "global go-live" story, founder interviews, fintech press, diaspora media.
- Product Hunt launch (good for the remote-worker segment).
- Launch offer for the first 30 days: e.g. first transfer free or a FX rate boost `[CONFIRM]`.

### Phase 5: Post-launch loop (ongoing)
- Two-sided referral program inside the app (both people get a reward after the friend's first funded transfer).
- Review prompts after the 3rd successful transfer (App Store, Play Store, Trustpilot).
- Monthly "Bridge Report" email with FX insights, a retention and content asset.

---

## 5. Email / WhatsApp Nurture Sequences
Full copy is in **`email-sequences.md`**. Summary:

**A. Waitlist Welcome (pre-launch, 6 emails over ~5 weeks)**
1. Day 0: *"You're #X on the bridge"*: confirm, position, referral link
2. Day 2: *"Why we're building Onebridge"*: founder story, the problem
3. Day 6: *"The hidden cost of living in two countries"*: education + calculator
4. Day 12: *"How we keep your money safe"*: trust and security `[CONFIRM]`
5. Day 20: *"Sneak peek"*: product screenshots or video, persona-tailored
6. Day 30: *"You moved up / you're close"*: referral nudge with milestone progress

**B. Monthly pre-launch update** until launch: build progress, new currencies, community wins.

**C. Launch sequence (4 messages):** "Your invite is here" → 24h reminder → "Your account is waiting" (72h) → last chance before your spot goes to the next wave (7d).

**D. Activation/onboarding (post-KYC):** first-deposit nudge → first-transfer guide → referral unlock.

---

## 6. Measurement

**North-star pre-launch:** *Engaged waitlist* = sign-ups who opened ≥1 email **or** made ≥1 referral.
**North-star post-launch:** *Funded active accounts* (≥1 transaction in the last 30 days).

Dashboard metrics: visitors · sign-up rate · CPL by channel/corridor · share rate · K-factor · email open/click · waitlist → invite → KYC → funded conversion · CAC payback.

**Unit-economics guardrail:** target blended CAC to funded account **< 1/3 of 12-month gross revenue per user** `[CONFIRM with revenue model]`.

---

## 7. Compliance Checklist (fintech-specific; don't skip)
- [ ] Exact regulatory wording approved by legal for every market (UK FCA fin-promo rules, EU, US state MTL, Nigeria CBN, etc.)
- [ ] No "bank" / "banking" wording unless licensed or with a correct partner disclosure
- [ ] No guaranteed rates or "free" claims without terms
- [ ] Referral rewards: written T&Cs, anti-fraud (email verification, device/IP dedupe, rewards only after KYC)
- [ ] GDPR/NDPR consent: the form has an explicit marketing opt-in, privacy policy link, and double opt-in in EU/UK
- [ ] Testimonials and figures on the page must be real. **The built pages contain no fake numbers or testimonials.**

---

## 8. What's in this folder
| File | Purpose |
|---|---|
| `index.html` | Conversion-optimised waitlist landing page: persona switcher, savings calculator, trust section, FAQ, UTM and referral capture |
| `thank-you.html` | Post-sign-up page: queue position, referral link, one-tap sharing (WhatsApp, X, LinkedIn, Email, SMS), milestone tracker |
| `email-sequences.md` | Ready-to-load copy for the nurture, launch and activation sequences, plus WhatsApp broadcast templates |
| `ad-copy.md` | Ad and creator scripts per persona and channel |
| `README.md` | How to connect the form to a backend, UTM conventions, analytics events, deploy notes |

## 9. Questions for tomorrow's call with the founder
1. Day-one corridors and currencies? Card at launch?
2. Regulatory status and partner institution, and the exact approved wording?
3. Pricing model: FX markup, subscription, or fees?
4. What does `join.useonebridge.com` run on today? Can it accept our form POST, or should we replace it?
5. Waitlist size so far, and where it came from?
6. Reward budget for referrals, and the launch offer?
7. Brand assets: logo, colours, fonts, product screenshots?
8. Launch date target and the wave capacity per week (KYC ops)?
9. Who owns marketing execution, and what's the budget range?
