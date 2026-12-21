---
workflow: v1
name: Hickory Hills Gc
type: prospect
status: PITCHED
next: 'Pitch SENT to Megan Bechel 2026-12-20 15:08 CST (eventshhgc@gmail.com). Follow-up cron hickory-hills-gc-pitch-followup (job 2d2f48be69ed, Mondays 9:30am) watches for a reply and DRAFTS a bump - never sends. 2026-12-21 09:30 run: NO REPLY (7 mailboxes searched, positive control OK, 0 errors). A bump draft now sits in Josh's Gmail Drafts (APPENDUID 660094221 5140, subject 'Re: Hickory Hills website mockup') - NOT sent, awaiting Josh. NOTE: WORKFLOW.md 7 says no reply means phone/Facebook, never a second email - so the draft may not be the right move. If she replies: pricing is $1,000 build If she replies: pricing is $1,000 build + free family membership, no monthly bill; $100/mo only if she asks. Also open: ask the club for their original vector logo artwork'
blocker: none
last_touched: '2026-12-21'
repo: /workspace/clients/hickory-hills-gc
deploy: https://hickory-hills-gc.pages.dev
slug: hickory-hills-gc
---
# Hickory Hills Gc — client record
## Context
Mockup site for Hickory Hills Gc. Records live in this repo; the published site lives under `site/`.

## Branch state (2026-12-19) — consolidated to `dev`
All work is merged into `dev` (the CF Pages production branch) and pushed. **Every
feature branch has been deleted locally and on GitHub** — `feat/ui-ux-polish-pass`,
`feat/premium-polish-pass` and `chore/runbook-frontmatter-2026-12-17` are all gone.
The repo is now `dev` + `origin/dev` only.

`dev` tip at session close: `b2a8ff6` (status → PITCHED, follow-up watcher
recorded, stale claims corrected). Everything from 2026-12-19/20 is merged into
`dev` and pushed; **every feature/fix branch has been deleted locally and on
GitHub** — including `feat/gift-cards-page`, `feat/weddings-and-clubhouse`,
`feat/event-venue-awards`, `feat/trim-homepage-duplication`,
`feat/golf-forward-homepage`, `feat/awards-and-clubhouse`, `feat/volume-one-badge`,
`feat/leagues-events-merge`, `fix/mobile-scroll-polish`,
`fix/gift-card-online-purchase`, `fix/mockup-footer-copy`,
`fix/gift-card-denominations`, `fix/gift-cards-standalone` and
`fix/homepage-section-alignment`. The repo is `dev` + `origin/dev` only.

Shipped commits from the 2026-12-19 session: `7c9eca3` (Google Maps), `27aebfc` (brand asset set),
`a3af536` (og/twitter meta), `0c6c948` + `9b7174a` (premium polish pass),
`2b365e0` (junior photo), `2879505` (footer tee sheet), `7fd205c` (ghost button),
`dfc7613` (homepage duplicates), `c32a370` (mobile menu CTA), `4c9c7d2` (stats grid).

**Deploy flow:** CF Pages production branch is `dev`. Pushing to `dev` redeploys
production directly. The repo's GitHub rules require a PR, so pushes are made with
the bypass rule — Josh has been told this and accepted it for this repo.

## Premium polish pass + dedup (2026-12-19)
Branch `feat/premium-polish-pass`, merged to `dev` and shipped.

**CTA contrast inversion.** Three CTAs on dark surfaces were failing WCAG AA badly
(`/ season` on the featured membership tier, the "Most Popular" badge, the ghost
button on the hero). Dark green fill on dark green was 1.28:1. Fixed by inverting to
a cream fill with dark ink, scoped to `.btn--cream` — every CTA on a dark surface now
measures **13.3:1–14.0:1** by pixel sampling, not computed styles.

**Fabricated data removed.** The per-tee "Slope 60.0 / Rating 98" chips did not exist
on the club's printed scorecard or on `golfhickoryhills.com`. Replaced with **Par 63**,
which the club publishes. Exact tee yardage totals (Blue 4,195 / White 3,979 / Red
3,467) are kept — those are real. The club-level **Slope 60.5 / Rating 96** IS
published on their own Course Info page and was retained.

**Homepage duplication audit.** Josh asked whether the homepage just duplicated the
subpages. Audited every section against its subpage: most are intentional teasers
(partial content + a link to the full page) and were left alone. Two were not:
- **Leagues** — all 8 leagues verbatim, identical to `pages/leagues.html`. Cut to 3
  representative cards + a link to the full 7-league schedule.
- **Contact** — the full staff directory AND a duplicate Google Maps iframe. Cut to
  phone + email + a link to the Contact page; the embedded map was dropped entirely
  (it duplicated a third-party iframe load on every homepage visit).

Homepage height 20,693px → **19,208px** (24.5 → 22.8 phone-screens).

Three bugs caught while building that: an inline-style patch left `.contact__info`
unclosed (caught by running Python's `html.parser` over the file, 0 errors — not by
eyeballing); `.events__all a` and the new contact links had no dark-surface colour
rule and would have rendered default browser blue (fixed, pixel-verified at 13.3:1);
and the leagues teaser's 4-column grid left one cell empty with only 3 cards (added
a 3-column `--teaser` variant scoped to the homepage, leaving `pages/leagues.html`
untouched).

## Mobile menu CTA unreachable (2026-12-19, commit `c32a370`)
Josh reported the mobile menu cut off at the bottom. It was worse than "cut off":
`.mobile-menu` had `overflow-y: visible` and a fixed `inset: 0` with no scroll, and
its content is **835px** tall (8 links + the CTA). On any viewport shorter than that —
which is most real phones once the browser address bar is accounted for — the
**Book a Tee Time button rendered entirely below the visible area with no way to
reach it**. Measured: on an iPhone SE (667px) and a 700px viewport simulating the
address bar, the button sat at 761–835px, past the bottom edge.

Fixed with `overflow-y: auto` + `-webkit-overflow-scrolling: touch`, and
`padding-bottom` now adds `env(safe-area-inset-bottom)` so it clears the home
indicator on notched phones. Verified reachable after scrolling on both previously
broken cases; on a full-height viewport there is still no scrollbar and nothing is
cut off.

**Lesson:** a fixed full-height overlay MUST scroll. Test mobile overlays at a
**667px** viewport (and at 700px to simulate browser chrome), not just at 844px —
844px hides this bug entirely.

## Stats strip divider bug (2026-12-19, commit `4c9c7d2`)
Josh flagged the course-stats strip (Par / Holes / Slope-Rating / Tee Sets / Acres) —
the dividing lines did not connect, showing segmented per-row rules and an empty
sixth cell.

**Root cause:** `.facts__grid` drew dividers with `border-right` on every cell plus
hand-written `nth-child` overrides per breakpoint, each tuned for one column count.
With 5 items in 3 columns the last row has 2 cells, so rules correct for 5 columns
became wrong at 3 and 2 — leaving floating segments and a hole.

