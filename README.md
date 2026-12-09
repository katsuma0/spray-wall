# Spray Wall Setter

A phone-first web app for setting climbs on a spray wall. No build step, no server: open `index.html` or host the folder on any static host (GitHub Pages works).

## What it does

- **Hold map** – add a photo of a wall and the app finds the holds (colour difference from the wall surface, done in the browser). Adjust sensitivity, tap to add missed holds, drag, resize or delete wrong ones.
- **Custom routes** – pinch to zoom, tap holds to mark start, hand, foot-only and finish holds. Everything else is dimmed.
- **Eliminations** – for set gym climbs: tap one hold to keep only that colour, then strike individual holds out.
- **Extras** – V or Font grades, tries and send log, star rating, beta notes, random route maker, rest timer, export a route as an image, backup and restore.

Data stays in the browser (IndexedDB) on the device. Use Settings → Save backup file to move it.

## Run locally

```bash
python3 -m http.server 8000
```
