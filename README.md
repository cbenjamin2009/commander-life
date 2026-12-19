# Commander Life

A Magic: The Gathering Commander life counter for 1–6 players. It's a static web app with no build step and no server.

## Features
- 1–6 players, panels turned to face each seat, 40 life by default
- Commander search from Scryfall that fills in color identity, planeswalker loyalty and art. Partner commanders get split art.
- Commander damage from the attacker's side (Attack button), poison, tax, energy, experience, rad and speed
- Quick effects: each opponent loses X, drain, gain X, everyone loses X
- Monarch and initiative you can drag between players; day and night
- Wheel, touch chooser and dice to pick who goes first
- Turn timer warning, time used by each player, undo, history and a life chart
- End-of-game summary you can share as an image, plus stats by player and by commander
- Your playgroup and each player's saved decks
- Undercity map for the initiative, with prompts when someone takes it and at their upkeep
- Move a game in progress to another device with a QR code or link
- Backup and restore of stats, playgroup and decks as a file
- Night, Day, Phyrexian and Gilded themes, and an "All facing me" mode with bigger buttons

## Put it online (free)

**GitHub Pages**
1. Create a new repository (for example `commander-life`).
2. Upload every file in this folder to the root of the repository.
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, and pick `main` with the `/ (root)` folder.
4. After about a minute, the app is live at `https://<your-username>.github.io/commander-life/`.

**Vercel**
1. Push the folder to a GitHub repository, then import it at vercel.com → *Add New → Project*.
2. Framework preset: **Other**. Leave the build command and output directory empty.
3. Deploy.

## Install it on your phone or tablet
- **iPhone/iPad:** open the site in Safari, tap **Share**, then **Add to Home Screen**. It opens full screen with no browser bars.
- **Android:** open the site in Chrome, tap **⋮**, then **Add to Home screen** (or **Install app**).

Once it has loaded one time, it works offline. Commander search falls back to a built-in list of about 100 popular commanders when you have no signal.

## Files
| File | What it does |
|---|---|
| `index.html` | The whole app: HTML, CSS and JavaScript in one file |
| `manifest.webmanifest`, `icon*.png`, `icon.svg` | Home-screen install and icon |
| `qrcode.js` | QR code generator by Kazuhiko Arase (MIT license), used for moving a game to another device |
| `sw.js` | Offline caching for the app, its fonts and commander art |

Your games and playgroup are saved in the browser's local storage on each device.
Commander names, color identities, planeswalker loyalty and art come from the free [Scryfall API](https://scryfall.com/docs/api).
