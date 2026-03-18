# Ledger — Personal Finance App

Personal finance tracker with Teller bank sync, AI categorization, and PWA support.

## Setup

### GitHub Pages (hosting the app)

1. Create a new **public** GitHub repo named `ledger` (or any name)
2. Upload all files in this folder to the repo root
3. Go to repo **Settings → Pages → Source → Deploy from branch → main / root**
4. Your app will be live at `https://YOUR_USERNAME.github.io/ledger`

### First-time Teller setup

1. Open the app on your phone or desktop
2. Tap **⊕ Connect Bank** in the sidebar
3. Enter your Teller App ID and Railway backend URL
4. Connect your accounts

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire Ledger app |
| `manifest.json` | PWA config — name, icons, theme |
| `sw.js` | Service worker — offline support |
| `icon-192.png` | App icon (home screen) |
| `icon-512.png` | App icon (splash screen) |
