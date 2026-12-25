# ⚠️ SUPERSEDED (Dec 1, 2026 audit) — historical record only. The md5 hashes and the "ACTIVATION TODO / PAYMENT-LINK-<TIER> placeholder" notes below describe the Nov 28 state and no longer match the live files (current index.html md5 d812123d…, tips.html a6920e25…, zero placeholders, 11 live buy.stripe.com links). Do not work from this file; stripe-listings.md + the current mirror are the truth.

# OVERHAUL NOTES — bzyy0t.lol (2026-11-28)

Files changed: `index.html` + `tips.html`, in BOTH `~/workspace/bzyy0t-site-deploy/`
and `~/workspace/ts-spaces/bzyy0t-website/` — byte-identical per file, verified by md5
(index: 53b36a0e0db49d3bcb5fbdd52ff5c8f5 · tips: 4d76e64c4a5d38e1f62e6fafd3949c12).
Both files pass an HTML parse check (no unclosed/stray tags).
NOT deployed — parent agent deploys.

## ⚠️ ACTIVATION TODO (parent / Cody)
The 6 paid buy buttons now point at placeholder hrefs (see list at the bottom).
They will 404 until swapped for the real Stripe Payment Links at activation.
Swap each `PAYMENT-LINK-<TIER>` href for that tier's live checkout URL — nothing
else needs to change. The free card still downloads the PDF directly.

---

## 1) CHECKOUT FLOW — copy changes (before → after)

**Hero note**
- before: "courses are sold direct, by DM. no checkout maze, no spam after."
- after: "pay by card, download instantly. no account, no waiting on a DM back, no spam after."

**Store intro ("how buying works")**
- before: "DM @bzyy0t on Instagram or Discord. you pay, the file lands in your DMs, you start. no account to make, no platform to log into later."
- after: "pick a tier, pay by card, your files download right away — PDFs + audio in one hit. no account to make, nothing to log into later. questions before or after? DM @bzyy0t — DMs are for support now, not the checkout line."

**Buy buttons — all 6 paid tiers**
- before: "DM to buy — $8 / $19 / $39 / $79 / $149 / $250", all linking to instagram.com/bzyy0t
- after: "buy — instant download", linking to the tier's PAYMENT-LINK placeholder (list below)

**Under-button line — all 6 paid tiers**
- before: "DM @bzyy0t. pay, get the file, start today."
- after: "pay by card. files land the second it goes through."

**"How it works" steps**
- 01 before: "dm @bzyy0t — send the product name. payment details come back in the same thread."
  01 after: "pick your tier — start at $8 or go straight to the full system. pick where you actually are — not where you wish you were."
- 02 before: "pay & get the file — the file lands in your DMs right after. no platform, no login to lose."
  02 after: "pay by card — checkout takes a minute. no account to make, no DM back-and-forth to pay."
- 03 before: "start today — run it. post your progress. that's the method — and the brand."
  03 after: "download + start — PDFs + audio land instantly in one download. open it, press play, run day 1 today."
- NEW line under the steps: "paid and stuck — or a question first? DM @bzyy0t on discord or instagram. support lives there, not in a ticket system."

**FAQ — "how do I buy?"**
- before: "DM @bzyy0t on Instagram or Discord. say which one you want, you get the payment details, the file lands in your DMs after payment. that's it."
- after: "pick a tier, hit buy, pay by card. your download starts right after payment — PDFs + audio together, in one file. no account, no waiting on a reply. questions before or after you buy? DM @bzyy0t on instagram or discord — that's where support lives."

**FAQ — "what format are the courses?"**
- before: "PDFs plus MP3 audio lessons and walkthroughs — read it or listen on the go. everything lands straight in your DMs (instagram or discord) after payment. no account, no platform login."
- after: "PDFs plus MP3 audio lessons and walkthroughs — read it or listen on the go. you get them as an instant download right after checkout. no account, no platform login."

**Bundle price note**
- before: "launch price — all 4 + Templates Pack in one file"
- after: "launch price — all 4 + Templates Pack, one download"

**Bundle-note button**
- before: "ask in DMs ↗"
- after: "questions? DM me ↗" (support CTA — DMs are support now, not the payment rail)

**Footer small print (index + tips)**
- before: "products are digital files delivered by DM after payment."
- after: "products are digital downloads — pay by card, PDFs + audio land instantly."

