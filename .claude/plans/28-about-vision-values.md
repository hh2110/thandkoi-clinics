# Plan 28 — About page: guiding philosophy, vision, mission and core values

**Status:** 🚧 Preview built locally (2026-12-24); no PR yet. Maintainer reviews screenshots first.

## What and why

The board approved "The Thandkoi Clinics Vision, Mission and Values". The About page had
a place for vision and mission but none for the tagline or the seven core values.

## Decisions

- **D1 — Smallest model change.** `AboutPage.tagline` (CharField) and
  `AboutPage.core_values` (StreamField of `CoreValueBlock`: name + one sentence).
  Precedent: `AboutPage.photos` (StreamField on the same page) and
  `NewsletterStatBlock` (small StructBlock in `blocks.py`).
- **D2 — No new CSS.** Values render as `.card-grid--3` / `.card` (Plan 03.5).
- **D3 — The flag is emptiness.** Tagline and values render only when filled, so the live
  page is unchanged until an editor fills them. Clearing them is the rollback.
- **D4 — Wording edits to the docx** (house style only): `well-being` → `wellbeing`;
  serial comma; sentence-case headings and value names; British spelling kept.
- **D5 — "free" → "low-cost" (maintainer, 2026-12-24).** Care is not free for every
  patient, so the mission reads "low-cost medical services, medicines, and financial
  assistance" (the docx said "free"). The vision's "regardless of their economic
  circumstances" is approved; the live "regardless of any discrimination" is dropped on purpose.

## Release

The live copy lives in the Wagtail admin, not in git. After merge and deploy, a person
enters the new text as a **draft** on the About page and publishes it. `seed_core_content`
only affects fresh installs.
