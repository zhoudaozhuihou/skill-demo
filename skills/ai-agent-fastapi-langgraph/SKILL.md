---
name: ai-agent-fastapi-langgraph
description: Build an enterprise-grade AI Agent skill platform using FastAPI + LangChain + LangGraph. Includes skill registry (dynamic add/remove), concurrent execution engine, state tracking, logging, retries, OpenAPI, tests, and Docker/Kubernetes deployment guidance.
license: MIT
---

# AI Agent Skill Platform (FastAPI + LangChain + LangGraph)

Use this skill to build a platform-style “skill module” that exposes a REST API and executes skills orchestrated by LangGraph, powered by LangChain models/tools. The design prioritizes reliability, observability, concurrency, and enterprise deployment readiness.

## Target Capabilities

- Skill registry: dynamic add/remove skills with metadata
- Skill execution engine: concurrent processing of many requests
- Skill state management: track progress and results
- Standard APIs:
  - `POST /api/skills/execute`
  - `GET /api/skills/list`
  - `GET /api/skills/{skill_id}/info`
- Unit and integration tests
- Execution logging, error handling, and retry
- OpenAPI documentation completeness
- Docker + Kubernetes deployment and horizontal scaling

## Architecture (Recommended)

```
app/
  main.py
  api/
    routes/
      skills.py
  core/
    config.py
    logging.py
    errors.py
  skills/
    registry.py
    metadata.py
    builtins/
      echo.py
  execution/
    engine.py
    state.py
    retries.py
    limits.py
  graph/
    graphs.py
    nodes.py
  llm/
    models.py
    tools.py
tests/
  unit/
  integration/
Dockerfile
k8s/
  deployment.yaml
  service.yaml
  hpa.yaml
```

Boundary rules:
- API layer: request validation, response shaping, auth, correlation ids
- Engine layer: concurrency controls, lifecycle, timeouts, retries
- Graph layer: LangGraph definition for orchestration and state transitions
- Skill layer: isolated, pluggable skill implementations + metadata

## 1) Skill Model and Metadata

Define a stable metadata model. Use it for discovery and compatibility checks.

Example metadata schema:

```python
from pydantic import BaseModel, Field
from typing import Any, Literal

class SkillMetadata(BaseModel):
    id: str = Field(min_length=1, max_length=200)
    name: str = Field(min_length=1, max_length=200)
    version: str = Field(min_length=1, max_length=50)
    description: str = Field(min_length=1, max_length=2000)
    input_schema: dict[str, Any]
    output_schema: dict[str, Any]
    tags: list[str] = Field(default_factory=list)
    kind: Literal["langgraph"] = "langgraph"
```

## 2) Skill Registry (Dynamic Register/Remove)

Implement registry with a clean interface. Start with in-memory registry; add persistence later (PostgreSQL/Redis).

Registry interface example:

```python
from typing import Protocol

class Skill(Protocol):
    def metadata(self) -> SkillMetadata: ...
    async def run(self, payload: dict) -> dict: ...

class SkillRegistry:
    def __init__(self):
        self._skills: dict[str, Skill] = {}

    def register(self, skill: Skill) -> None:
        meta = skill.metadata()
        self._skills[meta.id] = skill

    def remove(self, skill_id: str) -> None:
        self._skills.pop(skill_id, None)

    def get(self, skill_id: str) -> Skill | None:
        return self._skills.get(skill_id)

    def list(self) -> list[SkillMetadata]:
        return [s.metadata() for s in self._skills.values()]
```

Dynamic registration options:
- “Local”: register built-in skills at startup
- “Remote”: register skills by loading a module path, containerized plugin, or config-driven catalog
- “Runtime safe”: restrict who can add/remove skills (admin-only API or config-only in production)

## 3) LangGraph Orchestration Pattern

Use LangGraph for control flow, branching, retries, and state transitions. Model the execution as a state machine.

State model example:

```python
from pydantic import BaseModel, Field
from typing import Any, Literal

class SkillRunState(BaseModel):
    run_id: str
    skill_id: str
    status: Literal["queued", "running", "succeeded", "failed"] = "queued"
    input: dict[str, Any]
    output: dict[str, Any] | None = None
    error: dict[str, Any] | None = None
    started_at_ms: int | None = None
    finished_at_ms: int | None = None
    attempts: int = 0
    trace_id: str = Field(default="")
```

Graph guidance:
- Nodes should be pure and explicit: validate → authorize → execute → postprocess → persist → respond
- Keep tool calls and LLM calls inside dedicated nodes
- Enforce timeouts per node to protect latency budgets

## 4) Execution Engine (Concurrency, Timeouts, Backpressure)

Goals:
- Support 100+ concurrent requests with predictable resource usage
- Protect memory (result retention with TTL and size limits)
- Avoid unbounded task creation

Recommended controls:
- Concurrency semaphore for in-flight runs
- Per-request timeout budget
- Queue or immediate reject when saturated

Engine sketch:

```python
import asyncio
import time
from typing import Any

class ExecutionEngine:
    def __init__(self, registry: SkillRegistry, max_in_flight: int = 100):
        self.registry = registry
        self._sem = asyncio.Semaphore(max_in_flight)

    async def execute(self, run_id: str, skill_id: str, payload: dict[str, Any], timeout_s: float) -> dict[str, Any]:
        skill = self.registry.get(skill_id)
        if skill is None:
            raise KeyError("skill_not_found")

        async with self._sem:
            start = time.time()
            result = await asyncio.wait_for(skill.run(payload), timeout=timeout_s)
            latency_ms = int((time.time() - start) * 1000)
            return {"run_id": run_id, "skill_id": skill_id, "result": result, "latency_ms": latency_ms}
```