## 2) ANTI-SLOP COPY PASS (before → after)

- Ask section sub — before: "…ask it here. i read every one. answers land in the discord and straight back to your email."
  after: "…ask it here. i read every one. answers land in the discord."
  (the email-back leg isn't live yet — the line was promising something the site can't do today.)
- Inner Circle includes — before: "everything + inner-circle-only audio debriefs" (redundant, awkward)
  after: "inner-circle-only audio debriefs"
- Everything else was already in Cody's voice from the last rewrite and was left alone on purpose:
  hero, the push, mindset trio, product descriptions, honest section, tips teaser, remaining FAQ answers.
  No testimonials, stats, or claims were added anywhere. Prices and tier names unchanged.

## 3) LAYOUT / BUG FIXES (index + tips unless noted)

- **Font stack bug (real bug):** `font-family: ui-sans-system, …` — `ui-sans-system` is not a valid
  family, so the first choice was dead. Now: `-apple-system, BlinkMacSystemFont, "Segoe UI",
  "Helvetica Neue", Helvetica, Arial, sans-serif`.
- **Sidebar nav intent:** nav links get a colour transition, and the active page gets a small
  white dot marker before the label (both layouts — sidebar and mobile top bar).
- **Keyboard focus:** `:focus-visible` outline added for links, buttons, and FAQ summaries.
- **Reduced motion:** `prefers-reduced-motion` now stops the rainbow animation and smooth scrolling.
- **Overflow safety:** `overflow-wrap: break-word` on body text so long words/URLs wrap instead of
  pushing past a 360px screen; footer link row now wraps (`flex-wrap`) on tips.html (index already did).
- **Anchor landing:** sections with ids (`#store`, `#faq`, `#ask`, `#mindset`) get `scroll-margin-top`
  so jumps don't sit flush against the top edge. All nav/in-page anchors verified against real ids:
  `#store` ✓, `#ask` ✓, `tips.html` ✓, tips page links back to `index.html#store` / `index.html` ✓.
- **Buy column (index):** price/button column min-width 170px → 190px and button label centred,
  so "buy — instant download" sits clean; still collapses to a single left-aligned column ≤700px.
- **Steps support line (index):** new `.steps-note` style for the DM-support line under "how it works".
- **CSS audit for 360px / 1440px:** no fixed-width element can overflow — sidebar is 200px fixed on
  desktop but becomes a static wrapping top bar ≤860px; hero headline uses clamp() (64px floor,
  "bzyy0t" ≈235px wide at that size, fits a 320px content column); product grid goes single-column
  ≤700px; includes pills, hero buttons, store-intro pill, and footer links all wrap.
  (Verified by CSS audit + HTML parse — no headless browser is installed on this VM.)

## 4) UNTOUCHED — verified, not just promised

- Web3Forms ask form: fields and script unchanged; access key appears **exactly once** in
  index.html; endpoint `https://api.web3forms.com/submit` unchanged.
- Tips articles: content unchanged; `<!-- TIPS-INSERT-HERE -->` marker present **exactly once**
  in tips.html (daily-tip cron still targets it correctly).
- Discord links unchanged: `https://discord.gg/SCJSWvHR55` (4× in index incl. the form's
  failure message, 2× in tips).
- Free card unchanged: direct download from `https://bzyy0t.lol/free-starter-pack.pdf`.
- Rainbow accent unchanged: hero phrase, all 7 price figures, one footer line — nowhere else.

## 5) PAYMENT-LINK PLACEHOLDERS — exact list

| Tier | Price | Button href placeholder |
|---|---|---|
| Start Today — 7-Day Discipline Reset | $8 (reg $15) | `PAYMENT-LINK-START-TODAY` |
| Mindset Files | $19 (reg $29) | `PAYMENT-LINK-MINDSET-FILES` |
| Faceless Growth Playbook | $39 (reg $59) | `PAYMENT-LINK-FACELESS-GROWTH-PLAYBOOK` |
| Ground Up — The Full System | $79 (reg $129) | `PAYMENT-LINK-GROUND-UP` |
| Everything Bundle | $149 (reg $229) | `PAYMENT-LINK-EVERYTHING-BUNDLE` |
| Inner Circle | $250 (reg $399) | `PAYMENT-LINK-INNER-CIRCLE` |
| The Free Files | $0 | no placeholder — direct PDF download (unchanged) |
