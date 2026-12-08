# 🕰️ Zikaron by RabieMan Labs

**The Digital Memory of the Druze Villages** — a trilingual archive (עברית · العربية · English) of AI-restored videos showing how the Druze villages of the Carmel, Galilee and Golan looked in the last century.

🌐 **Live:** https://zikaron.rabiemanlabs.com

## ✨ What's on the page
- Video archive from the project's first video to the latest, with title, duration and village on every card
- Map of the Carmel, Galilee and Golan: coastline and lakes from Natural Earth 1:10m, real shaded relief computed in the browser from Terrain Tiles (AWS Open Data, Mapzen/SRTM), drawn fallback if it can't load — tap a village or region to filter
- Filters by region, village and *Heritage & community*; oldest/newest sort (a group chip with no videos is hidden)
- *About the project* button: the project's purpose, author and a note that it began in April 2025, in the early days of AI video tools
- Videos play in-page via `youtube-nocookie.com`, loaded only on click

## 🧱 Structure
- `index.html` — the whole site (HTML, CSS, JS and video list in one file)
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png` — site icon (the Druze five-colour star)
- `og.jpg` — 1200×630 share image for social networks (Open Graph / Twitter card)
- `CNAME` — custom domain for GitHub Pages
- `.nojekyll` — serve files as-is

## 🛠️ Adding or removing a video
Edit the `D` array in `index.html`: `[id, title, duration, [villages], group, region]`, newest first.

## 📍 Status
🟢 v1.5 — 28 videos (Haifa 1930 removed); shaded-relief map, Wikipedia village coordinates, share image.

---
A project of [RabieMan Labs](https://rabiemanlabs.com)
