# Xgo GPS Link v1.2

## v1.2 changes (13 Dec 2026) — Peak Performance upgrade
- Faster load & smoother feel: backdrop blur removed from cards (kept on the one sticky header only), solid card backgrounds, `content-visibility: auto` so below-fold cards skip painting until scrolled into view
- No layout thrash: the demo pin now drifts with `transform` (compositor-only) instead of `style.left`, and the 4-second demo tick does nothing while the tab is hidden
- Fewer DOM lookups: mode badge, live-panel stats, provider fields and help text are cached once at load instead of `getElementById` on every mode change and tick
- All features intact: 4 providers, Test connection, Demo mode by default, Save setup (local only), consent note, demo log. Demo only — no real GPS, no real vehicle location, nothing tracked. Suggested US$19 if listed.

A GPS device connector, **not a tracker itself**. It is designed to link to any GPS device when set up — it does not track anyone by itself.

## v1.1 changes (13 Dec 2026) — 2027-spec polish
- Cleaner, more professional look: rounder (18px) glassy cards with soft shadows, tighter header with a neat SVG location-pin icon, tabular numbers on latitude / longitude / speed stats
- New on-screen **Demo log · simulated entries only** panel: timestamped local demo entries (provider selected, connection test result, setup saved locally, demo mode on, disconnected), capped at 20, with a Clear button; session-only, not saved or sent anywhere
- 2027-spec polish: 44px touch targets on buttons, inputs and provider rows, visible keyboard focus, responsive phone + desktop layout, no external resources so it still loads fast
- Clearer privacy note in the footer: setup is stored in this browser only; the demo log is session-only
- Honest limits unchanged: demo mode by default, no real GPS, no real vehicle location, no live location invented, Xgo GPS Link does not track anyone by itself — it only shows data from a device you set up yourself, with the driver knowing

## Providers

- **Generic GPS tracker (HTTP/JSON feed)** — enter your tracker's server / API URL and API key.
- **Geotab (API)** — enter your Geotab API server address and API key. You need a Geotab account and a device already fitted to the vehicle. Xgo is not affiliated with Geotab.
- **Phone GPS (browser geolocation)** — uses your phone's GPS through the browser, which asks permission first.
- **Demo mode (simulated device)** — no device needed. Shows 1 simulated vehicle on a demo map so you can try the layout.

## How it works

1. Choose a provider.
2. Enter a Device ID / vehicle name, API URL / server address, API key/token, and update interval.
3. Tap **Test connection** — it checks the settings format and shows a clear result (connected / not connected / demo mode). It does **not** actually call any real GPS service, and it does not invent a live location.
4. Tap **Save setup** — saved locally in this browser only. Nothing is sent to any server except to the URL you entered, when you connect.

When no device is connected, the app runs in Demo mode with 1 simulated vehicle, clearly labelled demo. When a device is connected, the live panel shows latitude / longitude / speed / last update — populated only from your configured feed, never invented. If no data arrives, the fields stay blank ("Waiting for device…").

## Consent

Only track your own vehicle, with the driver knowing about it. Only connect a GPS device you own or have permission to track.

## Privacy

- API keys/tokens are stored locally only (`xgo_gps_link_v1` in localStorage), never sent anywhere except to the URL the user entered.
- No credentials are stored or sent by Xgo. No live location is invented.

## Files

- `index.html` — the whole app (single file, no build step)

## Suggested price / repo

- Suggested: US$19 if listed on Gumroad — unchanged in v1.1.
- Suggested private GitHub repo: `Xgo-GPS-Link`.
