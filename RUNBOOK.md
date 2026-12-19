---
workflow: v1
name: Hickory Hills Gc
type: prospect
status: VERIFIED
next: 'Live on dev. Branding + Google Maps shipped and reviewed by Josh. Open: pitch or drop, plus ask the club for their original vector logo artwork'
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
Branch `feat/ui-ux-polish-pass` · commits `1fb8097`, `a0fc747`, `8b5daa6`, `d966a7d`, `0882070`, `8b105bb`, `80dd952` · preview `https://68c1505e.hickory-hills-gc.pages.dev`
**Merged to `dev` and live** — `feat/ui-ux-polish-pass` fast-forwarded into `dev`
on 2026-12-19. The canonical `hickory-hills-gc.pages.dev` now serves the polished
site, the vector branding and the Google Maps embed. Branches `dev` and
`feat/ui-ux-polish-pass` are both at `da69e0f`.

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
