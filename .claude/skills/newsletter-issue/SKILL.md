---
name: newsletter-issue
description: Create a new "Thandkoi Beacon" newsletter issue (or camp report) on the website as an unpublished Wagtail draft, using the site's existing newsletter blocks so it matches past issues. Use when the maintainer asks for a new newsletter, monthly issue, or camp write-up, or hands over photos, numbers or notes for one.
---

Builds one `NewsletterPage` draft under the Newsletter index. The design is not
authored here: the masthead ("The Thandkoi Beacon", beacon photo, Urdu motif),
colours, type and layout are fixed in `apps/core/templates/core/newsletter_page.html`,
`static/css/newsletter.css` and the `templates/blocks/newsletter_*` templates.
**Never write new CSS, HTML or a second layout for an issue.** An issue matches
past issues because it is built only from the blocks below. If the design needs
to change, that is a code change (branch, plan, PR), not this skill.

Content changes need no branch or PR (`CLAUDE.md`, "Content changes"). The write
path is in `docs/content-operations.md`.

## Step 1 — gather inputs, never invent them

Ask for anything missing. Do not guess or pad.

| Need | Rule |
|---|---|
| Issue date and `issue_label` | The cover date and optional label ("Camp Report", "Inaugural Issue"). Never fabricated. |
| Numbers | Only figures the maintainer gives or a real source returns (`DailyAggregate` via `apps.pipeline.monthly_rollup`). State the source. A past issue's numbers are a fixed snapshot. |
| Story text | From the maintainer's notes. Write plain, dignified, specific prose (`docs/brand-guidelines.md` §6). No over-claiming. |
| Photos | Files on disk, plus the answer to "has every identifiable person consented?" per photo. |

If the issue is the routine month-end one built from pipeline data, use the
existing AI drafting flow instead (`manage.py draft_monthly_newsletter`, Plan 09)
and stop here. It already enforces the human-review gate and audit row.

## Step 2 — privacy and consent gates (non-negotiable)

- No patient identifiers or raw rows in the text. Aggregates and counts only
  (`CLAUDE.md`, privacy invariants).
- Every `photo` and every `feature_split` photo needs `consent_confirmed: true`,
  or the block refuses to save. Set it only when the maintainer has said so for
  that photo. If unsure, prefer a context shot (brand-guidelines §5).
- **Resize every photo before any production upload**: 2000px on the long side,
  JPEG quality about 85. Never upload a phone or WhatsApp original (a 12 MP JPEG
  OOM-killed a worker and took the site down on 2026-12-03). Check first with
  `sips -g pixelWidth -g pixelHeight in.jpeg`: under about 1000px on the long
  side is a thumbnail, so flag it and do not resize it (`sips -Z` enlarges).
  Otherwise, on macOS: `sips -Z 2000 -s formatOptions 85 in.jpeg --out out.jpeg`
  (HEIC: add `-s format jpeg`). Upload one image per SSH command or admin
  upload, then check `https://thandkoiclinics.com/healthz` returns 200. Wagtail
  makes the renditions. Full rule: `docs/content-operations.md`.

## Step 3 — compose the body from these blocks only

Field names are from `apps/core/blocks.py`. Check there if they have drifted.

| Block key | Use | Fields |
|---|---|---|
| `stat_band` | The issue's numbers. **At most one**, max 3 stats. | `heading`, `updated`, `stats[{value ≤16 chars, label}]` |
| `highlights` | "Highlights this issue", max 6 items, bold the lead phrase. | `heading`, `items[rich text, bold only]` |
| `feature_split` | An "In focus" story: photo plus text, repeatable. | `eyebrow` (first split only), `heading`, `text`, `photo{image, alt_text, caption, consent_confirmed}`, `reverse`, `pull_stats[≤2]` |
| `paragraph` / `photo` | Plain prose and standalone photos, rendered in one shared wrapper. | rich text / consented image |

Typical order, matching past issues: `stat_band`, `highlights`, one or more
`feature_split` (alternate `reverse`), then any `paragraph`. Set `summary` to a
short teaser; it is the lede, the archive blurb and the Home teaser. Write
`alt_text` for every photo.

Do not touch the masthead, the series name, `static/images/newsletter-beacon.png`
or the link-preview card. They are fixed series assets.

## Step 4 — create the draft, locally first

Build with Wagtail's Python API (example in `docs/content-operations.md`,
"publishing a newsletter issue"), but call **`page.save_revision()` only**. Do
not call `.publish()`.

1. Run it against a local dev database first, in this worktree, with its own
   database (see `CLAUDE.md`). Launch the app and open the draft's preview URL.
2. Take light and dark screenshots of the real rendered preview. Compare against
   the newest published issue to confirm the design matches.
3. Write expected outcomes before the run (block count, stat values, photo
   count) and the real results after. A green test suite does not prove the page
   looks right.

## Step 5 — production and publishing need an explicit yes

Creating the draft on production (SSH into Render, `docs/content-operations.md`)
and publishing it are separate steps, each needing the maintainer's explicit
confirmation in chat. Show the issue title, date, label, block list and photo
list before asking. After publishing, report the live URL.

## Out of scope

- The designed "Beacon" infographic PNGs the clinic team sometimes makes
  outside the repo (one-page image newsletters). This skill makes the website
  issue. Those images may be attached as a `photo` block or a Document, but are
  not generated here.
- Urdu or Pashto translations, and email delivery of newsletters.
