# Instamart EV Fleet Charter

A standalone, self-contained HTML dashboard for planning the electrification ramp of Instamart's last-mile fleet. Open `index.html` directly in any modern browser — no build step, no server, no dependencies to install (Chart.js is loaded from a CDN).

## Features

- **Editable fleet assumptions** — target EVs, ramp start/duration/steepness, energy & cost parameters, CO₂ factors. All values autosave to the browser.
- **EV ramp curves** — logistic (S-curve) monthly active-EV projection with adjustable horizon.
- **Peer overlays & milestones** — benchmark against peer fleets (toggleable chips) and plot manual milestones as vertical markers on the ramp chart.
- **Manual checkpoints** — date, title, owner, notes and done-state; reorderable; rendered as markers on the ramp curve.
- **Supply-channel vendor capacity modeling** — per-vendor monthly capacity, lead time and share; combined supply ceiling charted against demand with shortfall detection.
- **Project-impact cards** — electrification %, annual opex saving, incremental capex, payback period, CO₂ avoided, energy switch — all recomputed live.
- **City-level rollout** — per-city phase, target EVs, launch month and status with totals and a distribution chart.
- **Roadmap table** — click-to-cycle quarter/workstream cells (Plan → Pilot → Live).
- **Charts** — ramp, supply-vs-demand and city distribution powered by Chart.js.
- **Autosave / reset** — state persists to `localStorage`; reset-to-defaults, JSON export and import.
- **Responsive layout** — adapts to mobile and print.
- **External source links** — curated reference links open in a new tab.

## Usage

1. Open `index.html` in a browser.
2. Edit any assumption, peer, checkpoint, vendor or city — changes recompute instantly and autosave.
3. Use **Reset to defaults** to restore the original spec, or **Export/Import JSON** to share a snapshot.

## Data

All data is stored locally in your browser under the key `instamart-ev-fleet-charter-v1`. Nothing is sent to a server.
