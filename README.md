# OBE Task Manager

A simple, offline-friendly daily planner. Pure HTML, no build step.

## Put it on GitHub (about 5 minutes)

1. On github.com tap **New repository**. Name it `obe-task-manager`. Public is simplest. (GitHub Pro should also allow Pages from a private repo.)
2. Tap **uploading an existing file** and upload ALL files from this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`. Tap **Commit changes**.
3. Open **Settings > Pages**. Under Source choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. Wait 1 to 2 minutes. Your link will be `https://YOUR-USERNAME.github.io/obe-task-manager/`.
5. Open the link on your phone. In Chrome tap the menu, then **Install app** or **Add to Home screen**.

## Replace the logo

Make two square PNGs of your logo, named exactly `icon-192.png` (192x192) and `icon-512.png` (512x512). Keep important parts in the centre, because phones may crop the corners. Upload them over the old ones in the repo.

## Updating later

Edit `index.html` on GitHub (pencil icon) or in VS Code, commit, and the site updates within minutes. In `sw.js`, change `obe-tm-v1` to `obe-tm-v2` if the phone keeps showing the old version.

## Good to know

- Your ticks and tasks are saved in the browser on each device. They do not sync between phone and computer.
- This copy starts fresh. Ticks from the earlier Claude link do not carry over.
- Clearing browser data erases the saved tasks.

## What the app does

- **Today:** tick off tasks and daily habits (habits show a streak). Add things with an optional time, and repeat them every day or every week.
- **Plan:** a week view. Tap any day to plan it.
- **Review:** weekly and overall progress, plus anything you missed.
- **More:** deadlines with countdowns, dark mode, backup and restore, and erase.
