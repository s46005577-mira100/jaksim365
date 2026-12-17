# Jaksim365 — Pi Next Hackathon web app package

A static, single-page habit tracker prepared for the **Pi Next Hackathon** (submission deadline 2027-01-06).
Everything in this folder can be deployed as-is to any static host (GitHub Pages, Vercel, Netlify, etc.).

## Files

| File | Description |
|---|---|
| `index.html` | The complete web app (HTML + CSS + JS in one file, no build step) |
| `app_icon_1024.png` | 1024×1024 app icon (thick tri-color `365` mark on cream) |
| `guide_0.png` … `guide_5.png`, `guide_audio.mp3` | Korean narrated user-guide slides (shown in Korean mode only) |
| `README.md` | This file |

## Hackathon requirements covered

- **English app name & UI**: the app is named **Jaksim365** and opens in English by default
  (all UI text, dates, 10 default habits and 14 fortune messages translated).
  A 🌐 button in the header switches between English and Korean.
- **Pi SDK login**: `<script src="https://sdk.minepi.com/pi-sdk.js"></script>` is loaded in `<head>`.
  Inside the Pi Browser the app calls `Pi.init({ version: "2.0" })` on load and
  `Pi.authenticate(['username'], onIncompletePaymentFound)` when the user taps **π Sign in with Pi**.
  Only the `username` scope is requested — no payments, no wallet access.
  The Pi card under the header shows the connection state (Local mode / Pi Browser / Pi connected / @username).
- **Safe fallback**: in any normal browser the app detects that it is not in the Pi Browser,
  never throws, and runs in local mode with all features available.
- **Privacy policy**: linked in **Manage · Stats → Privacy & data**, in the **Guide** tab,
  and in the page footer →
  https://sites.google.com/view/jaksim365-privacy
- **Local-first data**: all records stay in `localStorage` on the device; backup/restore to a JSON file is built in.

## Deploying & registering as a Pi App

1. Upload this folder to a static HTTPS host; the app entry is `index.html`.
2. In the Pi Browser open `develop.pinet.com` (Pi Developer Portal) and register the app with the hosted URL.
   - For Pi Sandbox testing (`sandbox.minepi.com`), change `Pi.init({ version: "2.0" })` to
     `Pi.init({ version: "2.0", sandbox: true })` (the line has a comment in `index.html`).
3. Open the hosted URL inside the Pi Browser to test **Sign in with Pi**.

## Notes

- The current privacy page was written for the Android app. For this web edition it is worth adding
  a short note that (a) the Pi SDK script is loaded from `sdk.minepi.com`, and
  (b) when signed in via the Pi Browser, only the Pi username is stored locally for display.
- The access token returned by `Pi.authenticate` is not stored by this static version.
  If a backend is added later, verify the token server-side via `GET https://api.minepi.com/v2/me`.
- Pi Browser detection checks `navigator.userAgent` for `PiBrowser` / `Pi Browser`.
