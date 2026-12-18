# Commander Life

A Magic: The Gathering Commander life counter for 1–6 players. It's a static web app with no build step and no server.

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
| `sw.js` | Offline caching for the app, its fonts and commander art |

Your games and playgroup are saved in the browser's local storage on each device.
Commander names, color identities, planeswalker loyalty and art come from the free [Scryfall API](https://scryfall.com/docs/api).
