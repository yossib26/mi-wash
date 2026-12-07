# mi-wash: weather-reactive landing page prototype

Landing page prototype (Hebrew, RTL) for the launch of the **Mijia Front Load Washer Dryer 8kg** in Israel.
Source for product claims: https://www.mi.com/global/product/mijia-front-load-washer-dryer-8-kg/

## Files
- `washer-dryer-weather-landing.html`: single self-contained page (HTML + CSS + JS, no build step).

## Concept
The hero headline, colors, background animation and the order of the benefit cards change with the visitor's local weather.
Modes: `rain`, `sun`, `calm`, `sharav` (dust), `humid`, `wind`, `heat`. Copy per mode lives in the `M` object, and benefits in the `F` object.

## Auto-detection flow (client-side, prototype only)
1. Page loads in `calm` (neutral) mode.
2. IP geolocation: GeoJS (`get.geojs.io`) first, ipapi.co as fallback, Tel Aviv as default.
   - Tested 2026-12-07: GeoJS works. ipapi.co returns a Cloudflare challenge (403), so the fallback needs replacing.
3. Weather: Open-Meteo forecast API (current conditions + 3-day precipitation probability) and Open-Meteo air-quality API (dust).
4. `pick()` maps the data to a mode. First match wins: rain → sharav (dust ≥150) → wind (≥35 km/h) → heat (≥33°) → humid (≥78%) → sun → calm.

## Known issues / next steps
- Claude chat previews and artifacts block external fetch, so test in a real browser or on real hosting.
- Replace the ipapi.co fallback with a working provider.
- Production: do geo + weather server-side (CDN geo headers such as Cloudflare/Vercel, plus a per-city forecast cache refreshed hourly), and render the correct mode on first paint.
- Check Open-Meteo licensing for commercial use (the free tier is non-commercial).
- Placeholders: price (₪X,XXX), logo, dryer capacity. Verify all specs against the Israeli-market spec sheet.
- Add analytics: log the mode shown and conversions per mode.
- Hero product image is hotlinked from Xiaomi's CDN (i02.appmifile.com, transparent 1600x1600 PNG). For production, self-host an approved asset; if the image changes, the drum overlay geometry in the `.machine` CSS (hub centre 797,731, radius 212 in source pixels) must be re-measured.
