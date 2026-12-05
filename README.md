# Pokalia Foods — Invoicing & Accounting (Arabic RTL)

Single-page web app (no build step, no framework) + Google Apps Script API + Google Sheets database.

- `index.html` — the whole app (vanilla JS, RTL Arabic, mobile-first). Open it directly for demo mode (passcode 1234, sample data).
- `Code.gs` — Apps Script web app: setup, auth (passcode hash + 180-day session tokens), invoice/stock/payment logic, reports, imports, migration. Paste-ready; `setupAll()` creates every sheet, format and formula.
- `manifest.json`, `sw.js`, `icons/` — installable PWA + offline shell (data mirrored in IndexedDB, writes queued and synced).
- `SETUP-AR.md` — Arabic setup guide (sheet, passcode, deploy, GitHub Pages, imports, ETA export, troubleshooting).

Security model: no secret in the page; the server validates every request and assigns invoice serials; all totals are recomputed server-side.

Out of scope in v1: purchases, expenses, cash/bank ledger, full profit reporting.
