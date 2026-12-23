# Rock Card Telegram Mini App

A GitHub Pages-ready React/Vite reconstruction based on the supplied Rock Card APK bundle metadata and AirdropScreen.tsx module.

## Run locally
```bash
npm install
npm run dev
```

## Deploy on GitHub Pages
1. Create a public GitHub repository named **rockcard-telegram-miniapp** (or change `base` in `vite.config.js` to match your repository name).
2. Upload/push all files in this project to the repository root.
3. In GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
4. The included workflow builds and publishes the app. After it finishes, your HTTPS URL is:
   `https://YOUR_GITHUB_USERNAME.github.io/rockcard-telegram-miniapp/`

## Connect to Telegram
1. Open `@BotFather` and create/select your bot.
2. Use `/newapp` (or the Mini App configuration flow) and set the HTTPS URL from GitHub Pages.
3. Set the app short name and launch it from the bot's menu button or Mini App link.
4. `Telegram.WebApp` is initialized automatically when opened inside Telegram.

## Important limitations
- The supplied APK is a compiled Expo/Android bundle, not the original editable application source. This project is a web reconstruction, not a byte-for-byte or pixel-perfect conversion of the APK.
- Airdrop state currently uses browser localStorage. It is device/browser-local and can be edited by a user; it is NOT a production reward ledger.
- Telegram user display name is read client-side only. Telegram `initData` is NOT validated by a backend.
- Mining accrual, claim, daily check-in and task rewards are demo-only. Social task completion is not verified. Referral code is share UI only and does not attribute signups.
- Do not advertise points as withdrawable or issue real tokens based on this client-only demo. Before real rewards, add a backend with Telegram initData HMAC validation, server-side balances/ledger, idempotent claims, rate limits, referral attribution, task proof checks and admin controls.

## Project
- `src/main.jsx`: Telegram WebApp shell, dashboard, mining, check-in, tasks and invite screen.
- `src/style.css`: responsive dark/gold Rock Card styling.
