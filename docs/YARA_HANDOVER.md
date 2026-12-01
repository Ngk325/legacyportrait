# Handover to Yara

Written 1 Dec 2026 for Yara, who is taking over Legacy Portrait from here. Start with this page. It points to everything else.

**Where the facts come from:** the repo as of 1 Dec 2026. The last work session logged in [`LAUNCH_LOG.md`](LAUNCH_LOG.md) was on 25 Oct, and the kit install on 3 Nov changed docs only. Nothing in the repo shows any work since then. So anything below about keys, accounts or settings was true on 25 Oct or 3 Nov. Check it before you rely on it (see "First hour" below).

## 1. What the product is

People upload 1–3 photos of a parent, grandparent or ancestor and answer a short interview. AI drafts a newspaper-style profile from their answers only. The customer edits and approves it. We sell it as a digital file or a print, framed or unframed, made and shipped by Gelato. The brand is **The Legacy Press** and the product is **Legacy Portrait**. Kin Gazette was dropped.

Prices are in [`config/products.js`](../config/products.js), in US cents with tax included:

| Product | 8x10 | 11x14 | 16x20 |
|---|---|---|---|
| Digital portrait | $19 (one price) | | |
| Print only, no frame | $39 | $49 | $69 |
| Framed print (wood, dark wood or black) | $79 | $109 | $149 |

"Ready to hang" (assembled) adds $15 to a framed print. The site's "most popular" pick is framed 11x14 assembled, $124.

## 2. Where it stands

**Live:** https://legacyportrait.pages.dev, deployed from `main` with `LIVE_MODE` on.

**Built and tested** (details in the [README](../README.md) and [`LAUNCH_LOG.md`](LAUNCH_LOG.md)):
- The newspaper template.
- The create flow: photos, story interview, AI draft, fact check, edit, approve.
- 300 DPI print files from Cloudflare Browser Run, proven on the deployed site.
- Stripe Checkout and its webhook.
- The `/admin` order queue, with review, print files, Gelato steps, tracking and refunds.
- Follow-up emails and data retention.
- 48 unit tests (`npm test`).

**It cannot take a real order yet.** Every blocker is a key, an account or a decision, not code. The full list is in [`GO_LIVE_CHECKLIST.md`](GO_LIVE_CHECKLIST.md). The ones that block every sale:
1. **No live Stripe key in Production.** The test keys go in Preview first, and you run a test purchase end to end. Only then does the live restricted key go in Production.
2. **AI drafts fail.** On 25 Oct the Anthropic key had no credit and the Gemini project had no billing.
3. **Turnstile bot protection is off in Production**, so AI spend is exposed. The keys need copying from Preview to Production.

Before real customers:
- A business postal address and support email in `config/brand.js`.
- Resend set up with a sending domain.
- Legal review of the draft terms, refunds, privacy and shipping pages.
- Gelato product IDs. Until then, fulfilment is placed by hand in the Gelato dashboard.
- The $5/month Workers paid plan.
- The reminders and retention Worker deployed.

**Numbers:** 0 paying customers, $0 collected. Some test portraits are left in the production database. The launch log lists their ids, and they are safe to delete.

## 3. The calendar (today is 1 Dec)

Physical orders close 15 days before the holiday ([`config/holidays.js`](../config/holidays.js)). Digital orders close the day before.

| Holiday | Physical order-by | Digital order-by |
|---|---|---|
| Thanksgiving, Hanukkah | passed | passed |
| Christmas, 25 Dec | **10 Dec** | 24 Dec |
| Kwanzaa, 26 Dec | 11 Dec | 25 Dec |
| Orthodox Christmas, 7 Jan | 23 Dec | 6 Jan |
| Valentine's Day, 14 Feb | 30 Jan | 13 Feb |

The 15 days is a cautious guess: 7–11 days for Gelato, plus review and buffer. Only a real Gelato test order can shorten it.

