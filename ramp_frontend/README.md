# RAMP Frontend (React 18 + Vite 5 + Leaflet)

Single-page application for **RAMP (Real-Time Accessibility Mapping Platform)**.

## Implemented Pages & Modules
- **Home (`/`)**: Interactive Leaflet community map with OpenStreetMap tiles, geocoding search, quick accessibility trait badges, and click-to-map flow.
- **Explore Places (`/places`)**: Searchable, filterable directory with multi-trait filter chips (score thresholds, accessible entrance/restroom, elevator, ramp, peer-verified only), list/map view toggle, and bookmarking.
- **Place Detail (`/places/:id`)**: Three-Pillar accessibility score breakdown modal, entrance & facility audits with inline peer confirm/dispute actions, evidence photo upload + full-screen WCAG-accessible lightbox, and experiential community reviews.
- **Add Place Wizard (`/places/new`)**: 4-step guided submission flow (place details + automatic 50m PostGIS duplicate check → main entrance & measurements → facilities → photo with required `alt_text`).
- **Leaderboard (`/leaderboard`)**: Contributor recognition podium, global metrics, and category tabs (`reputation`, `verifications`, `places`, `badges`).
- **Profile (`/profile`)**: User accessibility profiles, earned badges, reward tier progress, saved places, and personal contribution history.
- **Admin Moderation Portal (`/admin`)**: Staff-only 10-panel management suite (`Users`, `Venue Owners`, `Places`, `Access Points`, `Place Categories`, `Facility Types`, `Accessibility Profiles`, `Attributes`, `Images`, and `System Config`).

## Setup

```bash
cd ramp_frontend
npm install
npm run dev
```

Runs on `http://localhost:3000` and proxies `/api` requests to the Django backend at `http://localhost:8000` (see `vite.config.js`). Start the backend first (see [ramp_backend/README.md](../ramp_backend/README.md)).

## Production Build

```bash
npm run build
```

## Accessibility & Design Notes
Palette and typography choices prioritize WCAG 2.1 AA contrast, visible keyboard focus rings, descriptive `alt_text` enforcement on uploaded images, and a recurring confidence badge pattern that pairs color with explicit text/icons rather than relying on color alone.
