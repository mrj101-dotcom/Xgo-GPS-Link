# Xgo GPS Link v100.0

A GPS device connector, **not a tracker itself**. It is designed to link to any GPS device when set up — it does not track anyone by itself.

**Version:** v100.0 (upgraded from v1.2 on 13 Dec 2026; climbed v1.2 → v100.0 the same day, with a real improvement at each milestone, not just a number change. Version numbers are labels; the work below is what actually changed.)

## Honest limits

- **Demo mode by default.** The demo vehicle, route, speed, heading and distance are all simulated and labelled demo.
- **Test connection checks the settings format only.** It does not call any real GPS service and does not invent a live location.
- **No real GPS tracking.** This app does not track real vehicles or people, and it never requests your phone location — the Phone GPS provider is a support check only.
- **No crypto, no shopping.** This is a GPS connector only.
- When a device is connected, the live panel shows latitude / longitude / speed / last update — populated only from your configured feed, never invented. If no data arrives, the fields stay blank ("Waiting for device…").

## What's new in v100.0 — changelog, grouped by milestone

- **v2–v10 — More providers + a real setup check:** providers grew from 4 to 7 — Generic GPS tracker (HTTP/JSON feed), Geotab, **Traccar (self-hosted)**, **Samsara**, **Verizon Connect**, Phone GPS, Demo mode (Xgo is not affiliated with Geotab, Traccar, Samsara or Verizon Connect). New **Setup check** panel validates the settings format on the page: Device ID (required, letters/numbers/spaces/hyphens/underscores, up to 64 characters), API URL (must start with http:// or https:// with a host; http:// passes with an unencrypted warning, https:// passes cleanly), API key (required; unusually short keys warn), and update interval (whole seconds, 5–3600). For Demo and Phone providers the device/URL/key checks show as "Not needed". Validation runs live as you type (debounced 250 ms) and again on every test.
- **v11–v20 — Saved profiles + export/import:** up to **5 named profiles** stored locally only (`xgo_gps_link_v100_profiles`), with Load and Delete per profile and a "profile list is full" guard. **Export setup** downloads a local JSON file with the API key left out entirely; **Import setup** reads a local JSON file, validates provider/device/URL/interval, and ignores any key in the file. An older v1 setup (`xgo_gps_link_v1`) is migrated into Saved profiles on first load, then the old key is removed.
- **v21–v30 — Demo simulator + test history:** the demo vehicle now follows a visible dashed demo route (7 waypoints) instead of drifting sideways, with **Pause/Resume**, a **demo speed slider (10–90 km/h)**, a route progress bar, simulated heading and simulated distance travelled — all labelled demo, none of it a real location. New session-only **Test history** (last 10 tests: time, provider, result) alongside the existing demo log.
- **v31–v40 — Accessibility + phone/desktop alignment:** skip link, `<main>` landmark, providers as a real radiogroup with arrow-key navigation, `aria-live` on the test result and validation list, labelled fields, visible keyboard focus, 44px touch targets, and a 375px layout audit — header wraps with the tagline on its own line, the two-column grid stacks to one column, buttons go full-width, the map drops to 200px, and nothing overflows horizontally on phone or desktop.
- **v41–v50 — Privacy controls:** **Show/Hide key** toggle, the API key never appears in the demo log, test history or any export, and **Clear all local data** is now a two-step tap ("Tap again to confirm clear", arms for 5 seconds) that wipes profiles and the legacy key and returns the app to Demo mode.
- **v51–v60 — Status & diagnostics:** a **Status & diagnostics** panel showing mode, saved profiles (n of 5), last saved, last test, session start time and storage state ("Local only — this browser"), plus a session timer note in the same panel.
- **v61–v70 — Performance, kept from v1.2:** cached DOM nodes, the demo pin moves with `transform` (compositor-only) instead of `style.left`, the demo tick does nothing while the tab is hidden, `content-visibility: auto` on cards, and no external resources so it still loads fast.
- **v71–v80 — Copy & export helpers:** **Copy example JSON** (clipboard with a plain-text fallback) for the expected device-feed format, **Export log** downloads the demo log as a local `.txt` file (v100.0 DEMO header), and a print stylesheet that hides controls and keeps cards intact on paper.
- **v81–v90 — Keyboard & screen-reader polish:** arrow-key provider navigation with focus following the selection, `role="progressbar"` with `aria-valuenow` on the demo route, `aria-pressed` on the demo play/pause and show-key buttons, `aria-invalid` on the interval field, and `prefers-reduced-motion` support.
- **v91–v100 — Final polish:** dark/light **theme toggle** (persisted locally, follows the system theme when nothing is saved), consistent spacing and button alignment across cards, footer version stamp, "opened as v100.0" identity everywhere (title, meta description, badge, footer, `__gpsLink.version`), and the final full test pass (111/111, below).

## Providers

- **Generic GPS tracker (HTTP/JSON feed)** — enter your tracker's server / API URL and API key.
- **Geotab (API)** — enter your Geotab API server address and API key. You need a Geotab account and a device already fitted to the vehicle. Xgo is not affiliated with Geotab.
- **Traccar (self-hosted)** — enter your own Traccar server address and API key. You need a Traccar server you run or have access to, and a device already reporting to it. Xgo is not affiliated with Traccar.
- **Samsara (API)** — enter your Samsara API server address and API key. You need a Samsara account and a device already fitted to the vehicle. Xgo is not affiliated with Samsara.
- **Verizon Connect (API)** — enter your Verizon Connect API server address and API key. You need a Verizon Connect account and a device already fitted to the vehicle. Xgo is not affiliated with Verizon Connect.
- **Phone GPS (browser geolocation)** — support check only. This connector never requests your phone location. To use a phone as a GPS source, use its GPS-sharing app's HTTP feed via the Generic provider instead.
- **Demo mode (simulated device)** — no device needed. Shows 1 simulated vehicle on a demo map so you can try the layout.

## How it works

1. Choose a provider.
2. Enter a Device ID / vehicle name, profile name, API URL / server address, API key/token, and update interval. The setup check flags format problems as you type.
3. Tap **Test connection** — it checks the settings format and shows a clear result (connected / not connected / demo mode / warning). It does **not** actually call any real GPS service, and it does not invent a live location.
4. Tap **Save setup** — saved as a named profile, locally in this browser only. Nothing is sent to any server except to the URL you entered, when you connect.

When no device is connected, the app runs in Demo mode with 1 simulated vehicle, clearly labelled demo. The **What your device feed should return** panel shows the JSON shape a real feed is expected to return (`device`, `latitude`, `longitude`, `speed_kmh`, `timestamp`).

## Consent

Only track your own vehicle, with the driver knowing about it. Only connect a GPS device you own or have permission to track.

## Privacy

- API keys/tokens are stored locally only (`xgo_gps_link_v100_profiles` in localStorage), never sent anywhere except to the URL the user entered. Exports leave the key out; imports ignore any key in the file.
- The demo log and test history are session-only — not saved or sent anywhere.
- No credentials are stored or sent by Xgo. No live location is invented.

## Files

- `index.html` — the whole app (single file, no build step, no external resources), v100.0

## Suggested price / repo

- Suggested: US$19 if listed on Gumroad — unchanged.
- Suggested private GitHub repo: `Xgo-GPS-Link`.

## Testing

- jsdom suite (`/tmp/gpslink-v100-test/test.js`, not in the project folder — run with `NODE_PATH=/tmp/node_modules node test.js`): **111/111 passed, 0 JS errors** — version v100.0 everywhere (title, meta, badge, footer, `__gpsLink.version`), no `fetch`/XHR/WebSocket, no geolocation call, no external resources, consent and honest-limits wording, demo mode by default, 7 providers (Traccar/Samsara/Verizon added, Phone hides URL/key and never requests location), format-only validation (empty/bad URL/bad device/out-of-range interval fail, http warns, short key warns, demo checks n/a), test connection (demo, phone, invalid and valid generic, "No live call was made", "Waiting for device…"), saved profiles (save/load/delete, 5-profile cap with 6th rejected, v100 storage key), export setup (v100 filename, no key value in the file, "key left out"), export demo log (v100.0 DEMO header), demo simulator (pause/resume, waypoint advance, distance, progress bar, speed slider), demo log (add, 20-entry cap, clear), copy example JSON (valid JSON, lat/lng/speed fields), show/hide key, theme toggle (flips and persists), disconnect back to demo, two-step clear-all (arms on first tap, wipes on second), legacy v1 migration (profile created, old key removed), and setup import (applies provider/device/URL, ignores key). `node --check` on the extracted script also passes.
- Not published anywhere — not on GitHub, not on Google Drive, not on Gumroad. Not merged with any other app.

## Earlier versions

- **v1.2 (13 Dec 2026) — Peak Performance upgrade:** faster load & smoother feel (backdrop blur kept on the sticky header only, solid card backgrounds, `content-visibility: auto`), demo pin drifting with `transform` instead of `style.left`, 4-second demo tick doing nothing while the tab is hidden, DOM nodes cached once at load. All features intact: 4 providers, Test connection, Demo mode by default, Save setup (local only), consent note, demo log. Demo only — no real GPS, no real vehicle location, nothing tracked. Suggested US$19 if listed.
- **v1.1 (13 Dec 2026) — 2027-spec polish:** rounder (18px) glassy cards with soft shadows, tighter header with a neat SVG location-pin icon, tabular numbers on latitude / longitude / speed stats; new on-screen **Demo log · simulated entries only** panel (timestamped local demo entries, capped at 20, with a Clear button; session-only, not saved or sent anywhere); 44px touch targets, visible keyboard focus, responsive phone + desktop layout, no external resources; clearer privacy note in the footer. Honest limits unchanged.

---
© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.
