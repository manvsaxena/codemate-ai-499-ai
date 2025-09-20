# Flask App Deployment Guide

This project is a Flask web app served by Gunicorn in production. The repo includes production-ready files:

- `requirements.txt` — Python dependencies
- `Procfile` — Process type for Heroku or any Procfile-based PaaS
- `runtime.txt` — Python version pin for PaaS providers
- `Dockerfile` — Containerized deployment
- `.dockerignore` — Optimizes Docker build context
- `app.py` — Flask app entrypoint (`app`)
- `templates/index.html`, `static/` — Front-end assets

## Local Development (Debug Server)

```bash
pip install -r requirements.txt
python app.py  # Runs Flask debug server (do not use in production)
```

## Local Production Test (Gunicorn)

```bash
pip install -r requirements.txt
gunicorn app:app --bind 0.0.0.0:8000
```
Open http://localhost:8000

## Docker (Local)

```bash
docker build -t flask-app:latest .
docker run -p 8000:8000 --env-file .env flask-app:latest
```

## Deploy Options

### Heroku (Procfile)
1. Install the Heroku CLI and login:
   ```bash
   heroku login
   ```
2. Create an app and set buildpack:
   ```bash
   heroku create
   heroku buildpacks:set heroku/python
   ```
3. Configure environment variables (mirror your `.env`):
   ```bash
   heroku config:set KEY=VALUE
   ```
4. Deploy:
   ```bash
   git push heroku main
   heroku ps:scale web=1
   heroku open
   ```

### Render (Dockerfile)
1. Push this repo to GitHub.
2. In Render, create New → Web Service → Connect repo.
3. Render auto-detects the `Dockerfile`.
4. Set environment variables from `.env` in the dashboard.
5. Deploy. Render provides `PORT` used by Gunicorn via `CMD`.

### Railway (Dockerfile)
1. Push repo to GitHub.
2. Create New Project → Deploy from GitHub.
3. Railway auto-builds the Dockerfile.
4. Add environment variables in Variables.
5. Deploy. Railway provides the `PORT`.

## Notes
- Never commit `.env`.
- `app.py` exposes the Flask app as `app` for Gunicorn: `gunicorn app:app`.
- For scaling, adjust Gunicorn workers/threads in `Procfile` or `Dockerfile` `CMD`.
