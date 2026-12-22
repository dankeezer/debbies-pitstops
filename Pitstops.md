# Pitstops

A one-page web app that finds **baby-friendly places to stop near your live location**, on the way to a destination you type in — cross-referenced with live weather and a measles-outbreak overlay. No backend, no build step.

## How it works
- **Destination (optional):** type any city/address/place → the app only shows stops that keep you moving toward it (no backtracking). No destination → nearest options all around you.
- **Stops:** live from **Google Places (New)** with "open now," searched around your current GPS location.
- **Weather:** live from Open-Meteo (no key). Cold/snow/rain down-ranks uncovered outdoor spots.
- **Measles overlay:** inside flagged hotspot zones it down-ranks fully-enclosed/crowded stops and prefers quick restroom/outdoor options.

## Google key (entered in-app, never stored in this repo)
The app needs a Google Maps key for Places. Enter it once per device in the **key field** (saved in `localStorage`), or share a one-time `…/pitstops/?key=YOUR_KEY` link.

Create the key: Google Cloud → enable **Places API (New)** + **Maps JavaScript API** → create an API key → restrict it to your site's referrer + those two APIs. Free trial won't charge your card.

## Deploy (static host, HTTPS required for geolocation)
- **GitHub Pages:** upload `index.html` → Settings → Pages → Deploy from a branch (`main` / root).
- **Netlify Drop:** drag the folder onto https://app.netlify.com/drop for instant HTTPS.

Geolocation needs HTTPS, so host it (don't open the file directly). Use **Set position manually** to test/plan from anywhere.
