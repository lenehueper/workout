# June Training Plan — installable web app (PWA)

A phone-installable training plan: month calendar, tap a day for the full session, log weight **per set** on strength days (last time's numbers show up next to each exercise), tick off core work, plus a timer, steps + body-weight tracking, and offline support.

Everything saves **on your device** (localStorage). Use **Menu → Back up** now and then to download a JSON copy.

## Files
- `index.html` — the whole app
- `manifest.webmanifest`, `sw.js`, `icon.svg` — make it installable + work offline

## Put it online with git (GitHub Pages — free)
1. Create a new repository on GitHub, e.g. `training-plan`.
2. Upload these 4 files to the repo root (drag-and-drop in the browser, or):
   ```bash
   git init
   git add .
   git commit -m "training plan app"
   git branch -M main
   git remote add origin https://github.com/<your-username>/training-plan.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Source: `main` branch, `/root` → Save**.
4. After a minute your app is live at `https://<your-username>.github.io/training-plan/`.

## Install on your phone
- Open that link in **Chrome (Android)** → ⋮ menu → **Add to Home screen / Install app**.
- On **iPhone (Safari)** → Share → **Add to Home Screen**.
- It opens full-screen like a normal app and works without signal once loaded.

## Notes
- Data lives only in the browser it was logged in. Back up before clearing browser data or switching phones, then **Menu → Restore** from the file.
- To tweak the plan, edit the `PLAN` object near the middle of `index.html`.
