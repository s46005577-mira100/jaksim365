# Jaksim365 — Pi Next Hackathon web app package

A static, single-page habit tracker prepared for the **Pi Next Hackathon** (submission deadline 2027-01-06).
Everything in this folder can be deployed as-is to any static host (GitHub Pages, Vercel, Netlify, etc.).

## Files

| File | Description |
|---|---|
| `index.html` | The complete web app (HTML + CSS + JS in one file, no build step) |
| `app_icon_1024.png` | 1024×1024 app icon (thick tri-color `365` mark on cream) |
| `guide_0.png` … `guide_5.png`, `guide_audio.mp3` | Korean narrated user-guide slides (shown in Korean mode only) |
| `pi-app-validation.txt` | Pi App Studio site-validation token (single line, must stay at the site root) |
| `README.md` | This file |

## Hackathon requirements covered

- **English app name & UI**: the app is named **Jaksim365** and opens in English by default
  (all UI text, dates, 10 default habits and 14 fortune messages translated).
  A 🌐 button in the header switches between English and Korean.
- **Pi SDK login + Pi App Studio session**: `<script src="https://sdk.minepi.com/pi-sdk.js"></script>` is loaded in `<head>`.
  Inside the Pi Browser the app fully awaits `Pi.init({ version: "2.0" })` on load, then calls
  `Pi.authenticate(['username'], onIncompletePaymentFound)` when the user taps **π Sign in with Pi**.
  Only the `username` scope is requested — no payments, no wallet access. No sandbox flag is passed;
  the SDK detects the environment itself.
  From the authentication result only `accessToken` is used. It is exchanged at the Pi App Studio backend
  `POST https://backend.appstudio-u7cm9zhmha0ruwv8.piappengine.com/pi/auth/v1/login`
  (`Content-Type: application/json`, body `{ "accessToken": "..." }`), which answers
  `{ sessionToken, user: { uid, username } }`. The identity shown in the app comes only from that response —
  `uid`/`username` from `Pi.authenticate` are ignored.
  The Pi card under the header shows the connection state (Local mode / Pi Browser / Pi connected / @username).
- **Pi App Studio validation file**: `pi-app-validation.txt` at the site root holds the one-line
  `piappstudio-eUNPW4mzYCroGplWdwXY1McycMcvXdo_` token, served at
  `https://s46005577-mira100.github.io/jaksim365/pi-app-validation.txt`.
- **Safe fallback**: in any normal browser the app detects that it is not in the Pi Browser,
  never throws, and runs in local mode with all features available.
- **Privacy policy**: linked in **Manage · Stats → Privacy & data**, in the **Guide** tab,
  and in the page footer →
  https://sites.google.com/view/jaksim365-privacy
- **Local-first data**: all records stay in `localStorage` on the device; backup/restore to a JSON file is built in.

## Deploying & registering as a Pi App

1. Upload this folder to a static HTTPS host; the app entry is `index.html`.
2. In the Pi Browser open `develop.pinet.com` (Pi Developer Portal) or Pi App Studio and register the app
   with the hosted URL `https://s46005577-mira100.github.io/jaksim365/`.
   The validation file must stay reachable at `…/jaksim365/pi-app-validation.txt`.
3. Open the hosted URL inside the Pi Browser to test **Sign in with Pi**.

## Notes

- The current privacy page was written for the Android app. For this web edition it is worth adding
  a short note that (a) the Pi SDK script is loaded from `sdk.minepi.com`, and
  (b) the Pi sign-in token is exchanged with the Pi App Studio backend and nothing about the Pi account
  is written to device storage.
- The `accessToken` from `Pi.authenticate` is never stored; it lives only in the function call that posts it to
  the App Studio login endpoint. The returned `sessionToken` and the App Studio `uid`/`username` are kept in
  JavaScript memory only — never in `localStorage` — so a page reload returns to local mode and the user
  signs in again.
- Pi Browser detection checks `navigator.userAgent` for `PiBrowser` / `Pi Browser`.
