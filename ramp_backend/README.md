# RAMP Backend (Django + DRF + GeoDjango / PostGIS)

REST API and geospatial backend for **RAMP (Real-Time Accessibility Mapping Platform)** — covering JWT authentication, accessibility profiles, PostGIS venues/access points/facilities, structured verifiable attributes, in-DB evidence images with Pillow thumbnails, experiential reviews, saved-place bookmarks, gamification (tiers, badges, milestones, leaderboard), and a 10-resource admin moderation API.

## Quick start (Docker)

```bash
cp .env.example .env
docker compose up --build
```

Then, in another terminal:

```bash
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py seed_badges
docker compose exec backend python manage.py createsuperuser
```

- API root: `http://localhost:8000/api/`
- Django admin: `http://localhost:8000/admin/`

## Quick start (without Docker)

Requires a local PostgreSQL instance with the PostGIS extension enabled, Redis, and GDAL installed.

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # then edit DB_HOST=localhost, REDIS_URL=redis://localhost:6379/0
python manage.py migrate
python manage.py seed_badges
python manage.py createsuperuser
python manage.py runserver
```

## Key endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/auth/register/` | `POST` | Create account |
| `/api/auth/login/` | `POST` | Get JWT access/refresh tokens |
| `/api/auth/refresh/` | `POST` | Refresh JWT access token |
| `/api/auth/me/` | `GET`, `PATCH` | Current user profile + accessibility profiles |
| `/api/auth/saved-places/` | `GET`, `POST` | List and manage authenticated user's bookmarked places |
| `/api/places/` | `GET`, `POST` | List (filter: `category`, `city`, `near=lat,lng`, `radius=km`, `min_score`, trait filters) / create places |
| `/api/places/nearby/` | `GET` | 50m PostGIS proximity check for duplicate building detection |
| `/api/places/{id}/` | `GET`, `PATCH` | Place detail (nested access points + facilities) |
| `/api/places/{id}/score/` | `GET` | Three-Pillar accessibility score breakdown & recommendations |
| `/api/places/{id}/bookmark/` | `POST`, `DELETE` | Save or remove a place from user bookmarks |
| `/api/places/{place_id}/access-points/` | `GET`, `POST` | Entrances for a place |
| `/api/places/{place_id}/access-points/{id}/attributes/` | `GET`, `POST` | Structured accessibility attributes |
| `/api/places/{place_id}/access-points/{id}/attributes/{id}/verify/` | `POST` | Confirm/dispute/reject a submission |
| `/api/places/{place_id}/facilities/` | `GET`, `POST` | Restrooms, elevators, parking, ramps, etc. |
| `/api/places/{place_id}/facilities/{id}/attributes/{id}/verify/` | `POST` | Confirm/dispute/reject a facility attribute |
| `/api/attribute-definitions/` | `GET` | Lookup for building submission forms |
| `/api/images/` | `GET`, `POST` | Upload/list images (multipart, enforces per-entity cap & required `alt_text`) |
| `/api/images/{id}/file/` | `GET` | Full-resolution binary |
| `/api/images/{id}/thumb/` | `GET` | Thumbnail binary |
| `/api/places/{place_id}/reviews/` | `GET`, `POST` | Place accessibility reviews (filter: `?profile=&tag=`) |
| `/api/places/{place_id}/reviews/stats/` | `GET` | Rating average, star distribution, and frequent topic tags |
| `/api/places/{place_id}/reviews/{id}/helpful/` | `POST` | Vote a review as helpful |
| `/api/badges/`, `/api/badges/my/` | `GET` | Achievement badges & current user progress |
| `/api/badges/milestones/`, `/api/badges/tiers/` | `GET` | Contribution milestones and reward tiers |
| `/api/leaderboard/` | `GET` | Community leaderboard (filter: `?type=reputation\|verifications\|places\|badges`) |
| `/api/admin/stats/`, `/api/admin/*` | `GET`, `POST`, `PATCH`, `DELETE` | Staff-only moderation and configuration APIs |

## Tests

```bash
python manage.py test core
```

## Notes
- Images are stored directly in PostgreSQL (`BinaryField`) — thumbnails are auto-generated on upload via Pillow to keep list/map views fast, and `alt_text` is required for WCAG compliance.
- Attribute submissions start as `pending` and promote to `verified` once confirmations reach `RAMP_CONFIG["VERIFICATION_THRESHOLD"]` (tunable via `SystemConfig` in the Admin Panel) or upon staff/moderator confirmation.
- Server-side verification guards in `core/views.py` prevent users from verifying their own submissions and block duplicate votes per attribute.
