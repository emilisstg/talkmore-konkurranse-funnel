# Project Memory — talkmore-konkurranse-funnel

A living scratchpad of durable facts, decisions, and gotchas. CLAUDE.md is the
curated, stable guidance; this file is the evolving notebook — append as the
project changes. Keep entries terse and dated where it helps.

## Durable facts

- **Three parallel variants, no shared includes.** `index.html` (dagligvare /
  groceries), `reise/index.html` (travel), `mobilabonnement/index.html` (mobile
  sub). They share structure today but are **allowed to diverge intentionally**
  per campaign — syncing is no longer mandatory. Replicate by hand only when a
  change is *meant* to be shared; keep variant-specific changes scoped to the one
  file (e.g. `reise` has age-based lead-splitting the others don't).
- **No build system / framework / deps.** Each page is one self-contained
  ~2000-line HTML file: inline `<style>` + inline `<script>`. Only external
  assets are images/fonts under `assets/`.
- **Root-absolute asset paths** (`/assets/...`), used even from the subfolder
  pages → site must be served/deployed at the **domain root**. Local preview:
  `python3 -m http.server 8000` from repo root (not `file://`).
- **Screen-ID contract is fixed 1–8:** 1 landing · 2 store/agency · 3 pays? ·
  4 age gate (DOB) · 5 operator · 6 form · 7 confirmation · 8 under-18 DQ.
  Shared JS depends on these IDs.
- **`mobilabonnement` omits `screen-2`** (no store question) and its landing CTA
  jumps straight to `goTo(3)`; all later IDs stay identical so shared JS works.
  `progressConfig` differs accordingly (1 of 3 @ 33% start).
- **Airtable field names are Norwegian** and must match the table schema exactly:
  `Navn`, `Epost`, `Telefon`, `Betaler abonnement`, `Alder`, `Operatør`,
  `TM Samtykke`, `Dato` (+ `Butikk` on dagligvare/reise).
- **Credentials live client-side in every file.** Airtable PAT + Meta Pixel ID
  (`1356370719684682`) + `TABLE_NAME` are **shared** across all three. Rotating
  either means editing all three files together.
- **Per-variant config:** Airtable `BASE_ID` (`appn3POxvI8JlDIb4` root /
  `appzz6aznFBVs0Rhy` reise / `appEqUjCOOel4Ug20` mobilabonnement), Pixel
  `content_name` (`dagligvare`/`reise`/`mobilabonnement`), `<title>`, landing CTA
  target, quiz screens, `progressConfig`.

## Decisions / gotchas

- **Lead is counted even if Airtable POST fails.** `submitForm`'s `.catch` still
  fires the Meta Pixel `Lead` event and advances to confirmation — the user is
  never blocked by a backend error. Don't "fix" this into a hard failure.
- **Meta Pixel is GDPR-gated.** It does not load on page load; `firePixelEvent`
  is a no-op until `acceptCookies()` runs `loadMetaPixel()`, and it dedupes per
  page session. Calling it without consent or twice is safe by design.
- **Single combined consent checkbox** (`consent-age`) covers both "over 18" and
  the contact/marketing consent; `submitForm` maps it to `TM Samtykke = Ja/Nei`.
- **Brand color hex values are mandated** (`--tm-*` tokens) — don't change them
  when restyling.
- **No tests / linter / CI.** Verification is manual: walk each variant through
  landing → quiz → form → confirmation, plus the under-18 path.
- **`reise` only: age-based lead split at submit (2026-06).** `submitForm`
  recalculates age from the DOB dropdowns and routes 70-and-over leads to a
  second Airtable base (`AIRTABLE_BASE_OVER70` = `appap8dLTVgS183Pj`, same
  `TABLE_NAME`/PAT as main) and to a dedicated **in-page** ending (`screen-9` /
  `#steg-9`, via `goTo(9)` — no external redirect) with **no** Meta Pixel `Lead`
  event; over-70s must never be pixeled (keeps the pixel off old, low-converting
  leads). Under-70 flow is unchanged. `finishSubmission(isOver70, consentTM)`
  centralizes the success/non-blocking-failure completion (both branches call
  it). 70+ are still entered in the draw (legal compliance), just untracked.
  This adds `screen-9` beyond the 1–8 ID contract — a deliberate reise-only
  divergence. dagligvare & mobilabonnement do NOT have this — don't back-port
  unless asked.
- **`reise` only: duplicate guard at submit (2026-06).** Before the POST,
  `submitForm` calls `isDuplicateLead(...)` which queries the **MAIN** base
  (`appzz6aznFBVs0Rhy`) via `filterByFormula` for a matching `Epost` (case-
  insensitive) OR `Telefon` (stored `+47 NNNNNNNN` format). A hit → `goTo(10)`
  ("Du er allerede med!" `screen-10`) with **no** POST / pixel / lead. The
  over-70 base is intentionally NOT checked (those aren't called on). **Fails
  open**: any lookup error (missing PAT read scope, network, non-200) resolves
  false so a real lead is never blocked. Needs PAT `data.records:read` scope.
  Adds `screen-10` (also beyond the 1–8 contract, reise-only). Soft check by
  design — bypassable, but the goal is honest repeat-submitters who get called
  twice, not abuse.
- **`reise` only: pixel-exclusion by answer at submit (2026-06).** Beyond the
  age split, `submitForm` now also keeps the Meta Pixel off low-value answers via
  `isPixelExcludedAnswer()`: `operator` ∈ {Talkmore, Bedriftsabonnement / "Jeg
  har bedriftsabonnement"} OR `betaler` ∈ {"Betaler ikke for meg selv", "Jeg har
  bedriftsabonnement"} (match is trim + case-insensitive). Matching leads are
  treated exactly like 70+: routed to `AIRTABLE_BASE_OVER70` and the no-pixel
  ending (`screen-9`), with **no** `Lead` event — they still enter the draw, just
  untracked. Implemented by collapsing both reasons into one `skipPixel` flag
  (`isOver70 || isPixelExcludedAnswer()`); `finishSubmission`'s first param was
  renamed `isOver70`→`skipPixel`, and `screen-9` is now the **shared** no-pixel
  ending (over-70 + excluded answers). The exclusion lists live next to
  `finishSubmission` — add/adjust values there. dagligvare & mobilabonnement do
  NOT have this — don't back-port unless asked.
- **`reise` only: phone field is digits-only, exactly 8 (2026-06).** An `input`
  listener on `#telefon` strips non-digits (blocks `+`) and caps at 8; the field
  has `inputmode="numeric" maxlength="8"`; `submitForm` validation now requires
  exactly 8 digits (`!== 8`). UI still shows the `+47` prefix and stores
  `+47 NNNNNNNN`. Pasted full numbers (`+47 …`) collapse to their first 8 digits
  by design (no country-prefix stripping — local numbers can start with 47).
- **`reise` only: screen-3 "pays?" cut to 2 options + under-20 split (2026-08).**
  Question is now "Betaler du mobilabonnement for deg selv?" with two choices:
  "Ja, betaler for meg selv" (stores `betaler='Ja'`, tracked) and "Nei, betaler
  ikke for meg selv." (stores `betaler='Betaler ikke for meg selv'`). The old
  third option is gone; the "Nei" value deliberately reuses the existing
  `PIXEL_EXCLUDED_BETALER` entry, so it routes to the over-70 base + no-pixel
  `screen-9` (no `Lead`) with **no** config change. Grid switched `yn-grid-3` →
  `yn-grid` (2-col); the `.yn-grid-3` CSS block is now unused in reise but left
  in place (shared style still used by the other variants). ALSO: `submitForm`
  now adds `isUnder20 = age < 20` to `skipPixel`, so 18-19 yr olds join the 70+ /
  excluded-answer group → over-70 base + `screen-9`, no `Lead` (they still enter
  the draw). Under-18 is **unchanged** — still hard-DQ'd at the age gate
  (`submitAge` → `screen-8`), never entered in the draw (contest is 18+).
  dagligvare & mobilabonnement do NOT have any of this.
- **All variants: Talkmore branding removed (2026-10).** No Talkmore name, logo,
  favicon or bytt.no "Kundefavoritt" award badge on any page (image files
  deleted; reise hero renamed `assets/hero-reise.png`). The top header (USP
  row) was then removed entirely — markup, CSS, mobile scroll-hide JS and the
  `usp-*.png` icons. Pages now start with the progress bar / landing. Contact lines point to `vian@meisel.no`.
  **Legal text (2026-12):** Meisel AS runs the giveaway *on behalf of* Talkmore
  AS (org.nr. 876 839 342) and Tryggsam i Sverige AB (org.nr. 556920-4091,
  Swedish). Both call consenting leads **separately, each on its own behalf**
  and each is an independent controller. Named in the consent checkbox, the
  landing legal line, rules and privacy modals only — marketing copy stays
  unbranded. The **operator
  quiz option "Talkmore" is intentionally kept** (factual answer; drives
  reise's `PIXEL_EXCLUDED_OPERATOR`). Don't reintroduce the name in copy.

## Conventions

- Edit variants together only for genuinely shared concerns, then diff them to
  confirm intended parity; don't mirror variant-specific changes by reflex.
- Keep Norwegian copy (`lang="no"`) — don't introduce English user-facing text.

## Open TODOs

- (none) — `reise` over-70 split is live: real base `appap8dLTVgS183Pj` wired in,
  in-page `screen-9` ending, shared PAT confirmed to have write access to it.