**Fix:** replaced the hand-tuned borders with the **gap + background** pattern this
codebase already uses for `.leagues__grid` — `gap: 1px` over a `--c-rule` background
with each cell painted `--c-cream-2`. The grid draws its own dividers, so they stay
continuous and aligned at any column count with no `nth-child` math to get wrong.
Added `.facts__item:last-child { grid-column: span 2 }` below 880px so the fifth cell
spans the leftover columns instead of leaving a hole. Moved the 880px breakpoint from
3 columns to 2 so mobile and tablet share one shape (2+2+1) and both render as a
fully connected table.

**Lesson:** per-cell `nth-child` borders in a grid are a per-breakpoint bug factory.
Use `gap` + background — the grid then renders correct dividers at every width with
no overrides to maintain. Same pattern as `.leagues__grid`.

Checked the other ruled grids for the same class: the hero stat strip is 4 items in 4
columns and its 2×2 mobile fallback is already correct; no other grid draws
dividers per cell.

## Mobile scroll polish review (2026-12-19, commit `96d0184`)
Josh's ask: review mobile scroll animations, "some of the scroll animations
and stuff don't work as intended."

Ran a thorough Playwright audit — iPhone 13 emulation, all 9 pages, two
scroll speeds (realistic incremental + one big fast flick-scroll jump) —
checking for `.reveal` elements stuck at opacity 0, elements caught
mid-transition after settling, and console errors. All came back clean on
every page at both speeds. The reveal system itself (IntersectionObserver +
a 1200ms force-reveal fallback) is sound.

**Two real mobile-browser bugs found**, both the kind a headless Chromium
check can't surface:

1. **Hero used static `92vh`.** Mobile Safari's `vh` is locked to the
   browser's expanded-chrome state, so as the address bar collapses on the
   first scroll, the hero visibly jumps/jitters. Added `92dvh` (dynamic
   viewport height) as an override, kept `92vh` as the fallback.
2. **Mobile menu had no `overscroll-behavior`.** On iOS Safari, flicking past
   the top/bottom of the open scrollable menu overlay without this "leaks"
   the scroll gesture to the page behind it, rubber-banding the background.
   Added `overscroll-behavior-y: contain`.

**Checked and confirmed NOT a bug:** the mobile menu's "Book a Tee Time" CTA
sits below the initial viewport (menu content is 941px vs a 664px viewport),
which first looked like a regression of the earlier cutoff fix. Verified by
actually scrolling the menu container to its end — the CTA is fully
reachable (ctaBottom 632 ≤ winH 664). That's the existing `overflow-y: auto`
fix working as designed.

Verified: 18/18 page x viewport rows clean, 0 structural HTML errors, CSS
braces balanced (533/533), both new properties confirmed computed on a real
iPhone-13-emulated page, 0 contrast regressions.

## Leagues above Events, merged (2026-12-19, commit `b53a7f5`)
Josh's ask: put weekly leagues above events, and collapse the two into one
section that still links out to the leagues page (and the events page).

Was two separate sections — Events 482px + Leagues 757px, 1,239px combined.
Now one "Leagues & Events" section at 585px, leagues-first: the headline and
first body sentence are about leagues, events is the second sentence and
second link. Two distinct stacked links rather than one doing double duty —
"Full league schedule, all 7 leagues" and "See the full events calendar."
The 3-card league-card grid came off the homepage (same cards live on
`pages/leagues.html`) to match the rest of the homepage's teaser pattern.

Dead CSS removed: `.events__grid`, `.events` (bg-only rule, its section id
no longer exists on the homepage), `.leagues__grid--teaser`. Confirmed
`pages/events.html` and `pages/leagues.html` keep their own `.event-card`,
`.league-card`, and base `.leagues__grid` rules — none of those are dead.

Total homepage height: 10,695px → 10,175px.

Verified: 18/18 page x viewport rows clean, 0 structural HTML errors, CSS
braces balanced (533/533), both links resolve 200, `tel:` href re-verified
as real digits with 0 literal placeholders. Confirmed live section order
on production (clubhouse → leagues → membership).

## Volume One badge + AI-slop audit (2026-12-19, commit `54dd7b4`)
Josh's ask: add the Chippewa Valley "voted best" badge if it would look nice,
and do a final polish pass removing any AI slop.

**Badge:** used the real Volume One "Best of the Chippewa Valley" reader-poll
graphic, pulled from `/workspace/clients/beauty_and_blendz/site/images/
best-of-chippewa-valley.png` (confirmed generic — no business name baked in —
by vision read before reuse). First attempt was a hand-built SVG seal with
circular `textPath`; rejected after the bottom-arc text collided and clipped
("19 Years Running" + "CHIPPEWA VALLEY" on the same radius, no vertical
offset) — and even fixed, it would have been a fabricated badge. Josh
redirected to the real asset instead.

