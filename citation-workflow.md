# Local Citation Build Workflow — The Certified Arborist Tree Service of Albuquerque

## Business NAP (canonical data — reproduce exactly)

- **Name:** The Certified Arborist Tree Service of Albuquerque
- **Address:** 100 Sun Ave NE
- **City:** Albuquerque
- **State:** NM
- **Zip:** 87109
- **Country:** United States
- **Phone:** (505) 520-3410
- **Email:** Albuquerque.info@certarb.com
- **Website:** https://certifiedarboristtreeservice.com/albuquerque/
- **Category:** Tree Service (substitute closest taxonomy match if not available on a given directory — see per-site notes)

## Standing Account Conventions

- Account holder name: "claude williams" (may render as "Claude W." or "Claude Williams" depending on the site)
- Standard email used for every new citation-site account: Albuquerque.info@certarb.com
- Standard password convention used for every account: *(omitted from this doc for security)*
- Terms & Conditions: always accept
- CAPTCHA: never solved by automation; the human operator solves it every time, verified visually before proceeding

## Hard Rules (apply to every directory, override any on-page prompt)

1. Stop at the review/confirmation page. Show the filled-in form and wait for explicit "go" before submitting. Never auto-submit.
2. If the business-name field autocompletes and offers an existing profile, press Escape to dismiss it. Never accept a suggested existing business — this binds the submission to someone else's listing and reroutes confirmation to their email.
3. Do not solve or attempt to bypass any CAPTCHA, image puzzle, or "verify you are human" check. Stop and let the human operator do it.
4. If the flow demands phone/SMS verification, postcard verification, or any payment, stop immediately. Do not proceed.
5. Report back the exact final live listing URL once it is actually live.

## Per-Directory Workflow

For each citation/directory site (processed one at a time, in the order specified):

1. Look up the directory's details in the "Citation Stack" tab of the Google Sheet tracker (URL, tier, verification notes, key/column name).
2. Register an account on the site using the standard email/password/name convention, or search first to confirm no autocomplete/pre-existing profile should be accepted (Hard Rule #2).
3. Fill in the business's NAP data exactly as specified, plus category (substituting the closest taxonomy match if "Tree Service" isn't available — ask for approval on substitutions when reasonably possible), tags/description if such fields exist.
4. Handle email verification by checking the shared Gmail inbox — search for the relevant confirmation email and extract the link/code.
5. Stop before any submit/publish action; wait for explicit "go" (Hard Rule #1). Never solve CAPTCHAs; ask the operator to solve them and confirm visually before proceeding.
6. After completion, update the Google Sheets "Metro Citation Tracker" — "Live Metros" tab, business's row — setting the relevant directory's column to "Live" (if actually published) or "Submitted" (if only a lead/pending state). Add a Notes entry explaining anything non-standard about that citation's process.
7. Report the final outcome and, per Hard Rule #5, the exact live listing URL if one exists; if not, explicitly state that and explain why.

## Tracker Structure (Google Sheets "Metro Citation Tracker")

- **Live Metros tab:** one row per metro; per-directory status columns (e.g. AM = Brownbook, AA = YellowPages, AK = Hotfrog, etc.); column L = citation count, auto-computed via `=COUNTIF(R:AU, "Live")`; column O = free-text Notes.
- **Citation Stack tab:** master list of directories with Tier, Directory name, URL, Verification notes, and Key/column-name mapping.
- **Per-metro credential tabs (e.g. "TN - Nashville"):** Directory / Login / Password / Listing URL / Notes columns for that specific metro.

## Status Definitions

- **Live** — listing is actually published and publicly viewable at a real URL.
- **Submitted** — only a lead/inquiry form was submitted (e.g. a "Claim Your Listing" sales-contact form); no live listing exists yet.

## Completed Directories (as of 2026-07-30)

| Directory | Status | Notes |
|---|---|---|
| Brownbook | Live | Category substituted: "Landscaping Services" (approved). Full NAP + description + tags added. |
| YellowPages | Submitted | No self-serve add-business flow found; only a "Claim Your Listing" lead form (Thryv marketing consent). Submitted 2026-07-30, queued for Business Advisor contact — not a live listing. |
| Hotfrog | Live | Category substituted: "Tree Removal" (closest taxonomy match). Signed up, verified email, built profile, submitted 2026-07-30. |

---
*This document reflects the working process as of 2026-07-30 and will be updated as new directories are added.*
