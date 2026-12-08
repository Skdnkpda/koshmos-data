# koshmos-data

Public data the Koshmos app downloads. **No user data is ever stored or sent here.**

- `prices/mf.json` — mutual fund NAVs by ISIN, from AMFI: `{ "ISIN": [nav, "YYYY-MM-DD"] }`
- `prices/mf-names.json` — mutual fund scheme names by ISIN, from the same AMFI file: `{ "ISIN": "Scheme name" }` (rewritten only when names change); lets the app suggest a fund's code from its name
- `prices/mf-meta.json` — fund details for the website's fund pages (the app does not read it): `{ cats: ["Open Ended|Equity Scheme - Flexi Cap Fund", …], amcs: ["PPFAS Mutual Fund", …], f: { "ISIN": [schemeCode, catIndex, amcIndex, "Scheme", "Plan", "Option"] } }` (rewritten only when it changes)
- `prices/eq.json`, `prices/us.json` — empty (`{}`) since 30 Nov 2026: NSE/BSE and US prices are not republished until the exchanges' permissions and a licensed feed are in place (`EXCHANGE_DATA=1` turns them back on).
- `prices/us.json` — US stock/ETF closing prices in USD by ticker (all US-listed stocks and ETFs), from the Nasdaq screener, taken after the US close: `{ "AAPL": [close, "YYYY-MM-DD"] }`
- `prices/fx.json` — rupees per unit of each currency, from the ECB reference rates: `{ "USD": [85.1, "YYYY-MM-DD"] }`
- `prices/meta.json` — dates, counts and sources of the latest update
- `revoked.json` — random IDs of licence keys that are no longer active (for example after a refund). No names, emails or payment details.

Updated by the "Daily prices" GitHub Action (weekdays ~22:10 IST, and daily ~08:40 IST). Prices are end-of-day, for information only.
