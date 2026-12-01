# RAMP — Real-Time Accessibility Mapping Platform

[![Django](https://img.shields.io/badge/Django-5.0.6-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![DRF](https://img.shields.io/badge/Django%20REST%20Framework-3.15.1-A30000?logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![PostgreSQL + PostGIS](https://img.shields.io/badge/PostGIS-3.4%20%7C%20PostgreSQL%2016-336791?logo=postgresql&logoColor=white)](https://postgis.net/)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5.3-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Leaflet](https://img.shields.io/badge/Leaflet-1.9.4-199900?logo=leaflet&logoColor=white)](https://leafletjs.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![WCAG 2.1 AA](https://img.shields.io/badge/Accessibility-WCAG%202.1%20AA-0F766E)](https://www.w3.org/TR/WCAG21/)

> **Know before you go. Navigate with ease.**
> A full-stack, crowdsourced geospatial platform for cataloging, auditing, peer-verifying, and scoring real-world physical accessibility across urban buildings and public venues.

---

## Why RAMP?

Mainstream navigation apps treat buildings as single points of interest and reduce accessibility to a binary flag (*"wheelchair accessible"* vs. *"not accessible"*). In practice, a venue marked accessible may have a step-free front door but a 6 cm threshold lip inside, a steep ramp (> 1:12), narrow doorways (< 85 cm), or no accessible restroom.

**RAMP** replaces vague binary labels with:
- **Granular physical measurements** (door clearance in cm, ramp slope gradients, step counts, grab bars, tactile paving, elevators, restrooms, and reserved parking)
- **A transparent Three-Pillar Accessibility Score (0–100)** calculated dynamically from entrances, verified attributes, and indoor facilities
- **An anti-tamper peer-verification workflow** that prevents self-endorsement and duplicate voting while rewarding verified audits
- **WCAG 2.1 AA–conscious UX** with high-contrast confidence badges (color + text/icon), mandatory image `alt_text`, keyboard focus rings, and disability profile matching

---

## Key Features & Engineering Highlights

### 1. Geospatial Engine (PostgreSQL 16 + PostGIS 3.4)
- Stores venue and entrance coordinates as `PointField(geography=True, srid=4326)` (WGS 84) with spatial indexing.
- **50-Meter Duplicate Venue Detection (`/api/places/nearby/`)**: Automatically executes geodesic `ST_DWithin` (`distance_lte`) proximity checks when a contributor drops a pin, preventing duplicate building entries.
- **Multi-Trait & Radius Filtering (`/api/places/`)**: Filter venues by proximity (`?near=lat,lng&radius=km`), minimum score (`min_score`), accessible entrances, restrooms, elevators, ramps, peer-verified status, category, city, and sort order.

### 2. Deterministic Three-Pillar Accessibility Scoring (`0–100`)
Each venue's `overall_accessibility_score` is recalculated automatically whenever entrances, facilities, or verification statuses change (`update_place_accessibility_score` in `ramp_backend/core/views.py`):

| Pillar | Weight | Evaluation Criteria |
|---|---:|---|
| **1. Entrance Accessibility** | **35 pts** | `35` for a primary accessible entrance, `25` for any accessible entrance, `5` if logged entrances are inaccessible, `15` baseline if none recorded yet |
| **2. Attribute Verification Confidence** | **50 pts** | Proportional to verified attributes: `(verified / total) × 50 − (disputed_or_rejected / total) × 25` (clamped `≥ 0`) |
| **3. Secondary Facilities** | **15 pts** | `(accessible_facilities / total_facilities) × 15` across restrooms, elevators, parking, ramps, and tactile paths |

Users can inspect every point in the UI via the **Score Breakdown Modal** (`GET /api/places/{id}/score/`), which also surfaces actionable improvement recommendations.

### 3. Anti-Tamper Crowdsourced Peer Verification
- Submitted entrance and facility attributes start as `pending`.
- **Anti-Self-Verification Guard**: Contributors cannot confirm, dispute, or reject their own submissions (`HTTP 400`).
- **Single-Vote Enforcement**: `AttributeVerification` logs every audit action (`confirm`, `dispute`, `reject`) and blocks repeat votes by the same user on the same attribute.
- **Threshold Promotion & Configurability**: Attributes flip to `verified` once confirmations meet `VERIFICATION_THRESHOLD` (tunable at runtime via `SystemConfig` in the Admin Portal) or when audited by staff/moderators.

### 4. Gamification, Badges & Leaderboard
- **Reputation Rewards**: `+5` points to the original submitter and `+2` points to the verifying peer upon confirmation; `+5` points for community reviews.
- **5 Progressive Contributor Tiers**: `Bronze` (*Novice Scout*, 0–49) → `Silver` (*Trusted Pathfinder*, 50–149) → `Gold` (*Accessibility Champion*, 150–349) → `Platinum` (*Master Cartographer*, 350–749) → `Diamond` (*Accessibility Legend*, 750+).
- **Automated Achievement Badges**: Seeded via `seed_badges` across mapping, verification, attributes, photos, and reputation milestones.
- **Live Leaderboard**: Filterable by overall reputation, top verifiers, top mappers, and top achievers.

### 5. Evidence Photos, Reviews & Personal Bookmarks
- **In-Database Evidence Media + Auto-Thumbnails**: Images are stored in PostgreSQL (`BinaryField`) with Pillow-generated thumbnails, per-entity upload limits, and mandatory `alt_text` for screen readers, viewable in a full-screen lightbox.
- **Experiential Reviews**: 1–5 star ratings linked to user accessibility profiles, quick feedback tags, and helpfulness voting (`/api/places/{id}/reviews/`).
- **Saved Places**: Personal bookmarks with custom navigation notes (`/api/auth/saved-places/`).

### 6. 10-Panel Administrative Moderation Portal
Dedicated staff/admin workspace (`/admin` in the React SPA) backed by `/api/admin/*` ViewSets covering:
`Overview Stats` · `Users` · `Venue Owners` · `Places` · `Access Points` · `Place Categories` · `Facility Types` · `Accessibility Profiles` · `Attributes` · `Images` · `System Config`.

---

## System Architecture

```mermaid
flowchart TB
    subgraph Client["Tier 1 — Client Presentation (React 18 + Vite 5 + Leaflet)"]
        UI["Interactive Map & Explorer\n4-Step Add Place Wizard\nPlace Detail & Score Breakdown\nLeaderboard, Profile & 10-Panel Admin"]
        AX["Axios Client + JWT Auth Context"]
    end

    subgraph API["Tier 2 — Application & Security Layer (Django 5 + DRF + SimpleJWT)"]
        AUTH["JWT Auth & RBAC Permissions\n(Visitor, Contributor, Venue Owner, Admin)"]
        GEO["GeoDjango PlaceViewSet & 50m Proximity Guard"]
        SCORE["Three-Pillar Scoring & Peer Verification Engine"]
        GAMI["Gamification, Badges & Leaderboard Engine"]
    end

    subgraph Data["Tier 3 — Persistence & Async Services"]
        PG[("PostgreSQL 16 + PostGIS 3.4\nEPSG:4326 Spatial Tables & Binary Media")]
        CEL["Celery 5.4 + Redis 7\nBackground Task Queue"]
    end

    UI --> AX
    AX -- "REST JSON / Multipart + Bearer JWT" --> AUTH
    AUTH --> GEO
    AUTH --> SCORE
    AUTH --> GAMI
    GEO --> PG
    SCORE --> PG
    GAMI --> PG
    SCORE -.-> CEL
```

<details>
<summary>View Detailed Multi-Tier Architecture Diagram</summary>

![RAMP Multi-Tier System Architecture](ramp_report/figures/ramp_architecture_detailed.png)

</details>

---

## Interface Showcase

| Landing Page & Interactive Community Map | Explore Places & Trait Filtering |
| :---: | :---: |
| ![Home Landing](ramp_report/figures/home_landing.png) | ![Explore Places](ramp_report/figures/explore_places.png) |

| Place Detail, Entrances & Score Badge | 4-Step Add Place Wizard (with 50m Duplicate Check) |
| :---: | :---: |
| ![Place Detail](ramp_report/figures/place_detail.png) | ![Add Place Wizard](ramp_report/figures/add_place_wizard.png) |

| Community Leaderboard & Tiers | 10-Panel Admin Moderation Portal |
| :---: | :---: |
| ![Leaderboard](ramp_report/figures/leaderboard_gamification.png) | ![Admin Overview](ramp_report/figures/admin_overview.png) |

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, Vite 5, React Router v6, Leaflet + React-Leaflet (OpenStreetMap tiles), Axios, jsQR |
| **Backend** | Python 3.12, Django 5.0.6, GeoDjango, Django REST Framework 3.15.1, `djangorestframework-simplejwt`, `drf-nested-routers`, `django-filter`, Pillow |
| **Database & Spatial** | PostgreSQL 16 with PostGIS 3.4 (`EPSG:4326` geography geometry) |
| **Async / Infrastructure** | Celery 5.4, Redis 7, Docker & Docker Compose |

---

## Repository Structure

```text
RAMP/
├── ramp_backend/                 # Django + DRF + GeoDjango REST API
│   ├── config/                   # Settings, URLs, Celery, ASGI/WSGI
│   ├── core/
│   │   ├── models.py             # Spatial models, attributes, verifications, badges, reviews, bookmarks
│   │   ├── views.py              # REST ViewSets, Three-Pillar scoring, peer audit, admin endpoints
│   │   ├── gamification.py       # Tiers, badge evaluation, milestones, leaderboard aggregation
│   │   ├── permissions.py        # Owner, verification, and approved venue owner permissions
│   │   ├── serializers.py        # GeoJSON/coordinate serializers and nested payloads
│   │   ├── tests.py              # Automated API & domain tests
│   │   └── management/commands/  # seed_badges management command
│   ├── Dockerfile
│   ├── docker-compose.yml        # PostGIS + Redis + Django + Celery worker
│   └── requirements.txt
├── ramp_frontend/                # React 18 + Vite + Leaflet SPA
│   ├── src/
│   │   ├── api/                  # Axios clients & JWT refresh interceptors
│   │   ├── components/           # PlacesMap, ScoreBreakdownModal, ImageLightbox, ReviewsSection, NavBar, etc.
│   │   ├── context/              # AuthContext, ToastContext
│   │   ├── pages/                # Home, PlacesList, PlaceDetail, AddPlace, Leaderboard, Profile, Admin
│   │   └── pages/admin/          # 10 Admin management panels
│   └── package.json
└── ramp_report/                  # Academic project report (LaTeX), diagrams & UI screenshots
```

---

## Quick Start

### Option 1: Backend with Docker Compose (Recommended)

```bash
cd ramp_backend
cp .env.example .env
docker compose up --build
```

In a second terminal, initialize the database and seed default achievement badges:

```bash
cd ramp_backend
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py seed_badges
docker compose exec backend python manage.py createsuperuser
```

- **Backend API**: `http://localhost:8000/api/`
- **Django Admin**: `http://localhost:8000/admin/`

### Option 2: Frontend Development Server

```bash
cd ramp_frontend
npm install
npm run dev
```

- **Frontend SPA**: `http://localhost:3000` (Vite proxies `/api` requests to `http://localhost:8000`)

### Option 3: Local Backend (Without Docker)

Requires local **PostgreSQL + PostGIS** and **GDAL** installed:

```bash
cd ramp_backend
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # Update DB_HOST=localhost and REDIS_URL=redis://localhost:6379/0
python manage.py migrate
python manage.py seed_badges
python manage.py createsuperuser
python manage.py runserver
```

---

## Core API Endpoints

| Area | Endpoint | Methods | Purpose |
|---|---|---|---|
| **Auth & Profile** | `/api/auth/register/`, `/api/auth/login/`, `/api/auth/refresh/` | `POST` | Account registration and JWT token pair issuance/refresh |
| | `/api/auth/me/`, `/api/auth/change-password/` | `GET`, `PATCH`, `POST` | User profile, accessibility profiles, password management |
| | `/api/auth/my-places/`, `/api/auth/my-attributes/` | `GET` | User's submitted venues and attribute audits |
| | `/api/auth/saved-places/`, `/api/places/{id}/bookmark/` | `GET`, `POST`, `DELETE` | Personal place bookmarks with notes |
| **Places & Spatial** | `/api/places/` | `GET`, `POST` | List/filter (`near`, `radius`, `min_score`, trait filters) & create places |
| | `/api/places/nearby/` | `GET` | 50m PostGIS proximity check for duplicate prevention |
| | `/api/places/{id}/`, `/api/places/{id}/score/` | `GET`, `PATCH` | Venue details & Three-Pillar accessibility score breakdown |
| **Entrances & Facilities** | `/api/places/{place_id}/access-points/` | `GET`, `POST` | Entrance management per venue |
| | `/api/places/{place_id}/facilities/` | `GET`, `POST` | Indoor/outdoor amenities (restrooms, elevators, parking, ramps) |
| **Attributes & Audits** | `/api/places/{place_id}/access-points/{id}/attributes/` | `GET`, `POST` | Structured accessibility measurements |
| | `/api/.../attributes/{id}/verify/` | `POST` | Peer `confirm` / `dispute` / `reject` action with anti-tamper guards |
| **Media & Reviews** | `/api/images/`, `/api/images/{id}/file/`, `/api/images/{id}/thumb/` | `GET`, `POST` | Multipart photo upload & binary/thumbnail delivery |
| | `/api/places/{place_id}/reviews/`, `.../stats/`, `.../helpful/` | `GET`, `POST` | Experiential reviews, ratings distribution, helpful votes |
| **Gamification** | `/api/badges/`, `/api/badges/my/`, `/api/badges/milestones/`, `/api/badges/tiers/` | `GET` | Achievement badges, contributor milestones, and reward tiers |
| | `/api/leaderboard/` | `GET` | Community rankings (`reputation`, `verifications`, `places`, `badges`) |
| **Admin** | `/api/admin/stats/`, `/api/admin/*` | `GET`, `POST`, `PATCH`, `DELETE` | 10-panel staff moderation & system configuration endpoints |

---

## Testing

The backend test suite (`ramp_backend/core/tests.py`) validates Three-Pillar score breakdown math, spatial/trait filtering, access point and facility attribute verification flows, anti-self-verification enforcement, gamification point/badge awards, reviews with helpful voting, and saved place bookmarks.

```bash
cd ramp_backend
python manage.py test core
```

---

## Contributors

Built as a collaborative MCA project at **TKM College of Engineering** (APJ Abdul Kalam Technological University):

- **Sooryatheerth S** ([@sooryatheerth](https://github.com/sooryatheerth)) — *Geospatial Architect, Core Backend & System Admin Lead* (PostGIS spatial schema, Three-Pillar scoring engine, anti-tamper peer-verification state machine, reviews & bookmarks, 10-panel Admin Moderation Portal, Django test suite, Docker setup)
- **Abel Joseph Benny** — *Frontend Experience & Gamification Lead* (React 18 SPA scaffold, Leaflet GIS integration, multi-trait filtering UI, gamification/badges/leaderboard engine & profile dashboard)

