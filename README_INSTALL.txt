Investor Hub — Gilt chart fix (v3)

This package fixes the gilt chart embed by switching to TradingView's standard www.tradingview.com widget URL and a 1D interval. It also adds a direct link to TradingView's full UK yield-curve page, which compares yields across maturities, and a link to the UK gilt market list.

To update:
1. Extract this ZIP.
2. Upload/replace all package files in the root of your existing GitHub Pages repository. Keep index.html, manifest.webmanifest, service-worker.js and icons/ together.
3. Wait for GitHub Pages to publish.
4. Close and reopen the installed app, then refresh. The service worker cache is now v3.
5. If the embedded chart still appears blank, use the direct TradingView link on the UK Economy page. Browser privacy extensions or network restrictions can block third-party embeds.

The individual charts show a maturity's yield history. The full yield curve compares different maturities at a point in time. TradingView's UK yield curve page: https://www.tradingview.com/markets/bonds/yield-curve-united-kingdom/
Official Bank of England yield curve data: https://www.bankofengland.co.uk/statistics/yield-curves


## Learning academy and latest news (v4)
- The Learning Centre now contains a 20-lesson progressive curriculum covering investing basics, financial statements, ratios, company analysis, valuation, bonds, gilt yields, macroeconomics, ETFs, dividends, technical analysis, behavioural finance and advanced accounting.
- A new Latest News tab searches GDELT DOC 2.0 for recent coverage across UK economy, interest rates, bonds, shares, company earnings, commodities, geopolitics, funds and crypto.
- News search requires an internet connection. It uses a free public API and no key; it may be rate-limited. Results are cached locally for five minutes to reduce repeat requests. Article links go to original publishers.
- Topic tags are simple keyword labels, not an assessment of whether a story will move prices. The app does not automatically predict market impact or provide trading signals.
- GDELT data attribution: https://www.gdeltproject.org/

The Learning Centre also has a live reading-suggestions panel. It searches recent investing education and explainers online through GDELT, caches suggestions for 30 minutes, and falls back to the built-in lessons when offline.
