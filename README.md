# 🕰️ Zikaron by RabieMan Labs

**The Digital Memory of the Druze Villages** — a trilingual archive (עברית · العربية · English) of AI-restored videos showing how the Druze villages of the Carmel, Galilee and Golan looked in the last century.

🌐 **Live:** https://zikaron.rabiemanlabs.com

## ✨ What's on the page
- Video archive from the project's first video to the latest, with title, duration and village on every card
- Map of the Carmel, Galilee and Golan (coastline and lakes from Natural Earth 1:10m) — tap a village or region to filter
- Filters by region, village, *Heritage & community* and *Beyond the villages*; oldest/newest sort
- *About the project* button: the project's purpose, author and a note that it began in April 2025, in the early days of AI video tools
- Videos play in-page via `youtube-nocookie.com`, loaded only on click

## 🧱 Structure
- `index.html` — the whole site (HTML, CSS, JS and video list in one file)
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png` — site icon (the Druze five-colour star)
- `CNAME` — custom domain for GitHub Pages
- `.nojekyll` — serve files as-is

## 🛠️ Adding or removing a video
Edit the `D` array in `index.html`: `[id, title, duration, [villages], group, region]`, newest first.

## 📍 Status
🟢 v1.3 — 29 videos, site icon, *About the project*.

---
A project of [RabieMan Labs](https://rabiemanlabs.com)
