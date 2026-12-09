# koshmos-data

Public data the Koshmos app downloads. **No user data is ever stored or sent here.**

- `prices/mf.json`, `prices/mf-names.json` — empty (`{}`) since 9 Dec 2026: mutual fund NAVs and scheme names are not republished until AMFI approves in writing (`AMFI_DATA=1` turns them back on).
- `prices/eq.json`, `prices/us.json` — empty (`{}`) since 30 Nov 2026: NSE/BSE and US prices are not republished until the exchanges' permissions and a licensed feed are in place (`EXCHANGE_DATA=1` turns them back on).
- `prices/fx.json` — rupees per unit of each currency, from the ECB reference rates: `{ "USD": [85.1, "YYYY-MM-DD"] }`
- `prices/meta.json` — dates, counts and sources of the latest update
- `revoked.json` — random IDs of licence keys that are no longer active (for example after a refund). No names, emails or payment details.

Updated by the "Daily prices" GitHub Action (weekdays ~22:10 IST, and daily ~08:40 IST). Prices are end-of-day, for information only.
