# CryptoPilot

**Your Crypto. Your Control.**

A mobile-friendly cryptocurrency tracking dashboard focused on CHF.

## Features
- CHF market prices for BTC, XRP, ETH, SUI and HBAR via CoinGecko public API.
- Local portfolio entries with market value and unrealized P/L when an average buy price is supplied.
- Watchlist for the five tracked assets.
- Price alerts checked while the page is open; optional browser notifications.
- Basic market snapshot calculated from tracked 24-hour price changes.
- Links to established crypto and Swiss business news sources.

## Run locally
Open `index.html` in a modern browser. An internet connection is required for market data.

## Publish with GitHub Pages
1. Upload `index.html` and `README.md` to the root of the `cryptopilot` repository.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main**, folder **/(root)**, then save.
5. Wait for GitHub Pages to publish the site; the URL appears in the Pages settings.

## Important limitations
- Market data depends on CoinGecko's public API and its availability/rate limits.
- Portfolio and alerts are stored in the browser's local storage; they do not sync across devices and may be cleared by browser data cleanup.
- Alerts are evaluated only while the app is open and receiving price updates. Background/push alerts are not implemented.
- The market snapshot is a simple descriptive calculation, not AI analysis or a forecast.
- News links open external publishers; live headlines are not embedded.
- This project does not execute trades, connect to wallets, or provide financial advice.
