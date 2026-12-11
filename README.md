# AI & Chip Ticker

A zero-dependency Android PWA that shows a live ticker tape and watchlist for
NVIDIA (NVDA), Anthropic (ANT), Alphabet (GOOG), AMD, Intel (INTC) and Micron (MU),
using TradingView's free embeddable widgets. No API keys, no backend, no build step.

**Live:** https://kiefferdk.github.io/stock-ticker/

## Files
- `index.html` – the app (ticker tape on top, market overview with chart below, reload button)
- `manifest.json` – PWA manifest (standalone, dark `#131722`)
- `sw.js` – minimal service worker (caches the app shell; TradingView traffic always goes to the network)
- `icon.svg`, `icon-192.png`, `icon-512.png` – app icons

## Install on Android
Open the live URL in Chrome, tap ⋮ → **Install app** (or **Add to Home screen**).

## Deploy elsewhere
Copy the files to any static host. To change the symbols, edit the `STOCKS` list in `index.html`.
If you change cached files, bump `CACHE` in `sw.js`.

## Note on Anthropic (NASDAQ:ANT)
The symbol is kept as specified, but Anthropic may not be listed on NASDAQ as `ANT`.
If its row shows no data, the symbol isn't available on TradingView; replace or remove it in `STOCKS`.

## Time zone
Charts and the header clock use Danish time (`Europe/Copenhagen`, the `TZ` constant in `index.html`).
Tapping a stock in the watchlist opens a full chart in the app (`?tvwidgetsymbol=...`); the ‹ button returns to the list.

## Pre-market / after-hours
The **Pre / After hours** tab shows a TradingView Symbol Info card per stock, which shows the
extended-hours price next to the regular-session close. Tapping a stock in the watchlist shows the
same card above its chart. The watchlist table itself only shows regular-session prices.