**Placement:** tried the hero photo first (top-right corner, the classic
trust-badge overlay) — vision caught that the badge's native yellow/red/blue
clashed against the hero's quiet green/cream/brass palette ("a sticker from a
different brand kit"). Moved to the top of the Awards section instead — its
actual semantic home, since it's literally the poll the six award cards cite
— on a plain parchment background rather than a busy photo. Light
`saturate(0.82) brightness(0.98)` softens it without erasing the
externally-issued look (third-party badges are SUPPOSED to carry their own
colors — that's what makes them credible, not a flaw to fix).

**AI-slop audit:** grepped for stock filler phrases (nestled, unlock, elevate,
unparalleled, game-changer, seamless, etc), emoji, and backdrop-filter/
glassmorphism overuse. Zero matches on all three — the copy was already
clean, nothing to cut.

**QA harness fix:** the local dimension-drift check flagged any image whose
declared width/height attribute didn't match its natural pixel size — but a
deliberately downscaled badge (140×140 source declared 100×100, same aspect
ratio) is correct intrinsic-size-hinting practice, not a bug. Fixed to check
aspect-RATIO drift instead of absolute dimension drift.

Verified: 18/18 page x viewport rows clean, 0 structural HTML errors, CSS
braces balanced (540/540), badge loads and renders at 84×84 on both desktop
and mobile with no overflow.

## Pitch to Megan Bechel (2026-12-19, commit `a591083`) — **SENT 2026-12-20 15:08 CST**
`pitch-2026-12-19.md` at the repo root. Josh reviewed the body, then sent it
himself from the Gmail draft: From `Josh Carter <support@jjctech.net>` to
`eventshhgc@gmail.com`, subject "Hickory Hills website mockup". Verified in
Sent Mail (1 message, Message-ID `CACi3-Fg12=9cmSMaU8sRcO2jrFXpgn1rrntXaX=zJFumJW98Gg@mail.gmail.com`).
It was drafted and parked as a Gmail draft first — never auto-sent (WORKFLOW.md §5).

**Who Megan is:** Group Outings and Banquet Facilities Personnel. **John Norby
is the General Manager**, Darlene Junker the Superintendent. Megan's inbox is
`eventshhgc@gmail.com`; general is `info@golfhickoryhills.com`. Megan is the
right first contact because the mockup's biggest wins are event wins, but the
website budget is not hers to sign off — the email leaves room for her to loop
in John.

**Who the club's site vendor is:** their site is **Squarespace**, and the
footer reads "Website design by TwinCitiesGolf.com" — a golf
marketing/directory company ("Voted Minnesota's #1 Golf Website", course
directory, tee times, USGA handicap cards, golf events), NOT a web-design
agency. So the email asks two things: what the club pays TCG, AND what else
TCG does for them besides the website. If the fee bundles directory listing +
tee-time distribution, Josh is replacing a bundle, not a site, and needs to
know what he'd be taking over. This is the highest-value question in the
email.

**Pricing (Josh's call):** $1,000 for the build + a free family membership
covering maintenance. No separate monthly bill. The build is $500 under the
OFFER.md Website canon ($1,500); the membership is worth $1,500 at the club's
list family rate vs the $500 Josh actually pays, so the membership is the
better half of the deal and there's no second ask. **$100/month is deliberately
NOT in the email** — Josh wants to start with the mockup and talk pricing
later. Put the $100/mo in the reply when she asks what it costs.

**Also found:** the club's site has NO gift card page, NO weddings/venue page
(`/group-outings` 404s), and mentions NONE of its event-venue awards.

### Volume One 2026 awards — verified against Volume One, not the club's marketing

| Category | Place |
|---|---|
| Best Golf Course | 1st |
| Best Rehearsal Dinner Venue | 1st |
| Best Venue for a Wedding Reception | 2nd |
| Best Wedding Venue | 3rd |
| **Best Special Event Venue — Large (100+)** | **1st** |
| **Best Special Event Venue — Small (under 100)** | **1st** |

The two Special Event Venue wins were **not on the club's site at all** — and
they are first-place wins in exactly the category Megan runs. Added to the
homepage awards strip and the outings venue section (commit `ae870f4`).

**The "19 years" nuance:** Volume One's 2026 Hall of Fame lists Hickory Hills
as a **15-year** winner for Best Golf Course (since 2011). The club's own
"19 years" claim counts the Readers Choice Awards alongside Volume One. The
site's "19 Years Running" item sits beside a separate "Readers Choice Award"
item, so the mockup doesn't contradict the club. **Don't put "19" in the
email — let Megan say it.**

### Awards strip had to become a grid
The strip was a flex-wrap; the fifth item broke it into a ragged 3+2 triangle
with each row centering independently. Now an explicit 5-column grid (3
below 1100px, 2 below 760px, 1 below 420px).

Three separate bugs hit while fixing it — all three would have shipped as a
"looks fine" strip:
1. Icons stack above their labels so all five share one baseline (measured:
   iconTop 457 on every item, item height 81 across the row).
2. The label box needs a **fixed height, not min-height** — the "1st"/"19"
   figures are 1.4rem display type and inflate their line box, so a two-line
   label came out taller than a one-line one.
3. The label text needs an inner `.awards__label-text` wrapper, or the
   `<strong>` becomes its own flex item and the figure drifts off the words.

**Lesson:** when a flex child must stay inline with its siblings, wrap it.
Making the parent a flex container turns every child into a flex item.

## Awards + Clubhouse sections on the homepage (2026-12-19, commit `7aa5333`)
Josh could not find the awards or the Bloody Mary on the site. Both were real
but effectively invisible:

- The awards were a thin 5-item strip 8% down a 12,500px page; the detailed
  cards were only on the Outings page 37% down. Nothing on the homepage said
  "1st place" in a readable way.
- The Bloody Mary was one sentence in a policies tile 83% down, sitting
  between Dress Code, Payment, and Pro Shop. Their current site has **NO food
  or bar content at all**, so it was a real differentiator buried in a footnote.

**What shipped:**
- The strip is replaced by a full **awards section** at the top of `<main>`
  (y=976px desktop, 1033px mobile) with all six verified placements as cards:
  1st Best Golf Course, 1st Best Special Event Venue Large, 1st Best Special
  Event Venue Small, 1st Best Rehearsal Dinner Venue, 2nd Best Venue for a
  Wedding Reception, 3rd Best Wedding Venue. All FOUR first-place cards get
  the same brass border + ring + trophy treatment (measured: placeColor
  rgb(111,83,48), brass border, brass ring on all four; 2nd/3rd rgb(20,42,29)
  with no ring).
- New **Clubhouse & Bar** section right after it (y=1922px): the Motherload
  Bloody as a dark-green feature card, plus the clubhouse and the on-course
  bar. Sources: Volume One's 2026 Best Bloody Mary writeup (which stops by
  Hickory Hills and tells readers to ORDER the Motherload — it never claims a
  win, because Big T's Saloon won that category in 2026) and the club's own
  group-event-facilities page for Full Bar, Limited Food Menu, Beverage Cart,
  and catering.
- Lede says "four of them first place" — the card count is four, not two.
- Dead CSS removed with the strip: `.awards`, `.awards__status`,
  `.awards__dot`, `.awards__inner`, `.awards__item`, `.awards__label-text`,
  and the `.awards__dot` keyframe reference in the reduced-motion block.

### Two image dimension mismatches fixed (layout shift)
`gallery-hill.jpg` declared 1400x872 but is 1400x788. `split-course.jpg`
declared 1000x1091 but is 1000x1250 — the events page already had that one
right at 1000x1250, which is how the discrepancy was spotted.

### The QA harness was reporting a false positive
`wed_verify.py` counted any image with `naturalWidth === 0` as broken. A lazy
image below the fold has `naturalWidth 0` until it scrolls into view, so
every below-fold image read as broken and the homepage "failed" 2 rows. The
harness now forces `loading=eager` and scrolls the page before counting, and
also checks declared-vs-actual dimensions. 18/18 rows clean.

**Lesson:** a broken-image check that does not scroll is measuring lazy
loading, not breakage. Verify a suspect image by scrolling it into view
before concluding it is broken.

Verified: 18/18 page x viewport rows clean (HTTP 200, 0 broken images, 0
horizontal overflow, 0 fonts under 12px, 0 dimension drift). 100 contrast
checks on the new elements at 1440 and 390, 0 failures. HTML parses with 0
structural errors on all 9 pages. CSS braces balanced (542/542).

## Homepage reorder — golf-forward (2026-12-19, commit `19bdd2f`)
Josh's call: the site should lead with golf, not awards and the bar. The
previous order put two full content sections between the hero and any golf
content at all:

Hero → **Awards (946px)** → **Clubhouse (717px)** → Gallery → Conditions →
Facts → Course → Events...

Combined the two new sections were 1,663px — nearly double the hero — with
zero course photos or copy in between. Reordered to:

Hero → Gallery → Conditions → Facts → Course → **Awards (620px)** →
**Clubhouse (614px)** → Events...

Golf content now leads every time. Also shrank both sections by ~26%
combined (1,663px → 1,234px) so they read as supporting credibility rather
than headline features: the awards grid went 3 columns to 6 (one row on
desktop instead of two), card padding and icon/numeral sizes cut roughly
30%, both sections switched from `.section` (6rem padding) to
`.section--tight` (4rem), and the Motherload card's two short paragraphs
merged into one.

Verified: 18/18 page x viewport rows clean, 0 contrast failures on the
shrunk elements, 0 structural HTML errors, CSS braces balanced (542/542).
Confirmed live order on production matches.

## Homepage de-duplication, round 2 (2026-12-19, commit `749ec77`)
Josh's call: still too much scrolling, and no need for a full tier/rate/
lesson/form list on the homepage when a click gets you the full page.
Five sections were reproducing their dedicated subpage almost verbatim:

- Events (940px → 482px) — dropped the 3-card sample event grid.
- Membership (1007px → 482px) — dropped all 3 tier cards (8 tiers, 5
  bullets each) for one paragraph and a single "Compare all membership
  tiers" link.
- Rates (876px → 498px) — dropped the 3-card rate grid for the two
  headline numbers inline in the lede.
- Junior (876px → 589px) — dropped the 3 lesson-slot cards for one
  paragraph.
- Outings (1252px → 511px) — dropped the entire inline inquiry form (10
  fields) plus the 6-item "what we help with" list for two buttons:
  Plan an Outing (links to the real form) and Call the Clubhouse.

Total homepage height: 13,084px → 10,695px (18% cut). Dead `.outings`
grid CSS removed — the homepage was its only user.

**Real bug caught before shipping:** a `tel:` href got written with the
display-redacted digits (`tel:+171****4543`) rather than the real number
— Hermes's terminal output redacts phone numbers in its display, so a
patch result that LOOKED fine in the tool-call diff had actually written
the asterisks literally into the file. Caught by grepping the file
directly for the literal string, not by trusting the diff.

Verified: 18/18 page x viewport rows clean, HTML 0 structural errors, CSS
braces balanced (539/539), all 6 trimmed-section links resolve 200, 6 real
`tel:` hrefs confirmed and 0 literal placeholders.

## Pitch email — drafted as a GMAIL DRAFT, then SENT by Josh (2026-12-19/20)
Josh's instruction: **"Don't send right away. Put in drafts."** The pitch to
Megan Bechel was parked in `littlecarter21@gmail.com`'s Gmail Drafts, addressed
to `eventshhgc@gmail.com` (the club's events inbox — routes to her). He
reviewed it and **sent it himself from the Gmail web UI on 2026-12-20 at
15:08 CST** — verified in Sent Mail. The body was updated once more before he
sent it (the gift card bullet, to match the standalone-cards restructure).

Draft details (for the record):

- Subject `Hickory Hills website mockup` · From `Josh Carter <support@jjctech.net>`
- Message-ID `<179779927900.1250661.18095452148953825063@jjctech.net>` ·
  APPENDUID 5133 · verified by fetching it back out of Drafts
- Plain text only, no markdown markers, phone inside the body

**Don't write a new IMAP script.** `/root/.hermes/scripts/pitch-followup-check.py`
is the canonical "NEVER sends. Drafts only." tool — load it via `importlib` and
call its `Session` + `append_draft()`. It already handles the Gmail footguns
(quoted mailbox names, `imaplib.abort` reconnects, stale session must never
read as "no reply").

SMTP works: `smtp.gmail.com:587` + STARTTLS, app password from
`/root/.hermes/.env` (`GMAIL_APP_PASSWORD`). **1Password CLI is not signed in
on this host** — the env-file path is the working one.

## Gift cards are STANDALONE; certificates and punch card are seasonal (2026-12-20)
Josh: **"lets be clear. gift cards are on the own. the ones i posted the other
day were holiday promos."** The page had baked the 12/19 holiday flyer in as if
it were the standing product. Fixed.

**What changed on the page:**
- The three tiles ($25, $50, $100) are now just the product: same plain line
  on each ("Redeemable for rounds, cart fees, or punch cards"), real 2026
  walking/cart rates, and a value line showing what the card covers. No
  certificate promises. All three tiles are now structurally identical.
- Headline "Two cards. Two free rounds." → "Three cards. Any amount you like."
  Eyebrow "This Holiday Season" → "Gift Cards". Hero lede, section lede,
  "How to Get One" steps 1 and 4, and the meta description all de-promised.
- Seasonal material moved to its own labelled section: "Seasonal / The holiday
  extras." — punch card BOGO 25% plus the $50 → free 9-hole / $100 → free
  18-hole certificates, framed as offers that "come and go with the season."
- Grid 3-up (2 ≤1100px, 1 ≤720px); card CTAs full-width so buttons align.

**CUT: the "Every membership comes with a gift card" section.** Josh flagged it
("what's that claim about included free with College/Junior memberships?") and
it could not be sourced:
- Their live site corroborates nothing — zero "gift" mentions on `/memberships`,
  `/junior-programs`, `/course-info`.
- Their memberships page lists what memberships actually include: 2 × 9-hole
  guest passes, a member towel, 10% merch discount — **no gift card**.
- The tier mapping ("College/Junior → free $25 card") was my synthesis, not a
  quote, and used tier names that don't exist — their real tiers are
  **Student** and **College & Tech School Student**; there is no "Junior"
  membership tier (there's a separate Junior Programs program).

**Lesson:** a club flyer is a snapshot of one seasonal promotion, not the
product catalog. Don't let promo terms become standing site copy. And when a
claim's only source is one flyer the club's own site doesn't corroborate, it's
worth checking with Josh before publishing it to a prospect.

**The draft was updated too** — the gift card bullet now says "built one out —
$25, $50, $100, or whatever amount someone wants" and no longer mentions
certificates or a punch card deal. The Gmail DRAFT was replaced (old one
marked deleted and expunged, verified exactly 1 deleted message before
expunging): **1 draft to eventshhgc@gmail.com, 0 in Sent.**

## ForeUp gift card page — from Josh's screenshot (2026-12-19/20)
Josh sent a phone screenshot of the club's real ForeUp "Purchase Gift Card"
page: denominations **$25 / $50 / $100 + custom "Other amt."**, and *"Gift card
details will be emailed to you immediately."* The page is an Angular SPA behind
a login gate that 403s a headless browser — **ask Josh for a screenshot rather
than trying to scrape it.**

Three site fixes came out of it (all later superseded by the standalone-cards
restructure below — kept here for the trail):
- Mockup gift card page now states "$25 cards and custom amounts are available
  too" (it implied $50 was the floor).
- "How to Get One" step 3 was "Collect at the clubhouse" — wrong for an ONLINE
  order, since you never collect anything, it's emailed. Now "Get it your way":
  online = emailed immediately; phone = ready at the clubhouse.
- The two $50/$100 tiles were the headline pair (those carry the free
  certificate); $25 was stated in the note, not as a third tile. **Superseded:**
  all three are now standalone tiles, $25 first, per Josh ("are you not going
  to make the website start at $25?").

## Homepage section-head alignment (2026-12-20, commit `8ea789c`)
Josh: *"on the main page why is some stuff left aligned and most centered"*,
then *"specific. public play section im looking at"*.

Two separate defects:
1. Six of eight section heads used `.section__head--center`; **Public Play
   (rates)** and **gallery** used the plain `.section__head`, so they read as
   leftovers. Both now use `--center`.
2. Public Play's lede had inline `style="margin-top: 1rem"` while every other
   centered section used `style="margin: 1rem auto 0"`. With `max-width:
   560px` and no auto side margins, the lede box sat hard against the
   container's left edge while its text centered *inside* that box — heading
   at page center, body copy **328px to its left**, same section.
   `text-align: center` alone does not center a max-width block; it needs
   `margin-left/right: auto`.

Verified by measurement, not eyeball: every section head's eyebrow, h2 and
lede measures **0px offset from the page's horizontal center** — 8/8 sections,
and 0 off-center elements site-wide (audited every `p`/`.lede`/`h2`/`h3`/
`.eyebrow` with `text-align:center`). Clean at 390px, 768px, 1440px.

Note: a vision read called a long *centered* paragraph "left-aligned" (a long
centered line starts at the container edge, so it reads that way in a crop).
Measure alignment numerically — don't trust a vision read on it.

## Follow-up: what happens now (2026-12-20, status → `PITCHED`)
The pitch went out at 15:08 CST. Per WORKFLOW.md §7 a `PITCHED` prospect needs a
follow-up watcher, so one is set up.

**Cron:** `hickory-hills-gc-pitch-followup`, job id **`2d2f48be69ed`**,
Mondays 09:30 America/Chicago, delivering to origin/inbox.
- Runs `/root/.hermes/scripts/hickory-pitch-followup.sh`, a thin wrapper over
  the canonical `pitch-followup-check.py` — do not write a second checker.
- Args baked into the wrapper: `--from eventshhgc@gmail.com --since 20-Dec-2026
  --subject 'Re: Hickory Hills website mockup' --mockup-url
  https://hickory-hills-gc.pages.dev --fb-note 'no pressure' --in-reply-to
  '<CACi3-Fg12=9cmSMaU8sRcO2jrFXpgn1rrntXaX=zJFumJW98Gg@mail.gmail.com>' --draft`.
  The `--in-reply-to` threads the bump under the original pitch so the subject
  "Re:" is honest. **`--fb-note` is overridden on purpose** — the script's
  default claims "I also sent you a message over on Facebook", and no Facebook
  message was sent. That default would have put a false statement in a draft
  Josh could have sent.
- **DRAFTS ONLY — it never sends.** With no reply it appends a bump to Josh's
  Gmail Drafts; Josh reviews and sends from the web UI. With a reply it reports
  the reply and drafts nothing. A degraded mailbox read exits 2 and is reported
  as UNKNOWN, never as silence.
- Pause with `hermes cron pause 2d2f48be69ed` if the weekly bump drafts pile
  up faster than Josh sends them.

**When Megan replies:** pricing is $1,000 build + free family membership
covering maintenance, no separate monthly bill. $100/month comes only if she
asks. The email's open ask was what they pay TwinCitiesGolf.com and what else
TCG handles for them — if it's a bundled fee, Josh is replacing a marketing
bundle, not a website, and the reply should address that.

## Follow-up log

**2026-12-21 09:30 CST (cron `2d2f48be69ed`, first run) — NO REPLY.**
Checker: `pitch-followup-check.py` searched 7 mailboxes (INBOX, All Mail, Spam,
Junk E-mail, Trash, Keep, Personal) for `FROM eventshhgc@gmail.com` since
20-Dec-2026. 0 hits in every mailbox, 0 errors, 0 reconnects, positive control
passed (2 hits) → `search_path: ok`, `reliable: true`. **"No reply" is a
trustworthy read here, not a degraded one.**

**Bump DRAFTED, NOT SENT.** `APPENDUID 660094221 5140` into `[Gmail]/Drafts`,
subject "Re: Hickory Hills website mockup", From `Josh Carter
<support@jjctech.net>` to `eventshhgc@gmail.com`, threaded under the original
pitch via `--in-reply-to` (Message-ID `CACi3-Fg12=9cmSMaU8sRcO2jrFXpgn1rrntXaX=zJFumJW98Gg@mail.gmail.com`).
Verified by reading the Drafts folder back: exactly ONE draft exists there and
it is this one (Josh's 69-message Sent Mail still shows the original pitch as
the last outbound message — nothing was sent by the cron). Josh reviews and
sends it from the Gmail web UI, or ignores it.

**Bounce check — false positive, NOT a bounce.** The first run flagged one
"bounce-like" message: `Massive <postmaster@mail.massive.com>`, "23/5 is live,
plus the biggest options update we have shipped", 2026-12-21 09:32 UTC. Read
the full message: it is a **bulk marketing newsletter from Massive** (the club's
email vendor / a mailing list), with a `List-Unsubscribe` header and an empty
body — nothing to do with the pitch. The checker matched it because "postmaster"
was in the From line.
**Fixed in `/root/.hermes/scripts/pitch-followup-check.py`:** the bounce
detector no longer treats a bare `postmaster` From as proof. It now requires a
real DSN marker — `mailer-daemon` in the From, or one of `undeliver` /
`delivery status` / `returned mail` / `delivery failed` / `failed to deliver` /
`mail delivery failed` / `could not be delivered` in the Subject. Re-ran the
checker (dry run) after the fix: `bounce_like_messages: []`, still
`reliable: true`, `replies_found: 0`. The fix is generic — it protects every
pitch-follow-up cron, not just this one.

**Next step — read WORKFLOW.md §7 before sending the draft.** The lane rule is
"No reply → phone or Facebook. Never a second email." The cron drafts an email
bump because that is what the script does, but the drafted email may not be the
right move one day after the pitch (sent 2026-12-20 15:08). Megan's channel for
events is the club; the phone/FB path is the lane-correct follow-up. **Josh's
call — the draft stays unsent either way.**

## Gift cards page (2026-12-19, commit `705d8b2`)
New `site/pages/gift-cards.html`. The flyer Josh supplied (2026-12-19) was the
original source for the terms below — **but those terms are HOLIDAY PROMOS,
not standing offers** (see the standalone-cards section above). For the record,
what the flyer said: $50 card comes with a FREE 9-hole certificate, $100 card
with a FREE 18-hole certificate; punch card BOGO 25% off; and a free gift card
with membership. **The membership-gift-card line was CUT from the site** — it
was uncorroborated by the club's own site and used tier names that don't
exist. The certificate and punch card terms survive only inside the labelled
"Seasonal / The holiday extras" section.

**CORRECTED (2026-12-19, later that night):** the "no online purchase" line
above was **wrong**. Josh confirmed gift cards CAN be bought online through
the club's ForeUp system at
`https://foreupsoftware.com/index.php/booking/21836/9075#/giftcard` — and the
evidence backs him: that ForeUp instance renders as "Hickory Hills Golf Course
- Online Booking", its nav has a "Buy Gift Card" item, and the booking payload
contains `"online_giftcard_purchases":"1"`. The gift card path is simply **not
linked from anywhere on their live site** (which links ForeUp for `#teetimes`
only) — that gap is the real value-add.

The gift card page now leads with a "Buy online" button to that ForeUp flow,
with "Call to order" as the secondary CTA. Denominations on the page are from
the club's own holiday flyer Josh supplied, not from ForeUp (the ForeUp
checkout itself is an Angular SPA behind a login gate and could not be
scraped headless). See the CORRECTION section in `pitch-2026-12-19.md`.
Gift card + certificate combined values (still on the page): $50 card =
$68.25–$79.00, $100 card = $127.50–$143.25.

Nav: added to the mobile menu + footer "Play" column on all 8 pages. **The desktop nav
was left alone** — measured only 78px of free space at 1440px, and it already wraps to
two rows at 1024px. Adding a 9th item would crowd it.

Gift cards are CSS-built (cream face, green band, embossed depth), no new image assets.

## Weddings & events venue (2026-12-19, commits `6a8dccf` + `8be179b`)
A "Weddings & Celebrations" section on `site/pages/outings.html`, plus homepage awards
and clubhouse copy.

**Real, verified awards** — Volume One "Best of Weddings" poll, 2026 results:
- **1st — Best Rehearsal Dinner Venue**
- 2nd — Best Venue for a Wedding Reception
- 3rd — Best Wedding Venue

**Venue facts** (Volume One facility listing + the club's own site): brand-new
3-season pavilion, plus Clubhouse and Hickory House; capacity **200**; full catering
and beverage service; event planning & coordination; guests may bring their own decor.
Events contact: Megan Bechel / John Norby, `eventshhgc@gmail.com`, (715) 878-4543.

**The Bloody Mary.** Volume One: "you can even get their Sunday Bloody Marys to go
(check out the Motherload Bloody. Trust me.)" They were a **top-10 finisher** in the
2024 poll. They did **NOT** win Best Bloody Mary — Big T's Saloon won 2026 and
Milwaukee Burger Company was 2nd. The site says top-10 finisher + the Motherload Bloody,
never a win. Do not let anyone "fix" that into a win claim.

**Form upgrade**: label is now "Type of event" (added Wedding / reception, Rehearsal
dinner, Corporate meeting / executive package), a venue-event checkbox, a "Venue events
seat up to 200" note, and a note routing venue events to `eventshhgc@gmail.com`.
The honest line "In production this would route to the clubhouse's booking system."
stays. mailto subject changed to `Event%20Inquiry`.

**Homepage**: awards strip went 3 → 4 items ("1st Best Rehearsal Dinner Venue ·
Volume One"); the Food & Beverage tile now mentions the bar and the Motherload Bloody
(cooler rule untouched); gallery card + #outings lede mention the 200-guest venue offer.

### Phosphor 2.1.1 has DEAD icon classes
`ph-beer` **renders 0×0** — the class is listed in the stylesheet but the glyph is not
in the loaded font. `ph-beer`, `ph-beer-fat`, `ph-cup-tilt`, `ph-mug-hot`, `ph-carafe`,
`ph-cups`, `ph-glass-cocktail`, `ph-bottle` are all dead in 2.1.1. Working
alternatives confirmed by rendering: `ph-martini`, `ph-wine`, `ph-champagne`,
`ph-coffee`, `ph-cake`, `ph-gift`, `ph-crown`, `ph-medal`, `ph-trophy`,
`ph-buildings`, `ph-house`, `ph-house-line`, `ph-fork-knife`.

**Lesson:** a Phosphor icon that renders 0×0 is invisible but leaves its `<i>` in the
flow, so the text next to it sits misaligned — it looks like a missing element, not a
missing icon. Always measure the icon's rendered width (0 = dead class) rather than
trusting that the class name is valid.

### Award-card hierarchy
1st place gets a brass border colour + 1px brass box-shadow ring + trophy icon; 2nd and
3rd get medal icons. The extra ring is a **box-shadow, not a 2px border** — a thicker
border pushes that card's content down 1px and knocks the "1st" out of line with its
neighbours. All three rank labels align at 483px, titles at 534px. The
"Volume One · Best of Weddings 2026" caption is ONE centred label above the row, not
repeated per card (it read as an unfilled template). The per-card `.venue-award__src`
rule went dead and was removed.

Verified: 9 pages × 2 viewports = 18 rows, all HTTP 200, 0 broken images, 0 overflow,
0 fonts under 12px. 0 contrast failures across 46 painted-pixel measurements.

## Site layout migration (2026-11-10)
Converted to the `site/` standard: site files under `site/`, records at the repo root,
and Cloudflare Pages `root_dir=site` with a **blank build command**.
- Pages project `hickory-hills-gc` | production branch `dev` | deploy `95c995b6`
- Homepage byte-identical before and after the move; the published tree is unchanged.

## UI/UX polish pass (2026-12-19)
Branch `feat/ui-ux-polish-pass` · commits `1fb8097`, `a0fc747`, `8b5daa6`, `d966a7d`, `0882070`, `8b105bb`, `80dd952` · preview `https://68c1505e.hickory-hills-gc.pages.dev`
**Merged to `dev` and live** — `feat/ui-ux-polish-pass` fast-forwarded into `dev`
on 2026-12-19. The canonical `hickory-hills-gc.pages.dev` now serves the polished
site, the vector branding and the Google Maps embed. That branch has since been
deleted locally and on GitHub; `dev` has moved well past `da69e0f` (see
"Branch state" at the top of this file for the current tip).

### QA receipt
Audit: Playwright over all 8 pages × {1280×900 desktop, 393×852 iPhone 15 Pro}.

**Defects found and fixed**
| Defect | Fix |
|---|---|
| Mobile horizontal scroll on `/` (63px) — e-club input could not shrink | `flex: 1 1 12rem` + `min-width: 0`, form wraps |
| Mobile horizontal scroll on `/pages/contact` (145px) — inline `grid-template-columns` beat the media query | inline style removed; `.junior--3` class + `@media (max-width: 900px)` |
| No `<main>` landmark on any of the 8 pages | `<main id="main">` on all 8 |
| 3 stray `<header>`/`<footer>` landmarks in the rates scorecards | converted to `<div>` |
| WCAG AA fail: `/ season` on the featured membership tier | `rgba(245,239,227,0.85)` on the featured tier |
| WCAG AA fail: "Most Popular" badge (brass on brass) | badge → `--c-brass-deep` |
| Type below 12px (facts labels, specials tags, tee yardages, footer headings) | all ≥ 12.48px |
| Touch targets under 44px (menu button 40px, footer links, phone/email links) | ≥ 44px on mobile |
| `#course` anchor landed under the 72px fixed nav | `scroll-padding-top` + `scroll-margin-top` |
| `.reveal` content invisible with JS disabled | `<noscript>` override on all 8 pages |
| Mobile menu focusable while closed | `aria-hidden` + `visibility: hidden`, Escape closes, focus returns to button |
| `../index.html` hrefs 308-redirect on CF Pages | now `../` |
| Gallery captions hover-only, unreachable on touch | shown on `@media (hover: none)` |
| Gallery showed the same bridge photo twice; captioned a scorecard scan as a course map | rebuilt — see below |

**Verification (live preview `e021a4ff`)**
- 8/8 pages HTTP 200, `main#main` present, **0 broken images**, **0 JS page errors**
- **overflowX = 0 on all 16 page/viewport combinations**
- Landmark tree clean on every page: exactly 1 nav, 1 main, 1 footer
- HTML parses with 0 errors / 0 unclosed tags on all 8 files
- Every referenced local asset resolves; `css/style.css` `url()` refs all resolve
- `<img>` `width`/`height` attributes corrected to real intrinsic dimensions (CLS)
- Remaining audit "contrast" flags on hero text are **false positives** from gradient
  backgrounds — real sampled pixel ratios against the photo are 16.2:1 (cream) and
  7.0:1 (brass), both pass AA.

### Gallery rebuild
The club owns exactly **two** distinct photographs. `hero-bridge.jpg`,
`logo-hickory-bg.jpg` and `logo-source-bw.jpg` are pixel-identical (meanAbsDiff 0.19);
`greens.jpg` is a low-res crop of the same scene. The old grid showed that bridge twice
and captioned the scorecard scan as a course map.

Now: 2 photos + 2 info cards (course map, 2026 scorecard). The map and scorecard live
on the rates page where they already were as downloads. Six attempts were made to
extract a clean 18-hole map from the scorecard scan — the map artwork overlaps its own
rules-text column, so every crop left sliced glyphs or the "Cremation Society" ad.
Not shipped rather than shipped mangled.

Unused source images moved to `assets-src/` (outside the published `site/` tree) so they
no longer ship. Published image count: 4.

### Content correctness (2026-12-19, commit `a0fc747`)
Re-verified against the club's live site `golfhickoryhills.com/memberships`.
**Never invent a client-facing fact** (WORKFLOW §2) — these were all live-site checks.

| Found | Fix |
|---|---|
| Membership page showed only 6 tiers — Student ($275, 17 and under) and College & Tech School Student ($525, with ID) missing, though the homepage fineprint linked to them | all 8 club tiers now listed |
| Guest-pass counts self-contradictory — page hero said "two 9-hole guest passes", Family/Couple/Senior Couple cards said "4 guest passes" | every tier now states the club's own wording: "2 guest passes per person (9-hr)" |
| Membership hero lede invented a benefit ("priority entry to member events") that does not exist | replaced with the club's actual inclusions |
| Homepage fineprint named tiers "College Student" / "Junior (≤17)" | renamed to "College & Tech School Student" / "Student (17 and under)" |
| Young Adult ($975) reads as pricier than the featured Adult Single ($950) with no stated reason | it is $975 **because a cart is included** — reason now stated on the card |
| Cart-rental fineprint vague | now states $500 individual / $800 couple, Young Adult the only tier including one |

Event cards showed a `Sample / ···` date block that read as an unfinished TODO
next to real photography. Restyled to a parchment stamp with a brass rule, a
dot-prefixed SAMPLE label and a bordered TBA chip — a designed component
rather than a dev comment. **No date is invented**; the page still says the
entries are samples and to call the clubhouse for the real schedule.

### Live preview verification (final)
`https://68c1505e.hickory-hills-gc.pages.dev` — **16/16 pass**: every page ×
{1280×900, 393×852} returns HTTP 200 with **overflowX = 0**, exactly one
`<main id="main">`, zero broken images, zero JS page errors.

### Photo + contrast pass (2026-12-19, commit `d966a7d`)
Josh reported the gallery photos looked bad and raised contrast concerns.
Both were real.

**Photos.** The gallery lead tile was a crop of `hero-bridge.jpg` — the SAME
photo the hero uses, so the bridge appeared twice on one page. The files also
read as HDR-processed (saturation pushed, shadows crushed, highlights blown —
that was the source JPEG, not our crop), the bridge dominated the frame and
obstructed the green, and two images were being upscaled into their boxes
(split-junior 1.28x, gallery-sunset 1.06x), which is what made them soft.

Now: `gallery-hill` is the bridge hole re-framed on the green and flagstick
with the trestle as a foreground accent; `gallery-sunset` is the golden-hour
frame cropped tight on the flag with the sky out of shot, desaturated in the
sky band only so the turf keeps its colour. All four images are cut to their
exact display aspect (16:9 and 4:5), so nothing upscales.

**Contrast.** The earlier audit used computed styles, which lie over photos
and gradients. Rebuilt it to sample the REAL rendered pixels: hide the glyphs,
screenshot, take the backdrop behind the text, compare. That surfaced **68
real failures**, not the handful computed styles showed:
- hero gold "Chippewa Valley" over the sky: **1.21:1** (needs 3.0 as large text)
- hero stat labels **1.15:1**, stat numerals **2.77:1** (needs 4.5 / 3.0)
- hero ghost button **2.13:1**, hero eyebrow **3.45:1**
- facts label **4.43:1**, league card day label **1.68:1** on mobile
Root cause: the overlay gradient thinned to 0.40 alpha exactly where the
headline sits, so the bright sky showed through. Held the overlay dark
through the middle band, added text shadows to hero type, lifted the gold to
`#E4C489`, gave the ghost button a translucent dark base, darkened the two
label colours.

**Result: 0 pixel-true contrast failures across all 8 pages x {desktop,
mobile}, and 0 upscaled images.**

### Dev preview — the path-prefix trap (2026-12-19)
Josh opened the Tailnet URL and got an unstyled page with broken images.
Cause: `tailscale serve --set-path=/hh` strips the prefix before proxying, so
every RELATIVE url in the html (`css/style.css`, `images/logo.png`) resolves
against the site root and 404s. The html itself still returned 200, which is
why a page-level check looked fine.

Two ways to hit it: `.../hh` (no trailing slash) resolves `css/style.css` to
`/css/style.css` -> 404; `.../hh/` resolves to `/hh/css/style.css` -> 200.
The trailing-slash form works but is a footgun.

**Fixed by serving at the root of a dedicated port:**
`tailscale serve --bg --https=8448 8899`
→ **https://hermes.tyrannosaurus-moth.ts.net:8448**

Verified in a real browser: 8 stylesheets, Inter loaded, 0 broken images,
0 http 4xx, 0 horizontal overflow.

**Lesson recorded in skill `tailnet-dev-server`:** do not use `--set-path`
for a static site; verify assets (not just the html) and assert
`document.styleSheets.length > 0` plus a non-serif body font in a browser.

### Gallery rebuild round 2 (2026-12-19, commits `0882070` + `8b105bb`)
Josh's second mobile screenshot caught three real bugs the first pass missed.

1. **Wrong crop.** `gallery-hill` was cropped y=164..947 of the source -
   ABOVE the footbridge. The tile showed only treeline and sky while the
   caption said "The signature footbridge on the front nine." Generated and
   compared 4 candidate 16:9 crops; re-cropped to the one that holds both the
   green+flagstick and the full bridge with its reflection.
2. **Card text clipped.** `.gallery__card` inherited `aspect-ratio: 4/3` and
   `overflow: hidden` from `.gallery__tile`. On mobile the card box was 132px
   against 271px of needed content, so "Course map & scorecard" lost its
   first word and both cards cut off mid-sentence. Cards now size to content
   (`aspect-ratio: auto`, `overflow: visible`, `min-height`).
3. **Mobile grid mismatch.** The 6-col desktop grid collapsed to 2 cols on
   mobile (361px photo next to 177px cards), and a 16:9 source was being
   cover-cropped into a 4:3 box. Tiles are now 16:9 to match the source
   exactly; mobile stacks every tile full-width.
4. **Caption inconsistency.** The gradient-over-photo caption read solid on
   the dark sunset shot and translucent on the bright daytime shot, so the
   two tiles looked like different components. Replaced with a solid dark
   green bar, identical height/padding, always visible on both.

**Also fixed:** the local dev server 404'd extensionless paths (`/pages/rates`)
that every nav link uses — Cloudflare Pages serves those fine, so this was a
pure local divergence that made the whole nav look broken on the Tailnet
preview. The dev server now resolves extensionless paths the same way Pages
does.

**Verified:** 16/16 pages x viewports (200, stylesheets loaded, 0 broken
images, 0 overflow, 0 clipped cards, 0 JS errors), 0 pixel-true contrast
failures, 0 upscaled images, HTML parses clean on all 8 files.

### Duplicate logo removed (2026-12-19, commit `80dd952`)
Josh flagged the logo appearing twice on first load: once in the nav bar
(correct - the fixed header identity) and again directly below it inside the
hero, stacked on the same photo. Removed the hero copy of the logo image;
kept the location eyebrow ("Eau Claire, Wisconsin / 100 Acres...") as its own
line - the gold rule already lived on the text (`border-left`), so it reads
complete without an image next to it. The footer logo (far below the fold,
standard brand-mark placement) is untouched and correct.

Verified: exactly 1 logo visible above the fold on the homepage, 16/16 pages
x viewports otherwise unaffected (200, 0 overflow, 0 broken images, 0 JS
errors, stylesheets loaded).

### Not done (needs Josh)
- ~~Merge `feat/ui-ux-polish-pass` → `dev` (production deploy)~~ — **done 2026-12-19**, live at
  `https://hickory-hills-gc.pages.dev`
- A 4th distinct daytime course photo would let the gallery carry 3 photos + 1 card
- The gallery sunset tile is atmosphere, not a readable green — the source JPEG's
  ground is genuinely blown out below the horizon; no amount of gamma recovers it.
  Needs a reshoot, not more post-processing.
- The `Course map & scorecard` gallery card links to `pages/rates`, where the
  scorecard download lives. The club only has a JPEG scan of the printed card -
  a real printable PDF would be better.
- Gallery is 2 photos + 2 info cards because the club owns only 2 distinct
  photographs. A 4th daytime shot would let it run 3 photos + 1 card.

## Branding: vector logo + asset set (2026-12-19)
The club's only logo master is a 261x104 JPEG (`images/logo-original-circle.png`).
No higher-resolution original exists (`?format=original` returns 261x104); the
printed scorecard scan has more pixels but they encode scan noise and trace
worse; no stock font matches, so the lettering is custom.

**Route taken:** generated a high-resolution reference with the MiniMax image-edit
endpoint (2560x1024) and vectorised that. Trace fidelity **98.3% IoU** against the
AI source - far better than the ~94% ceiling the 261px master allowed, because the
AI render had genuinely sharp edges rather than needing smoothing.

**Known deviation (Josh-approved):** the shipped mark is the AI's *interpretation*.
It differs from the club's existing artwork - GOLF sits in a different position and
some letter proportions shifted. It will not be identical to embroidered merch or
printed signage. Still worth asking the club for their original vector artwork;
if it surfaces, retrace against it and swap the asset, no markup changes needed.

### Asset set (`site/images/brand/`)
| File | Use |
|---|---|
| `logo.svg` | nav - green ink `#1F3D2B` on cream |
| `logo-cream.svg` | footer - cream ink on `--c-green-deep` |
| `logo-mono.svg` | print / embroidery / single colour |
| `logo-white.svg` | photo overlays |
| `favicon.svg` + `favicon-16/32/48.png` | per-size artwork (16/32 simplified single hill, 48+ full mark) |
| `apple-touch-icon.png`, `icon-192/512.png` | iOS / Android / PWA |
| `og-image.png` | 1200x630 social card |
| `logo.png`, `logo@2x.png`, `logo-cream.png` | raster fallbacks |

Also added `site/site.webmanifest`, `og:image` + `twitter:card` on all 8 pages.

### Why the footer needed its own file
The new SVG is transparent green ink with no plate. The old PNG only read on the
dark green footer because it carried a white oval. A like-for-like swap would have
put green on green - invisible. Footer now uses `logo-cream.svg`.

### QA receipt
Playwright, all 8 pages, desktop 1440x900 + mobile 390x844. 0 HTTP errors, 0 broken
images, both logos load with non-zero natural dimensions. Footer contrast measured
(not eyeballed) - worst case 5.77:1 against a 4.5 requirement, AA pass.

## Map: official Google Maps embed (2026-12-19)
Replaced the OpenStreetMap iframe on `/` and `/pages/contact.html`.

**Bug fixed:** the OSM marker sat at `44.8113,-91.4985` - **7.26 miles (11.69 km)
from the actual course** at `44.7134971,-91.4442214`. Anyone using it for
directions was sent to the wrong part of Eau Claire.

Embed uses their Google Business Profile CID `3090503092320899074` so it resolves to
the verified listing (4.6 stars, 267 reviews) rather than a name search that could
drift. Keyless embed - no API key in markup, no billing exposure. The CSS
`grayscale(0.6)` filter was removed so it renders in Google's own colours.
Verified on `/` and `/pages/contact.html`, desktop + mobile; no 4xx, Google's
attribution not clipped.

The live 4.6-star/267-review GBP listing is useful leverage if GBP management is
ever pitched alongside the site.

## Not done (needs Josh)
- The pre-AI traced-SVG attempt (`logo-traced-pre-ai.svg`) was accidentally
  swept into the published tree by a `git add site/` and would have shipped as
  dead weight. Untracked from the repo and moved to `assets-src/images/`, which
  Pages does not publish (`root_dir=site`). The file is preserved on disk if
  anyone wants to compare it against the shipped mark.
- The club's original vector artwork - one email to whoever printed the scorecard
  and merch would let us retrace against the real mark.