Concurrency note:
- Prefer async IO end-to-end for FastAPI + LangChain usage where possible
- If you must run blocking model calls, isolate with a bounded thread pool and strict limits

## 5) State Management (Progress and Results)

Provide a state store that supports:
- Create run
- Update status transitions
- Store final result/error with TTL

Storage options:
- In-memory dict + TTL for single instance
- Redis for multi-replica horizontal scaling
- PostgreSQL for audit-grade persistence

In-memory TTL pattern:
- Keep only last N results or last T minutes
- Enforce max payload size for stored output

## 6) API Contract

### `POST /api/skills/execute`

Request:
- `skill_id`
- `input`
- Optional: `timeout_ms`, `trace_id`, `idempotency_key`

Response:
- `run_id`
- `status`
- `result` or `error`
- `latency_ms`

Pydantic request/response models:

```python
from pydantic import BaseModel, Field
from typing import Any

class ExecuteSkillRequest(BaseModel):
    skill_id: str = Field(min_length=1, max_length=200)
    input: dict[str, Any]
    timeout_ms: int = Field(default=15000, ge=50, le=120000)

class ExecuteSkillResponse(BaseModel):
    run_id: str
    skill_id: str
    status: str
    result: dict[str, Any] | None = None
    error: dict[str, Any] | None = None
    latency_ms: int
```

### `GET /api/skills/list`

Return:
- `items`: list of `SkillMetadata`
- Support filtering by tag or name substring if needed

### `GET /api/skills/{skill_id}/info`

Return:
- Full `SkillMetadata`
- Include input/output schema and examples

## 7) AuthN/AuthZ Guidance

Minimum baseline:
- Protect execute endpoint for sensitive environments
- Separate admin-only skill registry changes from runtime execution
- Pass through `trace_id` and `user_id` claims into logs and state

If using OAuth2/JWT:
- Validate token in dependency
- Apply authorization per skill tag or scope

## 8) Logging, Monitoring, and Traceability

Logging requirements:
- One line per run lifecycle: queued → running → finished
- Include `trace_id`, `run_id`, `skill_id`, `status`, `latency_ms`
- Log errors with normalized fields and without secrets

Monitoring baselines:
- Requests: rate, error rate, p95 latency
- Engine: in-flight count, queue size, timeout count
- Model/tool: call latency distribution, failure rate
- Resource: CPU/memory, event loop lag, DB pool usage (if any)

## 9) Error Handling and Retry

Principles:
- Retry only safe operations (idempotent tool calls, transient network failures)
- Do not blindly retry on validation/auth errors
- Bound retries by count and deadline

Simple async exponential backoff helper:

```python
import asyncio
import random
from collections.abc import Awaitable, Callable
from typing import TypeVar

T = TypeVar("T")

async def retry_async(fn: Callable[[], Awaitable[T]], attempts: int, base_delay_s: float, max_delay_s: float) -> T:
    last_exc: Exception | None = None
    for i in range(attempts):
        try:
            return await fn()
        except Exception as e:
            last_exc = e
            delay = min(max_delay_s, base_delay_s * (2 ** i))
            jitter = delay * (0.2 * random.random())
            await asyncio.sleep(delay + jitter)
    raise last_exc or RuntimeError("retry_failed")
```

Error envelope guidance:
- `code` for machine handling
- `message` for operator
- `traceId` always present

## 10) OpenAPI / Swagger Completeness

Requirements:
- Use Pydantic request/response models for every endpoint
- Document auth scheme and required scopes
- Provide examples in schemas for frontend integration
- Keep versioned base path (`/api/v1` recommended for real services)

## 11) Testing (Unit + Integration)

Unit tests:
- Registry operations: register/remove/list/get
- Engine behavior: concurrency limit, timeout handling, retry policy decisions
- Graph nodes: deterministic transformations

Integration tests:
- FastAPI app running with test client
- Execute endpoint for a built-in skill returning expected result
- Auth paths: unauthorized/forbidden

pytest patterns:
- Dependency override for model/tool calls
- Deterministic fake LLM/tool for latency and error simulation

## 12) Performance Requirements (How to Meet the Targets)

Constraints:
- Response time < 500ms is only realistic for non-LLM or cached/short-path skills
- LLM-backed skills should use streaming or async job pattern if latency is higher

Approach:
- Enforce per-skill latency budgets and timeouts
- Provide caching for deterministic inputs (keyed by prompt/tool args)
- Use bounded concurrency and backpressure
- Avoid storing large results in memory; store references or cap sizes

Runtime configuration knobs:
- `MAX_IN_FLIGHT`
- `REQUEST_TIMEOUT_MS`
- `RESULT_TTL_SECONDS`
- `MAX_RESULT_BYTES`

## 13) Deployment (Docker + Kubernetes)

### Docker

Requirements:
- Minimal runtime image
- Non-root user
- Health endpoints for liveness/readiness

Runtime command guidance:

```bash
gunicorn app.main:app -k uvicorn.workers.UvicornWorker -w 2 -b 0.0.0.0:8000
```

### Kubernetes

Key components:
- Deployment with CPU/memory limits
- Service
- HPA for horizontal scaling
- Config via ConfigMap/Secret

HPA target signals:
- CPU utilization or custom metrics (in-flight runs, queue depth)

## 14) Skill Implementation Template (Built-in Example)

Create a trivial built-in skill for wiring tests and verifying the platform.

```python
from app.skills.metadata import SkillMetadata

class EchoSkill:
    def metadata(self) -> SkillMetadata:
        return SkillMetadata(
            id="echo",
            name="Echo",
            version="1.0.0",
            description="Echo input for platform validation.",
            input_schema={"type": "object"},
            output_schema={"type": "object"},
            tags=["builtin"],
        )

    async def run(self, payload: dict) -> dict:
        return {"echo": payload}
```

