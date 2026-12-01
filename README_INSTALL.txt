# Investor Hub — Windows + Android installable app

## What this is
This is an installable Progressive Web App (PWA). Once hosted on a secure HTTPS address, it can be installed from Microsoft Edge/Chrome on Windows and Chrome on Android. It opens in its own app window and has an app icon. It is not a compiled native `.exe` or `.apk`; this package provides the shared app that both platforms install.

## Included
- Investment dictionary with 100+ plain-English terms
- Investor search shortcuts for company reports, filings, market news, official data, education and Reddit discussions
- Company-analysis worksheet and ratio calculations
- Portfolio tracker for ISAs, Premium Bonds, shares, funds, crypto and other assets
- Market charts via TradingView embeds
- Free cryptocurrency price lookup via CoinGecko's public API (subject to rate limits)
- UK economy page: ONS CPI series fetch attempt, Bank Rate official history link, TradingView 2/5/10/30-year UK gilt market charts, and official Bank of England yield curve downloads
- Historical UK company statements via Selfside's experimental free API preview (demo covers HSBA, BA and RR; other tickers require a free token with a limited lifetime allowance)
- Learning centre, source links, local saving and JSON backup/restore

## Install on both devices (free hosting)
1. Create a free account at https://github.com/ if you do not already have one.
2. Create a new public repository, for example `investor-hub`.
3. Upload all files and folders in this package to the repository root (keep `index.html`, `manifest.webmanifest`, `service-worker.js`, and `icons/` together).
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. It will provide an HTTPS address.
7. On Windows, open that address in Microsoft Edge, select the three-dot menu, then **Apps → Install this site as an app**. You can pin it to Start or the taskbar.
8. On Android, open the same HTTPS address in Chrome, open the menu and choose **Install app** or **Add to Home screen**.

## Data and privacy notes
- Your company research and portfolio entries are stored in the browser's local storage on each device. They do not automatically synchronise between Windows and Android. Use **Export backup** on one device and **Import backup** on the other.
- TradingView charts are embedded from TradingView. Real-time availability and delays depend on the exchange and its data agreements.
- The ONS Beta API is open and requires no API key, but it is beta and may change. The app's CPI fetch may fail if ONS changes dataset versions/dimensions; in that case use the linked official ONS dataset.
- The Bank of England states its fitted UK yield curves are not available through an API. The app therefore provides TradingView market charts and a link to the official downloadable yield-curve data; do not treat the chart as the Bank's official fitted curve.
- Selfside's V0 company-statements API is an experimental preview, not a production service. Its documentation states the demo token covers HSBA, BA and RR, and free tokens for other companies have a 100-statement-query lifetime allowance.
- CoinGecko prices are retrieved from its public API. Free service limits and outages can apply.
- The app does not connect to your bank, broker or ISA, does not place trades, and does not provide personalised buy/sell recommendations.
- Do not enter passwords, account numbers or other sensitive information.
- This is a starter build. Always verify financial data against company filings and official sources.

## Local preview
You can open `index.html` directly for a basic preview, but installation and offline caching require HTTPS hosting or localhost.
