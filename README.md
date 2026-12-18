# Dream Birkin Estimator

An independent, unofficial price estimator for a dream luxury handbag. Pick a size, leather, color, hardware and optional special-order touches, then see an estimated boutique retail or resale price in USD or CAD, with a live-updating illustration and a historical price chart.

> **Not affiliated with, endorsed by, or sponsored by Hermès.** Hermès and Birkin are trademarks of their respective owners. Estimates are for fun and planning only, not an offer, appraisal or guarantee.

## Run it

It is a single static file with no dependencies. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## How the estimate works

- **Retail:** 2026 US boutique prices for Togo leather by size, times a leather multiplier.
- **Resale:** retail times a size-based market ratio, with a ±15% range.
- **CAD:** applies a 1.26 ratio to US prices, based on one reported Canadian boutique price. Rough.
- Color tier, hardware and special-order adjustments are illustrative assumptions.
- All pricing data lives in the `DATA` and `HD` objects near the bottom of `index.html`. Prices are a snapshot as of December 2026 and need manual updates.

## Known gaps

- Birkin 40 retail price comes from a single source.
- Canadian price history is a single reseller's reported figures.
- Resale history only covers 2025 and 2026.

## Deploy

Enable GitHub Pages (Settings, Pages, deploy from the `main` branch root) to host it for free.