**Nick, 1 Dec:** we probably won't catch the Christmas season this year, but we still launch. So the aim is a clean launch rather than a holiday rush:
- Clear the three blockers, run the test purchase, and open the **digital portrait ($19)** first. It can still sell for Christmas, until 24 Dec, if it's ready.
- Run one Gelato test order to get real delivery times, then open **framed** prints, aiming at Orthodox Christmas if ready by 23 Dec, otherwise Valentine's (order-by 30 Jan) and Mother's Day.

## 4. First hour: check what's changed since October

1. Get access, if you don't have it: the GitHub repo `Ngk325/legacyportrait`, the Cloudflare account (the Pages project `legacyportrait`, the D1 database `legacyportrait` and the R2 bucket `legacyportrait-photos`), and Gelato. Nick holds the keys and the accounts.
2. In Cloudflare Pages, compare Production and Preview, setting by setting, against the lists in `GO_LIVE_CHECKLIST.md`. Note what's missing.
3. Open https://legacyportrait.pages.dev/api/config. It shows live or test, the Turnstile site key and the next order-by dates.
4. Make one portrait on your phone, from upload to approval. If the draft comes back as a labelled sample, the AI keys still aren't working.
5. Run `npm test` locally (see the README for the `wrangler pages dev` setup and its gotchas).

## Security note

A Gelato API key was sent by email on 25 Oct. Treat it as exposed: create a new key in Gelato, delete the old one, and store the new one only as a Cloudflare setting (`GELATO_API_KEY`). The October handoff also says to delete the Gelato key held by the AnythingMCP trial. Never send keys by email or chat.

## 5. Who decides what

- **You:** build, test, fix, deploy, fulfil orders by hand from `/admin`, and run the go-live checklist.
- **Nick:** pastes keys (he holds the Stripe, Anthropic, Gemini, Resend and Gelato accounts) and gives explicit approval for anything that goes live. That covers turning on live payments, publishing or changing a price, refunds, sending customer email, and anything posted publicly. These rules are in [`CLAUDE.md`](../CLAUDE.md), and the Claude Code kits in this repo follow them.
- **Stripe is shared** with other Stratfield products. Our webhook ignores their events. Keep it that way, and never touch their products or webhooks.

## 6. How to work in this repo

- `CLAUDE.md` is loaded every time Claude Code runs here. It holds two systems: offer-to-cash (`cash/`) and social and content (`social/`).
  - `/otc-status` and `/soc-status` show where each stands.
  - `/otc-next` and `/soc-next` pick up the next task.
- **Status files:**
  - [`cash/STATE.md`](../cash/STATE.md) is the money side.
  - [`social/STATE.md`](../social/STATE.md) is marketing.
  - [`LAUNCH_LOG.md`](LAUNCH_LOG.md) is the build record, newest first. Add an entry when you finish a piece of work, so the next person can continue from it.
- Branch off `main`, one pull request per piece of work. Never commit keys; use `.dev.vars` locally (copy `.dev.vars.example`) and Cloudflare settings for deployed environments.
- Change prices and dates only in `config/`. Never hard-code them.

## 7. Other docs, and what's out of date

| Doc | Use it for |
|---|---|
| [`README.md`](../README.md) | Stack, layout, every API route |
| [`GO_LIVE_CHECKLIST.md`](GO_LIVE_CHECKLIST.md) | The checklist to launch |
| [`LAUNCH_LOG.md`](LAUNCH_LOG.md) | What was built, verified and blocked, and why |
| [`INTEGRATIONS.md`](INTEGRATIONS.md) | What was verified with Stripe and Gelato |
| [`MASTER_PROMPT_v4.md`](MASTER_PROMPT_v4.md) | The full plan the build followed |
| [`HANDOFF.md`](HANDOFF.md) | **Out of date** (25 Oct snapshot). Kept for history; this page replaces it |

## 8. Open questions for Nick

1. Who is the seller of record on receipts, Stratfield Partners LLC or The Legacy Press? The current default is Stratfield Partners LLC.
2. Is the US the only shipping market? The current default is yes.
3. Can a real family story be shown as the sample portrait? The repo's sample, Elias Haddad, is treated as real until he says otherwise.
4. The launch date, now that Christmas is unlikely (section 3).
