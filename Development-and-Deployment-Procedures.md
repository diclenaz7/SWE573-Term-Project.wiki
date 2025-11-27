This document outlines the complete development workflow, environment configuration, and production deployment steps for **The Hive** web application. The project includes a Django backend, a React frontend, and a PostgreSQL database, with deployment targeted at Google Cloud Run.

---

## Local Development

### Backend (Django)

The backend runs inside Docker using docker-compose along with a local PostgreSQL instance.

Start the development environment:

    docker compose up --build

Run Django migrations:

    docker compose run --rm web python manage.py migrate

Create a superuser:

    docker compose run --rm web python manage.py createsuperuser

### Frontend (React)

The frontend is served via the React development server and supports hot reloading.

Start the frontend:

    cd frontend
    npm start

---

## Environment Variables

### Backend Environment Variables (Django)

| Variable       | Description                | Default          |
|----------------|----------------------------|------------------|
| DB_HOST        | PostgreSQL host            | db (local)       |
| DB_PORT        | PostgreSQL port            | 5432             |
| DB_NAME        | Database name              | django_db        |
| DB_USER        | Database username          | django_user      |
| DB_PASSWORD    | Database password          | django_pass      |
| PORT           | Server port (Cloud Run)    | 8080             |
| SECRET_KEY     | Django secret key          | Must be set      |

These environment variables are set in Cloud Run using the --set-env-vars flag during deployment.

### Frontend Environment Variables (React)

Create a `.env` file inside the frontend/ directory:

    REACT_APP_API_URL=http://localhost:8000

For production, replace with your Cloud Run backend URL:

    REACT_APP_API_URL=https://<your-backend-service>.run.app

---

## Code Standards and Contribution Workflow

### Contribution Guidelines

1. Create a feature branch from main.
2. Implement your changes following the project’s code style.
3. Submit a pull request targeting the development branch.
4. Wait for review and merge approval.

### Code Style

Python:
- Follow PEP 8.
- Use descriptive variable names and consistent formatting.
- Keep business logic encapsulated in views, services, or utility modules.

JavaScript / React:
- Follow the repository’s ESLint configuration.
- Prefer functional components and React Hooks.
- Maintain clear folder structure and reusable UI components.

Commit Messages:
- Use imperative verbs, e.g. “Add feature”, “Fix bug”, “Update logic”.

---

## Production Deployment

### Pre-Deployment Checklist

Before deploying to production, ensure the following:

1. SECRET_KEY is changed and loaded from environment variables.
2. DEBUG = False in appsite/settings.py.
3. ALLOWED_HOSTS includes all Cloud Run service domains.
4. Database credentials are stored securely in environment variables.
5. CORS settings are restricted to your production frontend domain.
6. HTTPS is enforced (Cloud Run provides TLS automatically).
7. Strong passwords are used for all database users.
8. Django security middleware features are enabled:
   - SecurityMiddleware
   - X-Content-Type-Options
   - CSRF_COOKIE_SECURE, SESSION_COOKIE_SECURE
   - SECURE_HSTS_SECONDS (optional but recommended)

---

## Docker Configuration

### Backend Production Dockerfile

The backend uses a production-ready Dockerfile that:

- Runs Django with the Gunicorn WSGI server.
- Binds to 0.0.0.0:$PORT as required by Cloud Run.
- Installs dependencies via requirements.txt.
- Supports static file collection if configured.

### Frontend Production Dockerfile

The frontend production image:

- Builds an optimized React bundle using npm run build.
- Serves static files with an Nginx-based server.

---

## Cloud Run Deployment

The backend container is designed for Google Cloud Run:

- Uses the PORT environment variable (default 8080).
- Gunicorn binds to 0.0.0.0:$PORT.
- Requires stateless execution.
- Supports Cloud SQL connections via Unix socket mounting.

### Build and Deploy Commands

Build and publish Docker image:

    gcloud builds submit \
      --tag europe-west1-docker.pkg.dev/dicleshive/django-repo/django-app:latest \
      --region=europe-west1

Deploy to Cloud Run:

    gcloud run deploy django-app \
      --image=europe-west1-docker.pkg.dev/dicleshive/django-repo/django-app:latest \
      --region=europe-west1 \
      --platform=managed \
      --allow-unauthenticated \
      --port=8080 \
      --set-env-vars=DB_HOST=/cloudsql/dicleshive:europe-west1:django-postgres,DB_NAME=django_db,DB_USER=django_user,DB_PASSWORD=strong_password

If using Cloud SQL:

    --add-cloudsql-instances=dicleshive:europe-west1:django-postgres

---

## Summary

This document provides:

- A complete development workflow.
- Environment variable configuration.
- Code standards and PR workflow.
- Production deployment steps.
- Docker production architecture.
- Cloud Run deployment commands and database integration.

The Hive follows a modular, containerized architecture designed for scalable cloud deployment using Django, React, PostgreSQL, and Google Cloud Run.
