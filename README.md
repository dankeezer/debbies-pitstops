# Debbie's Pit-Stops — NYC ⇄ Youngstown (I-80)

One-page web app: finds baby-friendly stops near your live location while driving I-80,
cross-referenced with weather and the 2026 measles outbreak. No backend, no API keys.

Design doc: `01 - Note Box/2026 Christmas Roadtrip — Nap Pit-Stop App.md`

## Why it must be hosted (not just opened)
Browser **geolocation requires HTTPS**. Opening `index.html` from your disk (`file://`) will block GPS.
Host it (GitHub Pages or Netlify) to get an HTTPS URL. Manual-position mode works anywhere for testing.

## Deploy to GitHub Pages (~2 min)
1. Create a new **public** repo, e.g. `debbies-pitstops`.
2. Upload `index.html` (drag-drop in the GitHub web UI → "commit").
3. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / root → Save.**
4. Wait ~1 min; your URL is `https://<username>.github.io/debbies-pitstops/`.
5. Open it on each phone, allow Location, and pin it to the home screen.

## Even faster: Netlify Drop
Go to https://app.netlify.com/drop and drag this folder in → instant HTTPS URL.

## Before the drive
- Tap through **manual mode** (the `<details>` at the bottom) to preview stops along the route.
- Flip **Westbound** on 12/23, **Eastbound** on 12/27.
- Re-check the **measles hotspot list** (links are in the app's "About the data" section) and
  the curated rest-area **holiday hours**; edit the `STOPS` / `HOTSPOTS` arrays in `index.html` if needed.

## Notes
- Coordinates are approximate (by town/milepost) — good enough for ~15-minute ranking.
- "Also search live map (OSM)" adds real-time nearby POIs via Overpass (can be slow; it's optional).
