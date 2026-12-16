# Pockee Web (PWA)

Installable website version of Pockee — the offline Routinee-style
finance + tasks + habits tracker. Add it to your iPhone home screen
from Safari and it opens full-screen like an app, works offline after
the first load, and stores everything on the phone (localStorage).
No account, no server, no tracking. Couple features are deferred,
same as the native build.

## Files

- `index.html` — the whole app (inline CSS/JS, no external CDNs)
- `manifest.webmanifest` — PWA manifest (name Pockee, standalone,
  theme deep teal `#0B6B57`)
- `sw.js` — service worker; caches the app shell for offline use
- `icon-192.png`, `icon-512.png` — home-screen icons

## Deploy on GitHub Pages (free, ~5 minutes)

1. Create a GitHub account if you don't have one (github.com).
2. Create a new repository, e.g. `pockee-web`. Public is fine —
   the code contains no personal data (your data lives only in your
   phone's browser storage, never in the repo).
3. Upload these 5 files to the repo root (`index.html`,
   `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`).
   Easiest: repo → **Add file → Upload files** → drag them in → Commit.
4. Repo → **Settings → Pages** → Source: **Deploy from a branch** →
   Branch: `main`, folder `/ (root)` → **Save**.
5. Wait ~1 minute, then open the Pages URL shown there, e.g.
   `https://<your-username>.github.io/pockee-web/`.
   HTTPS is required for service workers — GitHub Pages provides it.

Any static HTTPS host works the same way (Netlify, Vercel, Cloudflare
Pages): just publish this folder.

## Add to iPhone home screen

1. Open the site URL in **Safari** on the iPhone (must be Safari —
   Chrome on iOS can't install PWAs to the home screen properly).
2. Tap the **Share** button (square with arrow up).
3. Scroll down → **Add to Home Screen** → **Add**.
4. Pockee now sits on your home screen with its own icon and opens
   full-screen. Open it once while online so the offline cache fills;
   after that it works with no internet.

## Your data

- Stored only in the browser's localStorage on that phone
  (key `pockee-data-v1`), amounts in paise, ₹ Indian formatting,
  payday-anchored monthly cycle.
- First run seeds clearly-labelled generic sample data
  ("Sample: …") — clear it in **Settings → Clear all data**.
- **Backup:** Settings → Export backup downloads a JSON file.
  Keep it somewhere safe; restore by pasting it back in Settings.
  Do this before clearing Safari website data or switching phones —
  deleting the home-screen icon / clearing Safari data can wipe
  localStorage.
- Data does not sync between devices (offline-only by design).

## Updating the app later

Replace `index.html` (and bump the `CACHE` name in `sw.js`, e.g.
`pockee-v2`) in the repo. The phone picks up the new version next
time it opens the app while online; your data is untouched.

## What's included

Home (spent ring, budget/today/avg strip, category rings, latest
activity, My Money sheet), drawer menu, Add Expense (category grid +
full list, date, paid-by, note, Add & Next), History (search, day
groups, delete), Budget (purple header, progress, add budget),
Income (monthly/one-time, pause/delete), My Savings, Lent & Borrowed
(part-payments, settle), Tasks (priority/category), Habits (Mon–Sun
checks, streaks, quick-add), Settings (name, payday, salary,
export/import backup, clear data).

Not in the web version (native-only for now): dark Analytics tabs,
bank accounts, custom categories, filter & sort sheet, quick-setup
budgets, auto-save %, widgets/notifications, couple features.
