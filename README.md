# Client Performance Lab

Strength, force plate, 1080 Sprint, running and session tracking for coaching clients. One HTML file, no build step.

## Put it online (GitHub Pages)

1. On github.com, create a new repository (for example `client-performance-lab`).
   GitHub Pages is free for **public** repositories. The code has no client data in it; data lives on each device.
2. Upload every file in this folder (drag them onto the repo page → Commit changes).
3. Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → Save.
4. After a minute the site is at `https://<your-username>.github.io/client-performance-lab/`.

## Put it on your phone

- **iPhone:** open the link in Safari → Share → **Add to Home Screen**.
- **Android:** open it in Chrome → ⋮ menu → **Install app** (or Add to Home screen).

It opens full screen with its own icon and works offline.

## Where data is stored

In this version, data is saved **in the browser on that device**. Your phone and laptop don't sync with each other, and clients only see what is on their own phone.

- Move data between devices or from the Claude version: **Settings → Download backup**, then **Restore from backup** on the other device.
- Back up regularly. Clearing Safari/Chrome website data, or iPhone removing data from a home-screen app you haven't opened in weeks, erases it.

Garmin / TrainingPeaks / Strava sync only works in the Claude-hosted version (it uses your Claude connectors). Imported history comes across in backups.

## Updating

Replace `index.html` in the repo with the new version. The app picks it up the next time it's opened online.
