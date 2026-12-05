# Community

A Django + HTMX web app for finding essential community services by zip code —
grocery stores, pharmacies, primary/emergency care, mental-health services,
parks and trails, post offices, banks, public transportation, and more.
Currently covers Washington, DC and Maryland zip codes.

Place data is collected by a scraper ("miner") that queries the Google Places
Text Search API and stores results in the database.

## Stack

- Python 3.10, Django 4.0 (see `Pipfile` / `Pipfile.lock`)
- PostgreSQL (via `psycopg2`)
- Django templates + HTMX for interactive zip-code/category filtering
- `django-phone-field`, `django-cors-headers`

## Apps

- `place/` — models, views, and URLs for searching places by zip code and
  category (health care, mail and shipping, etc.).
- `miner/` — the scraper. Hitting `/miner/` iterates over the built-in list of
  zip codes and every place category, calls the Google Places API, and saves
  matching `Place` rows. This is the data-seeding step.

## Quickstart with Docker

```sh
docker compose up --build
```

- Service name: `web`
- The container runs `python manage.py runserver 0.0.0.0:8080`
- App URL: <http://localhost:8080>

The `web` service expects a `PLACES_API_KEY` environment variable (Google
Places API key) used by the miner.

## Local development

1. Install dependencies:

   ```sh
   pipenv install
   pipenv shell
   ```

2. Configure the database. `my_community/settings.py` currently hardcodes the
   `DATABASES` setting (a remote PostgreSQL instance). For local development,
   edit `my_community/settings.py` to point `DATABASES` at your own
   PostgreSQL server (name/user/password/host/port are set inline; there is no
   env-var indirection for the database).

3. Set the Places API key (required by the miner; read via
   `os.environ['PLACES_API_KEY']`):

   ```sh
   export PLACES_API_KEY=<your key>
   ```

4. Apply migrations and run:

   ```sh
   python manage.py migrate
   python manage.py runserver
   ```

## Seeding data

After migrations, visit `/miner/` (or `curl http://localhost:8080/miner/`) to
scrape and populate places for the configured zip codes. Search results then
appear on the home page by zip code.

> Note: the miner reads the Google API response and stores place photos as
> photo references; keep API usage within your quota.