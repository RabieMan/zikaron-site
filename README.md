# 🕰️ Zikaron by RabieMan Labs

**The Digital Memory of the Druze Villages** — a trilingual archive (עברית · العربية · English) of AI-restored videos showing how the Druze villages of the Carmel, Galilee and Golan looked in the last century.

🌐 **Live:** https://zikaron.rabiemanlabs.com

## ✨ What's on the page
- Video archive from the project's first video to the latest, with title, duration and village on every card
- Map of the Carmel, Galilee and Golan: coastline and lakes from Natural Earth 1:10m, real shaded relief computed in the browser from Terrain Tiles (AWS Open Data, Mapzen/SRTM), drawn fallback if it can't load — tap a village or region to filter
- Filters by region, village and *Heritage & community*; oldest/newest sort (a group chip with no videos is hidden)
- *About the project* button: the project's purpose and a note that it began in April 2025, in the early days of AI video tools
- Videos play in-page via `youtube-nocookie.com`, loaded only on click
- Footer: a short privacy line (no cookies, sign-up or tracking; what loads from YouTube and Terrain Tiles) and a link to the RabieMan Labs accessibility statement

## 🧱 Structure
- `index.html` — the whole site (HTML, CSS, JS and video list in one file)
- `fonts/` — self-hosted Frank Ruhl Libre, Assistant, Noto Naskh Arabic and Noto Sans Arabic (SIL OFL 1.1, licence files alongside), so no visitor request goes to Google Fonts
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png` — site icon (the Druze five-colour star)
- `og.jpg` — 1200×630 share image for social networks (Open Graph / Twitter card)
- `CNAME` — custom domain for GitHub Pages
- `.nojekyll` — serve files as-is

## 🌐 Hosting
GitHub Pages from `main`, behind Cloudflare (proxied since 24 Dec 2026). HSTS and the other security headers come from the Cloudflare rule `security-headers`. Its CSP allows only what the page loads from outside: YouTube thumbnails (`i.ytimg.com`), the player (`youtube-nocookie.com`), Terrain Tiles (`s3.amazonaws.com/elevation-tiles-prod/`) and the relief image built in the browser (`blob:`). A new outside source must be added to that rule first, or the browser blocks it.

## 🛠️ Adding or removing a video
Edit the `D` array in `index.html`: `[id, title, duration, [villages], group, region]`, newest first.

## 📍 Status
🟢 v1.6 — 28 videos; fonts served from the site itself, privacy line and accessibility statement link in the footer.

---
A project of [RabieMan Labs](https://rabiemanlabs.com)
