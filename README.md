# PetCare 360 3D Map

A web map for finding nearby veterinary clinics and pet-care places in Pakistan, built with **Python (Flask)** and **MapLibre**.

I'm Hamza Abubaker, an AI and Python student in Lahore, and I'm still learning. I built this project to practise full-stack development: a Flask backend, a database, an admin panel, and an interactive map in the browser.

![Find care map, 2D view](screenshots/01-find-care-2d.png)

![Find care map, 3D view](screenshots/02-find-care-3d.png)

![Place details](screenshots/03-place-detail.png)

*Screenshots use demo place data.*

## Features

- Interactive map with **2D and 3D views** (MapLibre)
- Find nearby vet clinics and pet-care places, with **radius and place-type filters**
- **Area search** by name, handled on the server side with geocoding, caching, and rate limiting
- Place details pages with actions and external booking links
- **Admin panel** to register, edit, and deactivate places, with a map pin picker
- CSRF-protected admin login with a login attempt limiter
- XSS-safe rendering of place data

## Tech stack

- Python, Flask, Flask-SQLAlchemy, Alembic migrations
- SQLite for local development, PostgreSQL supported
- JavaScript, MapLibre GL, HTML, CSS
- MapTiler for map tiles, Nominatim for area-name geocoding

## Tests

- 58 Python tests (pytest)
- 10 JavaScript tests (Node test runner)

```powershell
python -m pytest -q
node --test --test-isolation=none tests_js/*.test.mjs
```

## Run it locally

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Then edit `.env`: set a real random `SECRET_KEY`, a local `DATABASE_URL`, and a MapTiler Cloud development key (`MAPTILER_API_KEY`). Never commit your `.env` file — it is already listed in `.gitignore`.

```powershell
python -m flask --app run db upgrade
python -m flask --app run create-admin --username admin
python -m flask --app run create-place-type --key vet_clinic --label "Vet Clinic"
python -m flask --app run run --debug
```

Open `http://127.0.0.1:5000` for the public map, and `http://127.0.0.1:5000/admin/login` for the admin panel. No clinic or admin account is seeded automatically, so you add the first place yourself.

## Notes

- Area-name search runs on the server only. The default Nominatim adapter restricts requests to Pakistan, caches results, and enforces a shared limit of one provider request per second.
- MapTiler API keys are visible to the browser, so restrict production keys by domain/referrer.
- The `docs/map/` folder has my phase-by-phase build reports (Phases 0–5).

## About me

I'm studying AI and Python at Superior in Lahore and looking for an AI/Python internship (on-site or hybrid in Lahore, or remote). You can find me on LinkedIn: https://www.linkedin.com/in/hamza-arena/
