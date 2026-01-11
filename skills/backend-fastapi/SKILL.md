---
name: backend-fastapi
description: Build production-grade Python backends with FastAPI. Covers REST API design, Pydantic validation, async patterns, SQLAlchemy integration, auth (JWT/OAuth2), testing with pytest, OpenAPI docs, deployment, logging, performance, and microservices integration.
license: MIT
---

# FastAPI Backend Development

Use this skill to design and implement enterprise-ready backend services using FastAPI, with clear REST conventions, strong validation, secure auth, reliable error handling, testability, and deployable setups.

## Outcomes

- RESTful endpoints with stable request/response contracts
- Pydantic models for validation and serialization
- Async-safe architecture and database access patterns
- Authentication and authorization (JWT and OAuth2 flows)
- SQLAlchemy-based persistence with migrations readiness
- pytest test suite with fixtures and dependency overrides
- OpenAPI documentation that matches runtime behavior
- Deployment patterns (Docker + ASGI) and operational concerns

## Project Structure (Recommended)

```
app/
  main.py
  core/
    config.py
    logging.py
    security.py
  api/
    deps.py
    v1/
      router.py
      endpoints/
        users.py
        auth.py
  domain/
    models.py
    schemas.py
  db/
    session.py
    base.py
    repositories.py
  services/
    users.py
    auth.py
tests/
  conftest.py
  test_users.py
  test_auth.py
```

## 1) RESTful APIs: Routing and Request Handling

Rules:
- Resource naming: plural nouns (`/api/v1/users`)
- Use proper status codes (200/201/204/400/401/403/404/409/422)
- Keep routers thin; business logic lives in service layer

Example:

```python
from fastapi import APIRouter, Depends, status
from app.domain.schemas import UserCreate, UserRead
from app.services.users import UserService
from app.api.deps import get_user_service

router = APIRouter(prefix="/users", tags=["users"])

@router.post("", response_model=UserRead, status_code=status.HTTP_201_CREATED)
async def create_user(payload: UserCreate, svc: UserService = Depends(get_user_service)):
    return await svc.create_user(payload)
```

## 2) Validation with Pydantic Models

Guidelines:
- Separate input and output schemas
- Use strict types for IDs and enums where applicable
- Validate at boundary and normalize in service layer

```python
from pydantic import BaseModel, EmailStr, Field

class UserCreate(BaseModel):
    email: EmailStr
    full_name: str = Field(min_length=1, max_length=200)
    password: str = Field(min_length=12, max_length=200)

class UserRead(BaseModel):
    id: int
    email: EmailStr
    full_name: str
```

## 3) Asynchronous Processing (Correctness First)

Rules:
- Keep request handlers `async def` when doing IO
- Do not block the event loop with CPU-heavy work; offload to worker queue
- Use async database driver + SQLAlchemy async engine for async stack

## 4) Error Handling and Status Code Responses

Guidelines:
- Raise `HTTPException` for expected domain errors
- Centralize exception handlers for consistent error envelopes
- Always return a trace identifier

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

class DomainError(Exception):
    def __init__(self, code: str, message: str, status_code: int = 400):
        self.code = code
        self.message = message
        self.status_code = status_code

def register_error_handlers(app: FastAPI) -> None:
    @app.exception_handler(DomainError)
    async def domain_error_handler(request: Request, exc: DomainError):
        trace_id = request.headers.get("x-request-id") or ""
        return JSONResponse(
            status_code=exc.status_code,
            content={"traceId": trace_id, "code": exc.code, "message": exc.message},
        )
```

## 5) Database Integration (SQLAlchemy)

Patterns:
- Repository pattern for data access
- Service layer for transactions and business rules
- Explicit session lifecycle via dependency injection

Async session dependency:

```python
from collections.abc import AsyncGenerator
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

engine = create_async_engine("postgresql+asyncpg://user:pass@localhost:5432/app", pool_pre_ping=True)
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)

async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with SessionLocal() as session:
        yield session
```

Repository example:

```python
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from app.domain.models import User

class UserRepository:
    def __init__(self, session: AsyncSession):
        self.session = session

    async def get_by_email(self, email: str) -> User | None:
        result = await self.session.execute(select(User).where(User.email == email))
        return result.scalar_one_or_none()
```

## 6) Authentication and Authorization (JWT/OAuth2)

Principles:
- Authentication identifies the user; authorization checks permissions
- Default-deny on protected routes
- Keep token validation in dependencies

OAuth2 password flow baseline:

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/api/v1/auth/token")

async def get_current_token(token: str = Depends(oauth2_scheme)) -> str:
    if not token:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED)
    return token
```

Authorization dependency pattern:

```python
from fastapi import Depends, HTTPException, status

def require_scope(required: str):
    async def checker(token: str = Depends(get_current_token)) -> None:
        allowed = True
        if not allowed:
            raise HTTPException(status_code=status.HTTP_403_FORBIDDEN)
    return checker
```

## Common Requirements (Use in Every Service)

### Unit Tests (pytest)

FastAPI testing patterns:
- Use `TestClient` for sync routes, `httpx.AsyncClient` for async
- Override dependencies for DB and auth
- Use fixtures for deterministic test state

```python
import pytest
from fastapi.testclient import TestClient
from app.main import app

@pytest.fixture()
def client():
    return TestClient(app)
```

### Logging and Monitoring

Guidelines:
- Use standard `logging` with structured fields (request_id, user_id)
- Log at boundaries (request start/end, domain errors, external calls)
- Export metrics and traces where your platform supports it

### Deployment (Docker + ASGI)

Rules:
- Run with an ASGI server (uvicorn or gunicorn+uvicorn workers)
- Keep config via environment variables
- Separate build and runtime layers

Runtime command examples:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
gunicorn app.main:app -k uvicorn.workers.UvicornWorker -w 2 -b 0.0.0.0:8000
```

### OpenAPI / Swagger Documentation

FastAPI provides OpenAPI automatically. Requirements:
- Ensure schemas are accurate (response_model, status_code)
- Define security schemes so frontend can discover auth requirements
- Version APIs (e.g., `/api/v1`) and keep changelog discipline

### Performance: Caching and Query Optimization

Guidelines:
- Cache read-heavy endpoints with clear invalidation rules
- Avoid N+1 queries; prefer eager loading patterns when needed
- Add indexes based on real query shapes, not guesswork

### Python Standards (PEP 8) and Best Practices

Guidelines:
- Consistent formatting and linting
- Typed function signatures in service boundaries
- Secrets never logged; credentials only via env or secret manager

## Integration Skills

### Connect with Frontend Applications

- Enable CORS for the specific frontend origins
- Keep stable error envelope and consistent pagination contract
- Use OpenAPI as the contract source of truth

### Microservices Architecture

- Split by bounded context, not by technical layers
- Use API gateway conventions for auth propagation and request IDs
- Design for backward-compatible API evolution

### CI/CD Pipelines

Pipeline stages:
- lint/format check
- type checking (if used)
- unit tests
- build Docker image
- publish and deploy with environment promotion

### Monitoring and Alerting

Baseline alerts:
- error rate
- latency percentiles
- saturation (CPU, memory, DB connections)
- queue depth (if using background workers)

