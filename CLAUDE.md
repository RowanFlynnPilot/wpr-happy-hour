# wpr-happy-hour — Claude Code context

Time-aware happy hour finder for Wausau Pilot & Review (nonprofit local newsroom).
Embeds in WordPress via iframe from GitHub Pages.

## Stack & pipeline
Hand-curated JSON → React 18/Vite 8 → GitHub Pages (Actions workflow in
.github/workflows/deploy.yml) → WordPress iframe. Deliberately NO Python, no
cron, no backend, no Supabase — content has no upstream source. Do not add any.

## Architecture invariants
- `src/data/bars.json` is the single source of truth. Schema is enforced by
  `validate()` in src/data/validate.js — the app throws at load, and CI runs
  the same validator (`npm run check`) before every deploy. Keep it that way:
  schema changes update the validator in the same commit, no silent fallbacks,
  no defaults.
- Bar contact info NEVER goes in bars.json (it lives in a separate Notion CRM).
- Tiers are exactly "partner" | "featured" — every listing is a paid placement
  (the disclosure is worded "paid placement" everywhere, never "paid partner
  placement": owner decision 2026-11-28),
  there is no free tier (owner decision, July 2026). Billing and sales live with
  Chris Weber offline; no payment code in the tool. No third tier without
  explicit ask.
- verifiedOn is null until Chris confirms specials by phone; never invent a date.
- Analytics is exactly one Plausible script tag in index.html — no other
  external scripts. Per-listing actions are custom events through that tag
  (LISTING_EVENTS in schedule.js): a count and the listing, never anything about
  the reader. The action rides in the `url` property so it works on any plan.
- Partner reports (`npm run report`) are built from a Plausible export into
  `reports/` (git-ignored: a bar's numbers never ship with the site). Every number
  is from the export; nothing is estimated, and no report shows another bar's data.
- Time logic: start inclusive, end exclusive, no cross-midnight windows,
  visitor's local browser time. Do not introduce timezone libraries.
- Finder layout is a timetable (rows grouped "Until X" / "From X" with a time track),
  adopted 2026-10-26 after the competitive review.
- Single component file (App.jsx) is intentional at this size. Split only
  when a file genuinely has multiple responsibilities. Time/listing logic lives
  in src/schedule.js because three consumers share it (App.jsx, the newsletter
  card src/digest.jsx, scripts/render-digest.mjs); it's unit-tested (`npm test`).
- Newsletter card: digest.html is screenshotted by Playwright at deploy time into
  one PNG per weekday + digest.json (dist/digest/). Verified bars only — nothing
  unconfirmed reaches subscribers. No cron: the card changes only with bars.json. It carries no date, so
  digest.json lists the holidays ahead (`skip`, from holidayOn) and the newsletter
  leaves the card out on those dates.
  The email side lives in the wpr-newsletter repo (auto-sends; confirm before
  touching it).
- Newsletter spotlight (the cheap per-send ad): spotlight.html renders one 970×500
  JPEG per verified bar with `ad` copy (dist/digest/spotlight/ + spotlight.json) in
  the look its bar picked (`ad.style`: photo, menu, neon, marquee — owner decision
  2026-10-26: not one template for every ad). The bar's own photo and logo, copy
  from its own advertising agreed at the sale, labeled "Advertisement". No generic
  or stock-photo demo ad. A new look is a new style in spotlight.jsx/.css under the
  same checks, never a one-off. The render fails on text that runs off or
  collides, or a photo it would stretch — fix the copy, don't loosen the check.
  Bookings stay offline (Broadstreet / the sale) — no ad dates or booking fields in
  bars.json. Sales previews (`?preview=<id>`) are never sent; the collateral sample
  is The Palms Supper Club (owner-approved showcase, featured with its own photo).
- Every listing shows where its specials came from and when (`verifiedOn`, or
  `checked` for sourced-but-unverified). `checked` is set only after actually
  re-reading the bar's own site/posts. Tags and notes come from the call, never guessed.
- Only sourced specials are stated as fact (`sourcedOf` in schedule.js): counts, the
  hero's sentences, timetable placement, countdowns, "next up" and the calendar file
  skip PLACEHOLDER windows; those rows show as "Being confirmed" and fold per group.
- The hero's light follows the visitor's clock (day / golden 3–7 / evening / late);
  its one motion is the count rolling, skipped under reduced motion.
- Holidays (`holidayOn`): Thanksgiving, Dec 24/25, Jan 1 — the Now view claims nothing
  as "pouring" and says to call ahead. Per-bar holiday hours are not in the data.
- Saved bars are localStorage only (key `wpr-hh-saved`): no accounts, nothing sent.
  No storage means no Save buttons. Share uses the browser's own share sheet only.
- index.html carries `noindex` until launch day (LAUNCH.md step 5); the link
  preview image is rendered at deploy from og.html.
- Table tent (tent.html?bar=<id>): a printable sign with a QR code to the bar's
  listing. Never prints specials, prices or times. QR encoder is src/qr.js — no
  QR dependency (dependencies stay React only).
- Search and the A-to-Z view (every bar's whole week; where `?bar=` links land)
  follow the same rule as every list: sourced specials first, guesses folded and
  marked. Search matches a guess only by what it claims (`claimOf`), and nothing a
  reader types is sent or counted — so the address bar never follows the search;
  a link to the view is made only when the reader asks ("Copy a link to this view").
- Listing check (confirm.html?bar=<id>): the owner corrects their own listing and
  their own mail app sends it to Chris in the call sheet's format. No backend, no
  storage; it never sets verifiedOn — that still comes only from Chris's call via
  `npm run calls`. The owner's name and call time stay in the email.
- Outreach wording (the text and email that carry a listing check link) lives only
  in src/outreach.js; `npm run outreach` writes the links for the call sheet into
  git-ignored `outreach/`. Neither holds a phone number or an address.
- `npm run smoke` (scripts/smoke.mjs) runs in the deploy after the build: the built
  pages in a real browser with the clock held still. Its expected numbers come from
  bars.json through schedule.js, never typed in. A new page or view gets a check.
- Seasonal tags (game-day, tom-and-jerrys, hunters) show only in season
  (tagInSeason). The Packers line reads src/data/packers.json, which is entered
  only from packers.com/schedule: never a game, date or kickoff from memory, and
  kickoff stays null while the league can still move it.
- Fonts and photos are self-hosted (public/fonts, public/photos): no Google Fonts or
  other third-party requests at load.
- Paid outbound links (bar websites, sponsor) carry rel="sponsored" + UTM tags.
- Verification lands through `npm run calls -- <call-sheet.csv> [--write]`
  (scripts/apply-calls.mjs): Chris's "Verified" rows set specials, tier and
  verifiedOn in one validated step. Don't hand-edit verifiedOn. The call sheet
  itself stays off the repo (phone numbers).

## Engineering rules
- No fallbacks: one correct path. Fail fast and loud.
- Surgical changes only — minimal diffs, fix root causes not symptoms.
- No overengineering: no state libraries, no routing, no CSS frameworks.
- React stays on 18 on purpose (2026-11-22): React 19 adds about 23 kB gzipped to
  what every reader downloads and the finder uses none of it. Build tools (Vite,
  Playwright) move freely; `npm run smoke` is the check after any upgrade.
- Design system is fixed: teal #3A867C, cream #F6F2E9, Fraunces display,
  Public Sans body, JetBrains Mono for times/prices/data. Tokens in index.css; the
  evening tokens (night, gold) carry featured cards. The spotlight ad is the bar's
  ad, not the finder's: each of its looks sets its own type in spotlight.css.

## Environment
Windows / PowerShell 5.1. Use `;` for command chaining, `python -m pip` if
Python ever needed (it shouldn't be here). GitHub: RowanFlynnPilot.

## Known state
As of 2026-08-01, bars.json holds research-sourced initial data: identity fields
(names, addresses, websites) corrected from public sources; specials are either
sourced from a bar's own advertising (no PLACEHOLDER prefix) or PLACEHOLDER-marked
guesses. Chris (sales) and Shereen (editorial) validate by phone before anything
gets a verifiedOn date. Never invent specials, prices, or time windows — an
unsourced window stays PLACEHOLDER-marked. Malarkey's and Whiskey River were
removed 2026-08-01 (both closed); Sawmill Brewing 2026-09-26 (temporarily closed);
Tiki Beach 2026-09-26 (closed for the season — re-add in spring). A bar's own
Facebook posts count as own-source; match them by page URL, not name (several
"Office Bar"s exist).

Rechecked 2026-11-17 against the bars' own sites: 15 of 21 sourced bars re-stamped;
Hoehn's early bird and Ballyhoos' free old fashioned were no longer on their sites
and are PLACEHOLDER-marked until Chris confirms; Oliva's, Nevermore (sites block
automated reads), Mill Yard, Hatley Hangout (Facebook only) and Hog Creek's prime
rib ounces (menu PDF) still need a manual look.

Hoehn's re-read 2026-11-28: the early bird is still absent. Its site lists a food
special for each day with prices but no serving times, so all seven went in marked
"time being confirmed", in the kitchen's posted hours (owner said to add them).

Untimed specials (owner rule, 2026-09-26): a drink special the bar lists by day
with no time may use the bar's own posted open hours for that day. A food special
needs a serving time the bar states — for that special or its menu, or a kitchen
that serves only one dinner window that day; otherwise its item is
PLACEHOLDER-marked ("PLACEHOLDER — time being confirmed: …") until Chris confirms.
An advertised "happy hour" with no time is never widened to open hours.
