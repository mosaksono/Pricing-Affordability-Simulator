# New Verticals Pricing & Affordability Simulator

Interactive unit-economics and fee-structure sandbox modeled on marketplace **Pricing & Affordability** tradeoffs (grocery, convenience, and retail delivery). Built to test how changes to service fees, delivery fees, store markups, and subscription discounts move **conversion**, **AOV**, **gross margin**, and **contribution profit**—and to export an executive readout without waiting on an ad-hoc analyst cycle.

> **Disclaimer:** Synthetic parameters and illustrative elasticity curves for portfolio demonstration. Not affiliated with DoorDash, and not derived from proprietary company data.

## What It Demonstrates

- **End-to-end P&L framing:** Connects consumer-facing fee levers to net revenue, fulfillment/Dasher cost, support overhead, and contribution profit per order.
- **Scenario & sensitivity analysis:** Compares baseline vs. proposed fee regimes side by side before committing engineering or promo budget.
- **Executive synthesis:** Generates structured Markdown readouts from current simulator state to accelerate stakeholder alignment.
- **AI-accelerated prototyping:** Built iteratively with LLM-assisted drafting and code generation, then audited manually for sign errors, edge cases, and business plausibility.

## Repository Layout

- `index.html` — Standalone browser simulator (UI, unit-economics engine, charts, Markdown export).
- `docs/methodology.md` — Formulas, segment assumptions, and known model limitations.
- `docs/experiment-design.md` — Market-level/switchback A/B test structure and cannibalization checks.

## Run Locally / Deploy

1. Clone the repo and open `index.html` in any modern browser (or serve via `python3 -m http.server 8080`).
2. To publish on **GitHub Pages**: **Settings → Pages → Build and deployment → Source: GitHub Actions** (using `.github/workflows/pages.yml`), or deploy from the `main` branch root.

## AI Workflow & Verification Log

- **Drafting & UI velocity:** Used AI tooling to scaffold layout, chart bindings, and export formatting in one pass instead of multi-day boilerplate.
- **Manual audit (non-negotiable):** Verified that fee changes propagate through conversion/volume elasticity rather than double-counting revenue, checked zero/negative basket edge cases, and explicitly labeled synthetic inputs so claims stay defensible in interviews.