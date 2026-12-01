# StrelaNigHack2025

Web platform for a dormitory operator: residents check in and pay bills, admins manage rooms and furniture on an interactive map, handle appeals and export reports.

Built at Technostrelka 2025 (Neimark case, dormitory platform). The team took 1st place. A project presentation is in [`Презентация.pdf`](%D0%9F%D1%80%D0%B5%D0%B7%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F.pdf).

## Features

- Registration and login with JWT (access and refresh tokens), Cloudflare Turnstile on the forms.
- Room catalog with seat counts, occupancy and gender restrictions.
- Check-in: a resident fills in a check-in form, an admin assigns or unassigns a room. A check-in can be created together with a bill. The frontend has a token page (`/check/[token]`) and a QR code library.
- Interactive room map and furniture editor on a Konva canvas: add, move and delete furniture.
- Bills and payments: rent bills with start and end dates, subscription periods, payment records, Robokassa payment link.
- Appeals from residents with a category, description and an image, with statuses for the admin.
- Admin panel with tabs for check-ins, rooms, reports and appeals.
- Reports: occupancy, by university, check-ins, export to Excel (XlsxWriter).
- Swagger and ReDoc API documentation (`/swagger/`, `/redoc/`).
- Installable PWA, Chatwoot support widget.

## Tech stack

- Backend: Python 3.11, Django 5.2, Django REST Framework, SimpleJWT, drf-yasg, PostgreSQL, Gunicorn.
- Frontend: Nuxt 3, Vue 3, Pinia, PrimeVue, Tailwind CSS, Konva (vue-konva), `@vite-pwa/nuxt`.
- Infrastructure: Docker, Docker Compose, Nginx, GitHub Actions.

## Architecture

- `backend/` is a Django project with apps `users`, `rooms`, `bills`, `appeal`. API prefixes: `/api/auth/`, `/api/rooms/`, `/api/bills/`, `/api/appeals/`.
- `frontend/` is a Nuxt app with pages `index`, `catalog`, `profile`, `register`, `appeal`, `admin`, `about`, `contacts` and `check/[token]`.
- `docker-compose.yml` runs the published images (`backend`, `frontend`) and a PostgreSQL 15 container. `nginx/conf.d/app.conf` proxies `/` to the frontend (port 3000) and `/api` to the backend (port 8000).
- The workflow `.github/workflows/docker-image.yml` builds both images and pushes them to Docker Hub on every push to `main`.

## Getting started

Backend (needs PostgreSQL; database settings are in `backend/backend/settings.py`; host from `DB_HOST`, password from `POSTGRES_PASSWORD`, Django key from `DJANGO_SECRET_KEY`, Robokassa credentials from `ROBOKASSA_LOGIN` and `ROBOKASSA_TEST_PASSWORD_1`):

```bash
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver        # http://localhost:8000, docs at /swagger/
```

Frontend:

```bash
cd frontend
npm install
npm run dev                       # http://localhost:3000
```

Docker:

```bash
docker compose up -d              # pulls the images from Docker Hub
```

## Project structure

```
backend/     Django project (users, rooms, bills, appeal)
frontend/    Nuxt app (pages, components, stores, plugins)
nginx/       reverse proxy config
docker-compose.yml
```
