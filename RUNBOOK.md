---
workflow: v1
name: Hickory Hills Gc
type: prospect
status: VERIFIED
next: 'Polish pass shipped to branch feat/ui-ux-polish-pass (preview e021a4ff). Awaiting Josh review, then merge to dev / decide: pitch or drop'
blocker: none
last_touched: '2026-12-19'
repo: /workspace/clients/hickory-hills-gc
deploy: https://hickory-hills-gc.pages.dev
slug: hickory-hills-gc
---
# Hickory Hills Gc — client record
## Context
Mockup site for Hickory Hills Gc. Records live in this repo; the published site lives under `site/`.

## Site layout migration (2026-11-10)
Converted to the `site/` standard: site files under `site/`, records at the repo root,
and Cloudflare Pages `root_dir=site` with a **blank build command**.
- Pages project `hickory-hills-gc` | production branch `dev` | deploy `95c995b6`
- Homepage byte-identical before and after the move; the published tree is unchanged.

## UI/UX polish pass (2026-12-19)
Branch `feat/ui-ux-polish-pass` · commits `1fb8097`, `a0fc747`, `8b5daa6` · preview `https://bf15b358.hickory-hills-gc.pages.dev`
**Not merged to `dev` yet — the canonical `hickory-hills-gc.pages.dev` still serves the pre-polish site.**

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
`https://bf15b358.hickory-hills-gc.pages.dev` — **16/16 pass**: every page ×
{1280×900, 393×852} returns HTTP 200 with **overflowX = 0**, exactly one
`<main id="main">`, zero broken images, zero JS page errors.

### Not done (needs Josh)
- Merge `feat/ui-ux-polish-pass` → `dev` (production deploy) — **awaiting approval**
- A 4th distinct daytime course photo would let the gallery carry 3 photos + 1 card
- The gallery sunset tile is atmosphere, not a readable green — the source JPEG's
  ground is genuinely blown out below the horizon; no amount of gamma recovers it.
  Needs a reshoot, not more post-processing.
- The `Course map & scorecard` gallery card links to `pages/rates`, where the
  scorecard download lives. The club only has a JPEG scan of the printed card -
  a real printable PDF would be better.
- Gallery is 2 photos + 2 info cards because the club owns only 2 distinct
  photographs. A 4th daytime shot would let it run 3 photos + 1 card.
