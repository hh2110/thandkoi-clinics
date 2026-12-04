# Plan 27 — Online donations (a card button for overseas donors)

_Status: 📝 Drafted · Depends on: Plan 05 (Donate page, merged), Plan 25 (privacy
notice — on branch `plan/25-privacy-notice`, not in `main` when this was written) ·
Plan 26 is taken by open PR #170 (Postgres move)._

**One line:** add a "Donate by card" button that links to a payment gateway's
**hosted** checkout, for donors outside Pakistan — with no card data and no API
secret ever touching this site — and keep Raast / bank transfer for donors inside
Pakistan.

**Fuller summary:** the clinic's account is in Pakistan, so the usual Western
gateways are not an option (see Background). Two Pakistani gateways are
candidates. The site's part is small: one setting holding the gateway's payment
link, one button on the Donate page shown only when that setting is filled, and a
privacy-notice update. Almost all the work is human: papers, bank, KYC, and one
real test donation. **This plan changes no code; it decides what to build and what
must be true first.**

## Background

Plan 05 shipped a Donate page with **bank transfer details only** and "contact us"
for anything else. Online payment was explicitly out of scope there ("needs its
own plan"). This is that plan. Why now: overseas well-wishers cannot easily send
money by bank transfer, and the maintainer has asked for a card route (2026-12-04).

### Facts given by the maintainer (2026-12-04)

- The clinic's bank account is in Pakistan. Donors are in Pakistan and overseas.
- Stripe and PayPal are believed unusable for Pakistan-registered merchants.
- Candidate gateways: **Safepay** and **PayFast**.
- Posted to the Core Group on WhatsApp: Amanullah is asking the bank whether the
  account can take online payments. Open questions to the team: is the clinic a
  registered entity (Section 42 company or trust) and is the account in its name;
  who signs up with the gateway.

### What was checked (2026-12-04)

| Claim | Finding | Source |
|---|---|---|
| Stripe unavailable in Pakistan | **Confirmed.** Pakistan is absent from Stripe's country list; the page says "Payments not supported yet" for unsupported countries. A US company via Stripe Atlas is a separate route, not examined (see D9) | [stripe.com/global](https://stripe.com/global) |
| PayPal unavailable | **Not checked.** Taken from the maintainer | — |
| Safepay licensed by the SBP | **Confirmed.** SBP's own list (last updated 2 Sep 2026) shows Safepay (Pvt.) Ltd., E-Commerce Payment Gateway, approved 17 Apr 2025, under **Commercial Operations**. The "inconsistent reporting" is explained: it had *pilot* approval from 2022 and *commercial* approval only from April 2025, so older articles say pilot | [SBP list](https://www.sbp.org.pk/assets/document/List-PSOs-PSPs.pdf) (read from the PDF itself); [Dawn 2022](https://www.dawn.com/news/1705214); [ProPakistani 2025](https://propakistani.pk/2025/04/21/sbp-grants-license-to-safepay-allows-yap-pakistan-to-begin-pilot-operations/) |
| PayFast licensed by the SBP | **Confirmed.** Same list: Premier Payfast (Pvt.) Ltd., E-Commerce Payment Gateway, approved 21 May 2021, under **Commercial Operations** | SBP list above; [ProPakistani 2021](https://propakistani.pk/2021/05/25/payfast-becomes-first-pakistani-payment-gateway-to-get-commercial-license-from-sbp/) |
| Safepay features | Its own site mentions hosted checkout, payment links, Raast, invoices "in 8 different currencies", and "pay in USD from any country". It says **nothing** on nonprofits, foreign-issued cards by name, or settlement currency, and states no fees | [getsafepay.pk](https://getsafepay.pk/) |
| PayFast accepts foreign cards | **Reported, not confirmed.** Visa/Mastercard through Cybersource (2022 news). `gopayfast.com` returned HTTP 403 to automated fetch, so its own pages were **not read** | [Dawn 2022](https://dawn.com/news/1695275) |
| PayFast fees / NGO papers | An undated third-party partner guide on Scribd lists 2.95% local and 3.50% international card rates and NGO paperwork (registration certificate, board resolution, board profiles, and EAD registration or a no-foreign-aid undertaking). **Unofficial; do not rely on it.** Quoted here only to show what to ask | [Scribd partner guide](https://www.scribd.com/document/830160195/Partner-Guide99) |

The SBP list is dated 2 Sep 2026, three months before this plan. Re-read it at
Phase 0 before signing anything. The SBP disclaims the list as an endorsement of
any firm's business or finances.

**Not claimed anywhere in this plan:** that either gateway will accept this clinic.
Charity eligibility is **unverified until the gateway confirms it in writing.**

## Decisions (proposed defaults — confirm before building)

**D1 — Two routes, split by where the donor is.**
- *Inside Pakistan:* Raast / bank transfer, using the bank details already on the
  Donate page (Plan 05). No new code. *Inference:* Raast needs the clinic to have a
  Raast ID or account number to publish; the bank question to Amanullah should
  cover it.
- *Overseas:* a **"Donate by card"** button linking to the gateway's **hosted
  checkout** (or payment link). Phase 1 is a **link only**: no card data, no API
  key or secret, no webhook, and no payment code on our server. The donor leaves
  our site, pays on the gateway's page, and we never learn the outcome.

**D2 — Zakat vs Sadaqa is chosen at the gateway, not by us.** The Donate page
already has distinct Zakat and Sadaqa sections (Plan 05). The gateway side needs
either two payment links (one per fund) or a field at checkout. Which is possible
is a **gateway question** (Phase 0). If only one link is possible, the button sits
under a line telling the donor to say "Zakat" or "Sadaqa" in the payment note. The
button uses the **amber Donate styling only** (`button--donate`, brand-guidelines
§2/§4) and nothing else on the page gets amber by this change.

**D3 — Currency is an open question, deliberately.** Ask each gateway: do they take
USD and GBP, do they convert, and what currency do we settle in (PKR)? Safepay's
site hints at USD; nothing is stated for settlement. No fee or limit is assumed in
this plan; get them in writing from the gateway.

**D4 — Receipts stay "contact us" in phase 1.** Same as Plan 05. A later phase may
use the gateway's own receipts if it issues them. Not decided here.

**D5 — Privacy: Plan 25's notice changes in the same PR.** A new third party then
receives donor data (name, card details, contact, amount), at the gateway. Plan 25's
notice currently says the site has no payment processor and no donation button, and
its guard tests are written to fail when the third parties wired into the code stop
matching the ones named. Both are expected to go red on this change, which is the
guard doing its job. The notice must name the gateway, say what it receives, and
settle the **controller/processor wording** (inference: the gateway is the
processor for card data and the clinic is the controller of the donation — confirm,
as Plan 25 D1 asks for its own table). This is why Plan 25 must merge first.

**D6 — The gateway link lives in a Wagtail site setting, not in code.** A new
field on the existing contact-and-bank setting (`ContactBankSettings`, Plan 04),
mirroring how bank details are held ("configured in the running application, not
stored in this repository"). The Donate page shows the button **only if the field is
filled**. **This is the feature flag**: empty = feature off, and clearing it is the
rollback. No env var, no deploy to toggle. Validate that the value is an `https://`
URL on an allow-listed host (the chosen gateway's domain), so a mistyped or hijacked
admin entry cannot send donors to an arbitrary site. Render the link with
`rel="noopener noreferrer"`.

**D7 — No "Donate" success/cancel return pages in phase 1.** Link-only means the
donor stays on the gateway's page. Return URLs are a later phase (needs a webhook
and the privacy review again).

**D8 — Who signs up is a human decision, not ours.** The gateway account must be in
the clinic's legal name. See Phase 0.

**D9 — Stripe Atlas / a foreign entity is parked, not recommended.** Setting up a
US company to use Stripe would put money in an account that is not the clinic's. That
is a legal and tax question outside this plan; it comes back only if both Pakistani
gateways refuse the clinic.

**Open legal question, not checked:** whether a Pakistani charity may receive
donations from abroad, and under which registration or reporting rules. The partner
guide above hints at an Economic Affairs Division (EAD) step for foreign assistance.
This plan has **not** verified that. Ask the clinic's legal adviser or its bank in
Phase 0; it can block overseas card giving entirely.

## Phases and gates

| Phase | What | Who | Gate to move on |
|---|---|---|---|
| **0 — Answers and account** | Team answers the open questions (registered entity? account in its name? who signs?). Bank confirms the account can take online payments. Pick Safepay or PayFast; ask each for **written** confirmation that they onboard this clinic, the currencies and settlement, fees, whether Zakat/Sadaqa can be separated, and receipts. Re-read the SBP list. Clear the foreign-donation question above. **Human only: papers, bank details, KYC. Nothing here is done by an agent.** | Core Group, maintainer | Gateway account approved in the clinic's name **and** a payment link exists. Without it, stop. |
| **1 — Build** | Setting field + validation (D6); button on the Donate page (amber, hidden when empty); Plan 25 notice and its guard tests updated (D5); tests below. One PR, draft, within the 3-file/250-line guide where possible (likely splits into model+migration, template, privacy notice — three PRs if over). | Agent | Tests green, review clean, maintainer signs off. Ships **dark**: the setting is empty. |
| **2 — Real test donation** | Maintainer fills the setting in production, then makes **one small real donation** with their own card. Verify: the button shows; the link lands on the right gateway page in the clinic's name; the money arrives in the clinic account in PKR; the gateway's receipt/notification arrives; Zakat vs Sadaqa is recorded. Write expected results first, actual after. Clear the setting and re-check the button disappears (**both directions**). | Maintainer | Money arrived and matched. |
| **3 — Announce** | Tell donors (see Release plan). | Maintainer | Phase 2 passed. |

### Tests for Phase 1

- Setting empty → no button on the Donate page; filled → button, correct `href`,
  `rel`, `button--donate`.
- Validation rejects `http://`, a non-allow-listed host, and `javascript:` URLs.
- Privacy page names the gateway when and only when the setting is filled — or, if
  the maintainer prefers, always once the feature ships (decide in D5; **mutation-test
  the guard** by breaking it and watching it go red).
- The Donate page cache (Plan 24) is invalidated when the setting changes — settings
  saves already invalidate it; assert it, since a stale page would keep showing or
  hiding the button.
- The existing amber-scoping test (`button--donate` only where intended) still passes.
- Dark-mode and light-mode screenshots of the button on the real page.

## Precedent map

| Element | Mirror |
|---|---|
| Site setting field | `ContactBankSettings` (`apps/core/models.py`, Plan 04) |
| Page shows block only when set | the map embed on the Contact page (`map_embed_url`, Plan 25 background) |
| Amber button | Plan 05; `button--donate` and its scoping tests in `apps/core/tests.py` |
| Privacy notice + guard | Plan 25 (`apps/core/templates/core/privacy.html`) |
| Cache invalidation on settings save | Plan 24 Track A |

**Gap with no precedent:** URL host allow-listing on an admin field. Small; decided in
D6 rather than invented later.

## Feature flag

**The setting itself** (D6). Unlike earlier plans, this one has a real reason for a
flag: the button must not appear before a gateway account exists and a test
donation has cleared. Empty by default, so merge and deploy change nothing visible.

## Release plan

| | |
|---|---|
| **Access** | The gateway dashboard is held by the named signatory (Phase 0), plus the maintainer if the gateway allows a second user. Wagtail admin access to the setting stays with the existing site admins. Name them in the PR. |
| **Who is told, when** | Before Phase 2: the bank contact (Amanullah) and the signatory, that a small test payment is coming. At Phase 3: Core Group first, then donors via the next newsletter and the Donate page itself. Message is plain: overseas donors can now give by card; Pakistan donors keep Raast/bank. |
| **Gate** | Phase 2's end-to-end test donation, verified in the clinic's bank account. No announcement before it. The deploy itself stays human-triggered (`workflow_dispatch`, dated tag) as for every release. |
| **Rollback trigger** | Clear the gateway-link setting. The button vanishes with no deploy. Trigger it on: a failed or missing settlement, the gateway suspending the account, a donor reporting a wrong payee name, or any privacy concern. Code rollback (re-deploy the previous tag) is only needed if the template itself is broken. |

## Parked, deliberately

| Item | Comes back when |
|---|---|
| Donor accounts | Never required by a link-only flow; revisit only if recurring or repeat donors ask to see history |
| Tracking which donations came from the site | The clinic wants to measure the button, **and** the privacy notice is updated. Umami's aggregate counts of button clicks are the lightest option; ask what any new event carries first |
| Custom checkout / on-site card form | Never without a PCI-scoped design and a security review; hosted checkout covers the need |
| Recurring (monthly) giving | Phase 2 passed **and** the gateway offers it and donors ask |
| Webhooks, success/cancel pages, automatic receipts | The clinic wants confirmation shown on-site; needs its own plan and a privacy review (D7) |
| Stripe Atlas / foreign entity | Both Pakistani gateways refuse the clinic (D9) |

## Not checked (be honest about the gaps)

- PayPal's availability (taken from the maintainer).
- Either gateway's own pages for **charity eligibility, foreign-card acceptance (PayFast), fees, limits and settlement**. Safepay's site was read; PayFast's site returned 403.
- The Pakistani legal rules for charities receiving foreign donations (EAD or others).
- Whether the clinic is a registered entity, and the bank's answer. Both are with the team.
- Whether Raast needs anything from the clinic beyond what the Donate page already shows.

## Reference list

- Stripe, global availability: <https://stripe.com/global> (read 2026-12-04)
- SBP list of authorised PSOs/PSPs (last updated 2 Sep 2026): <https://www.sbp.org.pk/assets/document/List-PSOs-PSPs.pdf> (PDF read directly)
- Dawn, Safepay pilot licence (2022): <https://www.dawn.com/news/1705214>
- ProPakistani, Safepay commercial licence (Apr 2025): <https://propakistani.pk/2025/04/21/sbp-grants-license-to-safepay-allows-yap-pakistan-to-begin-pilot-operations/>
- ProPakistani, PayFast commercial licence (2021): <https://propakistani.pk/2021/05/25/payfast-becomes-first-pakistani-payment-gateway-to-get-commercial-license-from-sbp/>
- Dawn, PayFast with Visa/Cybersource (2022): <https://dawn.com/news/1695275>
- Safepay home page: <https://getsafepay.pk/>
- Unofficial PayFast partner guide (do not rely on): <https://www.scribd.com/document/830160195/Partner-Guide99>
- Repo: Plan 05, Plan 24, Plan 25, `docs/brand-guidelines.md` §2/§4, `docs/architecture-and-ai-brief.md` §5
