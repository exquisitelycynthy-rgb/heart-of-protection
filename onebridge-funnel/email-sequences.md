# Onebridge — Email & WhatsApp Sequences

Merge tags: `{{first_name|there}}`, `{{position}}`, `{{ref_link}}`, `{{referrals}}`, `{{next_milestone}}`, `{{persona}}`, `{{live_in}}`, `{{send_to}}`.
Branch on `persona` where shown. Sender: the founder's name at Onebridge (personal "from" names beat brand names on open rate).
Everything marked `[CONFIRM]` needs approved facts from Onebridge before it is sent.

---

## A. Waitlist Welcome Sequence (pre-launch)

### A1 · Immediately · "You're on the bridge (#{{position}})"
**Preview:** Your spot is saved. Here's how to move up.

Hi {{first_name|there}},

You're officially on the Onebridge waitlist. Your place in line is **#{{position}}**.

We're building one account for every life you live: the life where you earn, the life where your family is, and the life you're planning next. All your currencies in one place.

**Want to cross the bridge sooner?** Share your personal link. Every friend who joins moves you up the list:

👉 {{ref_link}}

- 1 friend → Founding Member badge + first invite waves
- 3 friends → Your first international transfers fee-free*
- 5 friends → Priority access to the Founders card*
- 10 friends → Founders' Circle*

Talk soon,
[Founder name], Founder, Onebridge

*Subject to final terms and account verification at launch.

---

### A2 · Day 2 · "Why I'm building Onebridge"
**Preview:** Five apps, three banks, and one very expensive Christmas.

Hi {{first_name|there}},

Quick story. [Founder's personal story: e.g. sending money home, juggling accounts across countries, the moment they saw how much was lost to hidden FX.] `[CONFIRM with founder]`

That's the problem we're solving. Not "another transfer app", but **one home for a life that crosses borders.**

Hit reply and tell me: what's the most frustrating part of managing money across countries for you? I read every reply.

[Founder name]

> *Why this works:* replies improve deliverability and give you customer research for free.

---

### A3 · Day 6 · "The fee you never see"
**Preview:** It's not the transfer fee. It's the rate.

Hi {{first_name|there}},

When you send money abroad, the fee you see is often the smallest part of the cost. The bigger part hides in the exchange rate: the gap between the real mid-market rate and the rate you're given.

Globally, sending money home still costs **over 6% on average** (World Bank, Remittance Prices Worldwide). On $500 a month, that's **more than $370 a year.**

👉 See what it's costing you: [Savings calculator link → index.html#calc]

At Onebridge, we'll show you exactly what you pay and exactly what arrives before you send. `[CONFIRM pricing promise]`

[Founder name]

---

### A4 · Day 12 · "How we'll keep your money safe"
**Preview:** The boring part we take very seriously.

Hi {{first_name|there}},

Trusting a new app with your money is a big deal. Here's how we're earning it:

- **Regulation:** `[CONFIRM approved wording]`
- **Safeguarding:** `[CONFIRM]`
- **Security:** `[CONFIRM: encryption, 2FA, biometrics, fraud monitoring]`
- **People:** `[CONFIRM: support channels]`

Questions? Just reply.

[Founder name]

---

### A5 · Day 20 · "First look 👀" *(persona-branched)*
**Preview:** A sneak peek, just for the waitlist.

Hi {{first_name|there}},

You're one of the first people to see this. [Product screenshot / 30-second video.]

- **diaspora:** "Here's sending {{live_in}} → {{send_to}} in three taps, with what your family receives shown up front."
- **remote:** "Here's receiving a USD invoice payment and holding it, or converting it when the rate suits you."
- **student:** "Here's how a parent tops up a student's account across borders in seconds."
- **expat:** "Here's your multi-currency dashboard: every balance, every country, one screen."

Love it? Hate it? Reply and tell us. You're shaping what we launch.

---

### A6 · Day 30 · "You're {{next_milestone_gap}} friend(s) from {{next_milestone}}"
**Preview:** You're #{{position}}. Here's how to jump ahead.

Hi {{first_name|there}},

Quick update: you're currently **#{{position}}** with **{{referrals}}** friend(s) joined.

You're just **{{next_milestone_gap}}** away from unlocking **{{next_milestone}}**.

The easiest way? Drop your link in one family or friends group chat:
👉 {{ref_link}}

[Share on WhatsApp button]

*(If referrals = 0: "Know one person who sends money abroad? That's all it takes to become a Founding Member.")*

---

## B. Monthly Pre-Launch Update (until launch)
Subject ideas: "Onebridge build notes: [month]" · "New currency unlocked: [X]" · "We're [N] weeks from launch"
Structure: 1 product update · 1 community stat (real numbers only) · 1 tip about cross-border money · referral reminder.

---

## C. Launch Sequence (wave invites)

**C1 · Invite day · "Your Onebridge invite is here 🎉"**
Hi {{first_name}}, the bridge is open, and you're in. Your invite is reserved for the next 7 days.
👉 [Open my account] (deep link to app or store with invite code)
It takes about [X] minutes. Have your ID ready. `[CONFIRM KYC docs]`

**C2 · +24h (not opened/not started) · "Your account is waiting"**
Your Onebridge invite is still waiting. Founding perks are attached to it. [Open my account]

**C3 · +72h (started, KYC incomplete) · "You're almost there"**
You're one step away. Finish verification and your account is ready to use. [Continue]

**C4 · +6 days · "Last day to claim your spot"**
Tomorrow, unclaimed invites roll to the next wave. Keep your founding perks: [Claim my account]

---

## D. Activation Sequence (after KYC approved)

**D1 · Immediately · "Welcome across 🌉"**: Add your first currency / fund your account (show the 3 steps).
**D2 · +2 days if not funded · "Your first transfer, on us"** `[CONFIRM launch offer]`
**D3 · After first transfer · "That was easy, right?"**: Unlock in-app referral: "Give [reward], get [reward]".
**D4 · After 3rd successful transfer**: App Store / Play Store / Trustpilot review request.

---

## E. WhatsApp Broadcast Templates
*(Must be approved as WhatsApp Business message templates; only send to opted-in numbers.)*

**Welcome**
> 🌉 Welcome to Onebridge, {{1}}! You're #{{2}} on the waitlist. Share your link to move up: {{3}}

**Milestone**
> 🎉 {{1}}, a friend just joined with your link! You're now #{{2}}. {{3}} more to unlock {{4}}.

**Holiday hook (December)**
> Sending money home for the holidays? 🎁 Check what it's really costing you in 10 seconds: {{1}}

**Launch**
> 🚀 {{1}}, your Onebridge invite is here! Open your account (invite valid 7 days): {{2}}

---

## Subject-line A/B bank
| Email | A | B |
|---|---|---|
| A1 | You're on the bridge (#{{position}}) | Your Onebridge spot is saved ✅ |
| A3 | The fee you never see | You lost $___ last year (here's how) |
| A6 | You're 1 friend away from Founding Member | Jump the line in one tap |
| C1 | Your Onebridge invite is here 🎉 | {{first_name}}, the bridge is open |
