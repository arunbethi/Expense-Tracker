# Expense Tracker (Android, offline)

A simple personal expense tracker. All data stays on the phone (WebView localStorage inside the app's private storage). No internet permission, no cloud.

- Add / edit / delete expenses (amount in ₹, category, date, note)
- Monthly totals, per-day average, category breakdown, last-6-months chart
- Backup to JSON, export CSV, restore from JSON or CSV
- Custom categories

The UI is `app/src/main/assets/index.html`; the Android shell is `MainActivity.java`.
Every push to `main` builds a signed APK with GitHub Actions and attaches it to a new Release.
