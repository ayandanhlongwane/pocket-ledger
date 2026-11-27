# Pocket Ledger

A personal finance tracker that runs entirely in the browser. Your data is saved on your own device, with no server and no account.

## Features
- Track income and expenses with categories, notes and dates
- Upload or photograph receipts and keep them in a receipt vault
- Monthly budget with a progress bar
- Analytics: 7-day spending chart and monthly category breakdown
- Search and filter, edit and delete transactions
- Currencies: USD, ZMW (Zambian kwacha), ZWG, ZAR (symbol only, no conversion)
- Backup and restore by copying and pasting text
- Installable on your phone and works offline

## How your data is stored
- Transactions, currency and budget: `localStorage`
- Receipt photos: `IndexedDB`

Clearing your browser data erases everything, so use **Settings > Create backup** regularly.

## Run locally
Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Put it on GitHub and host it free
```bash
git init
git add .
git commit -m "Pocket Ledger"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/pocket-ledger.git
git push -u origin main
```
Then on GitHub open **Settings > Pages**, set the source to **Deploy from a branch**, choose `main` and `/ (root)`, and save. Your app will be live at `https://YOUR-USERNAME.github.io/pocket-ledger/`. Open that link on your phone and use **Add to Home Screen** to install it.

## Notes
Data is per device and per browser. Opening the app at a different web address starts with an empty ledger, so restore from a backup if you move it.
