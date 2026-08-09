# Instamart EV Expansion Plan

A standalone, self-contained HTML dashboard for planning the electrification ramp of Instamart's last-mile fleet. Open `EV-expansion-plan.html` directly in any modern browser — no build step, no server, no dependencies to install (Chart.js is loaded from a CDN).

> The repo root also ships an `index.html` that redirects to `EV-expansion-plan.html` so GitHub Pages renders the dashboard at the site root.

## Features

- **Editable fleet assumptions** — target EVs, ramp start/duration/steepness, energy & cost parameters, CO₂ factors. All values autosave to the browser.
- **EV ramp curve** — logistic (S-curve) monthly active-EV projection with adjustable horizon, plotted against Instamart.
- **Editable peer milestones & targets** — each peer carries an editable final EV target plus per-milestone EV counts and dates (25/50/75/100% etc.); milestones are plotted as vertical markers on the ramp chart against Instamart.
- **Manual checkpoints** — date, title, owner, notes and done-state; reorderable; rendered as markers on the ramp curve.
- **Market scenario** — projected EV adoption share of the total fleet over the horizon. The chart shows **EV% only** (single left axis; no total-fleet right axis).
- **Supply-channel vendor capacity modeling** — per-vendor monthly capacity, lead time and share; combined supply ceiling charted against demand with shortfall detection.
- **Initiative strategies with uplift allocation** — each strategy carries an editable uplift allocation (0–100%) across the **"What We Will Do"** categories (charging infra, rider training, OEM supply, policy & permits, fleet financing), with a live total that must sum to 100%.
- **Strategic Projects column (city table)** — a clickable column that reveals the related initiative strategy (expands and highlights it).
- **City-level targets (editable Section 3 tab)** — a dedicated **Targets** tab with current fleet, current EV fleet, EV% now, three milestone targets (M1/M2/M3), final EV target and gap-to-final, with live totals.
- **City-level "What We Will Do"** — a per-city editable text field with a placeholder describing the local plan.
- **Project-impact cards** — electrification %, annual opex saving, incremental capex, payback period, CO₂ avoided, energy switch — all recomputed live.
- **City-level rollout** — per-city phase, target EVs, launch month and status with totals and a distribution chart.
- **Collapsible input sections** — every input-based section/tab is collapsible; state persists.
- **Roadmap table** — click-to-cycle quarter/workstream cells (Plan → Pilot → Live).
- **Charts** — ramp, market scenario, supply-vs-demand and city distribution powered by Chart.js.
- **Autosave / reset** — state persists to `localStorage`; reset-to-defaults, JSON export and import.
- **Responsive layout** — adapts to mobile and print.
- **External source links** — curated reference links open in a new tab.

## Usage

1. Open `EV-expansion-plan.html` in a browser (or `index.html`, which redirects there).
2. Edit any assumption, peer, milestone, checkpoint, vendor, initiative, city or target — changes recompute instantly and autosave.
3. Click any section heading to collapse/expand it; use the city-section tabs to switch between **Rollout** and **Targets**.
4. In the city rollout table, click a **Strategic Projects** pill to reveal the related initiative strategy.
5. Use **Reset to defaults** to restore the original spec, or **Export/Import JSON** to share a snapshot.

## Data

All data is stored locally in your browser under the key `instamart-ev-expansion-plan-v1`. Nothing is sent to a server.

## Files

- `EV-expansion-plan.html` — the dashboard (canonical).
- `index.html` — redirects to the dashboard for GitHub Pages.
- `README.md` — usage and feature docs.
- `.nojekyll` — disable Jekyll processing.
