---
name: backend-flask
description: Build production-grade Python backends with Flask. Covers routing, Jinja2 templates, app factories and blueprints, Flask-SQLAlchemy integration, REST APIs (Flask-RESTful), sessions and security, pytest testing, OpenAPI docs, WSGI deployment, logging, performance, and microservices integration.
license: MIT
---

# Flask Backend Development

Use this skill to implement maintainable Flask applications with clear structure, safe configuration, modular blueprints, database integration, tested REST endpoints, template rendering, and production-ready WSGI deployment.

## Outcomes

- App factory setup with environment-based configuration
- Blueprint-based modular routing
- Jinja2 templates with safe defaults
- Flask-SQLAlchemy persistence patterns
- REST API layer using a dedicated extension
- Session management and security hardening
- pytest tests with fixtures and isolated app contexts
- API documentation via OpenAPI/Swagger approach
- Production deployment (Docker + WSGI)

## Project Structure (Recommended)

```
app/
  __init__.py
  config.py
  extensions.py
  web/
    routes.py
    templates/
    static/
  api/
    __init__.py
    v1/
      users.py
  models/
    user.py
  services/
    users.py
tests/
  conftest.py
  test_web.py
  test_api_users.py
```

## 1) Flask Routing System

Blueprint routing pattern:

```python
from flask import Blueprint, jsonify

bp = Blueprint("health", __name__, url_prefix="/health")

@bp.get("")
def health():
    return jsonify({"status": "ok"}), 200
```

## 2) Template Rendering with Jinja2

Guidelines:
- Keep templates free of business logic; prepare view models in route layer
- Escape by default; avoid injecting raw HTML
- Use template inheritance for consistent layout

```python
from flask import Blueprint, render_template

bp = Blueprint("web", __name__)

@bp.get("/")
def index():
    return render_template("index.html", title="Home")
```

## 3) Application Factories and Blueprints

Factory pattern with config:

```python
from flask import Flask
from app.extensions import db
from app.web.routes import bp as web_bp
from app.api.v1.users import bp as api_users_bp

def create_app(config_object: str | None = None) -> Flask:
    app = Flask(__name__)
    app.config.from_object(config_object or "app.config.DefaultConfig")

    db.init_app(app)
    app.register_blueprint(web_bp)
    app.register_blueprint(api_users_bp, url_prefix="/api/v1")
    return app
```

## 4) Database Integration with Flask-SQLAlchemy

Extension setup:

```python
from flask_sqlalchemy import SQLAlchemy

db = SQLAlchemy()
```

Model pattern:

```python
from app.extensions import db

class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    email = db.Column(db.String(255), unique=True, nullable=False)
    full_name = db.Column(db.String(200), nullable=False)
```

## 5) REST APIs with Flask-RESTful (or Similar)

Keep API separate from server-rendered routes.

```python
from flask import Blueprint
from flask_restful import Api, Resource

bp = Blueprint("api_users", __name__)
api = Api(bp)

class UsersResource(Resource):
    def get(self):
        return {"items": []}, 200

api.add_resource(UsersResource, "/users")
```

## 6) Session Management and Security Best Practices

Rules:
- Use secure cookies and set `SESSION_COOKIE_SECURE`, `SESSION_COOKIE_HTTPONLY`, `SESSION_COOKIE_SAMESITE`
- CSRF protection for browser forms
- Do not store sensitive data in session
- Validate and sanitize any user-provided inputs

## Common Requirements (Use in Every Service)

### Unit Tests (pytest)

Testing patterns:
- Use app factory and `app.app_context()` for DB-bound tests
- Use test config to isolate DB and secrets
- Use Flask test client for endpoint testing

```python
import pytest
from app import create_app

@pytest.fixture()
def app():
    app = create_app("app.config.TestingConfig")
    yield app

@pytest.fixture()
def client(app):
    return app.test_client()
```

### Logging and Monitoring

Guidelines:
- Standardize log format and include request id where possible
- Separate application logs from access logs in production
- Record slow request traces and DB query latency

### Deployment (Docker + WSGI)

Rules:
- Use WSGI server (gunicorn) for Flask
- Do not use Flask dev server in production

```bash
gunicorn "app:create_app()" -w 2 -b 0.0.0.0:8000
```

### OpenAPI / Swagger Documentation

Options:
- Generate OpenAPI from explicit schemas in your API layer
- Ensure docs include auth requirements, error envelopes, and examples
- Treat OpenAPI as a contract for frontend integration

### Performance: Caching and Query Optimization

Guidelines:
- Cache read-heavy API endpoints with clear invalidation rules
- Use pagination for list endpoints
- Add indexes on filter/sort columns and verify with query plans

### Python Standards (PEP 8) and Best Practices

Guidelines:
- Keep app config centralized and environment-driven
- Separate `models`, `services`, and `routes` for clarity
- Avoid circular imports by using extensions module pattern

## Integration Skills

### Connect with Frontend Applications

- Serve templates for server-rendered pages or provide REST APIs for SPAs
- Ensure CORS and cookie settings match your frontend deployment model
- Keep error responses consistent across endpoints

### Microservices Architecture

- Blueprints map cleanly to service modules; keep boundaries explicit
- Share common auth and tracing conventions across services

### CI/CD Pipelines

Pipeline stages:
- lint/format check
- unit tests
- build Docker image
- deploy with approvals for higher environments

### Monitoring and Alerting

Baseline alerts:
- error rate and slow requests
- DB connection pool saturation
- worker restarts and memory growth

