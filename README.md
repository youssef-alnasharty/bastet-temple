# Bastet Temple | Tell Basta, Egypt

A bilingual digital heritage website that lets visitors compare the temple today with an interactive reconstruction. The reconstruction presents a research interpretation of the archaeological evidence.

[**Live demo · Digital reconstruction**](https://tell-basta-temple.vercel.app/#/digital-reconstruction) · [See the site today](https://tell-basta-temple.vercel.app/#/current-condition) · [Open the tour](https://tell-basta-temple.vercel.app/#/virtual-tour)

[![Arabic reconstruction page showing a model of the temple and its layout](bastet-reconstruction.jpg)](https://tell-basta-temple.vercel.app/#/digital-reconstruction)

## My contribution

As a freelance developer on the team, I built responsive React pages, dashboard views and sign-in forms. I connected account screens to FastAPI and contributed to authentication and user management.

## Try the website

1. Compare the current site with the digital reconstruction. Both pages are public.
2. Switch between Arabic and English. Check the reading direction, navigation order and alignment on a narrow screen.
3. Sign in to open the interactive 3D tour. Move with WASD or the arrow keys, turn with the mouse and press E or click to inspect an item. Escape releases the pointer.
4. Select the guided tour for a narrated route through the temple.

## Features

- Bilingual Arabic/English interface with RTL/LTR support.
- Interactive 3D temple tour with verified visitor hotspots and artifact detail cards.
- React authentication and account-management screens backed by the API.
- FastAPI authentication, sessions, role-based administration, tour access, evaluations, and audit services.
- PostgreSQL persistence with SQLAlchemy models and Alembic migrations.
- Automated frontend/unit, hotspot-validation, and backend API tests.

## Tech Stack

- Frontend: React, Vite, React Router, plain CSS, Phosphor Icons, Axios.
- 3D tour: Matterport Embed SDK and Three.js assets.
- Backend: FastAPI, SQLAlchemy, Alembic, PostgreSQL, Argon2id password hashing.
- Testing: Node test runner, Vite build, pytest, and Playwright configuration.

## Project Structure

```text
src/        React application, pages, components, i18n, and tour data
backend/    FastAPI application, database models, migrations, and tests
public/     Static assets and the Three.js tour bundle
tests/      Frontend unit and validation tests
e2e/        Playwright integration tests
scripts/    Repository validation and audit helpers
docs/       Tour accuracy and implementation documentation
```

## Developer guides

[Technical description in Arabic](TECHNICAL-DESCRIPTION-AR.md) · [Bilingual layout notes](BILINGUAL-RESPONSIVE-CHANGES-AR.md) · [Verification report](ACCEPTANCE-REPORT-AR.md)

## Installation

### Frontend

Requirements: Node.js and pnpm.

```powershell
pnpm install --frozen-lockfile
```

### Backend

Requirements: Python 3.12 and PostgreSQL.

```powershell
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Create local environment files from the checked-in examples. Never commit those local files.

## Environment Variables

The frontend example is [.env.example](.env.example). The backend example is [backend/.env.example](backend/.env.example). They document the required variable names without containing credentials.

Important variables include the backend database and security settings, `VITE_API_BASE_URL`, and the Matterport SDK configuration. Calibration is for development only and should remain disabled in production.

## Running the Frontend

```powershell
pnpm run dev
```

The Vite development server runs on the configured local host and port.

## Running the Backend

From `backend/`, after configuring the local environment and database:

```powershell
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

The API health endpoint is `/api/v1/health`; interactive API documentation is available at `/docs` while the server is running.

## Testing

```powershell
pnpm run test:unit
pnpm run validate:hotspots
pnpm run build
```

Backend tests can be run from `backend/` with an activated virtual environment:

```powershell
pytest -q
```

The combined frontend test/build command is also available as `pnpm test`.

## Deployment

Build the frontend with `pnpm run build` and deploy the generated `dist/` directory using the hosting configuration appropriate for the target environment. Deploy the FastAPI backend separately with PostgreSQL and production environment variables configured outside the repository.
