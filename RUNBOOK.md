---
workflow: v1
name: Hickory Hills Gc
type: prospect
status: MOCKED
next: 'Mockup built in site/; no pitch drafted - decide: pitch or drop'
blocker: none
last_touched: '2026-11-10'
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
