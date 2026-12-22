# Camfusion Studio V1 — Offline PWA

Single-file WebGL2 analog cinema, film emulation, YIQ VHS, CCD camcorder, CRT phosphor, and 16-bit pixel art camera & darkroom. Zero external CDNs.

## 1. Host on GitHub Pages (Free HTTPS)
1. Create a new public repository on GitHub (for example, `camfusion-studio`).
2. Upload all files inside this folder to the root of the repository:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`
   - `.nojekyll`
3. Open **Settings → Pages → Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main** / **(root)** → **Save**
4. Wait ~1 minute and open `https://<your-username>.github.io/<repo-name>/`.

> Live camera access on iOS and Android browsers requires **HTTPS** — GitHub Pages provides it automatically.

## 2. Install for Offline Use
- **iPhone / iPad (Safari):** Open the GitHub Pages URL → tap **Share** → **Add to Home Screen** → **Add**.
- **Android (Chrome):** Open the URL → tap the **⋮ menu** → **Install app** (or **Add to Home screen**).

Open the app once while online so the Service Worker caches all files. After that, Camfusion Studio launches and works completely **offline**.

## 3. Sharing With Friends
Send them your GitHub Pages link — they can test it straight in their browser or install it to their Home Screen with no app store needed.

## Updating Later
Replace `index.html` on GitHub and bump `CACHE_NAME` in `sw.js` (e.g. `camfusion-studio-v1-2`) so installed phones pull the fresh build automatically.
