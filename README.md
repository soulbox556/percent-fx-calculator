# Percent & FX Calculator

A fast, zero-dependency, offline-ready **Percentage, Shopping Discount & Live Currency Converter** built as an installable Progressive Web App (PWA).

**Live App:** https://soulbox556.github.io/percent-fx-calculator/

## Features

- **Shopping Discount Calculator**
  - Enter original price & discount percentage (with one-tap chips from `5%` to `70%`)
  - Exact **discount amount (savings)** and **final price**
  - Stacked / extra discounts (`20% + extra 10% off`, properly compounded)
  - Optional **Tax / VAT %** and **Quantity** stepper
  - Instant **EUR / USD / TRY / GBP** equivalent right inside the result card
- **All Percentage Modes**
  - `X% of Y`
  - `X is what % of Y`
  - `% Change` (increase / decrease)
  - `Add / Subtract %`
  - `Reverse Discount` (find original price before sale)
  - `Markup & Profit Margin`
  - Step-by-step plain-English formula breakdown and quick reference table
- **Live & Offline Currency Converter (`Currency FX`)**
  - 35 world & regional currencies (`EUR`, `USD`, `TRY`, `GBP`, `CHF`, `ALL`, `RSD`, `MKD`, `BAM`, and more)
  - Quick `→ EUR`, `→ USD`, `→ TRY`, `→ GBP` conversion pills
  - Optional discount % before converting & manual rate override
  - Fetches live rates from free CORS-enabled APIs (`open.er-api.com`, `frankfurter.dev`, `frankfurter.app`)
  - Saves fetched rates + last updated timestamp to `localStorage`, automatically falling back to the last saved rates (or the embedded December 2026 ECB reference snapshot) when offline
- **Installable PWA & Shopping Log**
  - Works completely offline via Service Worker after first visit
  - Save calculations to local history with running EUR spend & savings totals
  - Accepts both dot (`.`) and comma (`,`) decimals (e.g. `19.99` or `19,99`)
  - Auto, Light & Dark theme toggle

## Exchange Rate Sources

- Primary live feed: [ExchangeRate-API](https://www.exchangerate-api.com) (`open.er-api.com`)
- Fallback live feed: [Frankfurter (ECB reference rates)](https://frankfurter.dev)
- Embedded offline fallback snapshot: December 2026 ECB / NBS / CBUAE / Wise reference rates

## Local Usage

Simply open `index.html` in any modern browser, or visit the live GitHub Pages link above and choose **Add to Home Screen** on mobile.
