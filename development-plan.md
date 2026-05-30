# Waitlist & Beta Access Manager — Phased Development Plan

> Project: 308-waitlist-beta-access-manager · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the three data-model suggestions. The schema follows **data-model-suggestion-1 (Entity-Centric Normalized Relational)** as the backbone, with selective JSONB columns for variable data (survey responses, enrichment, landing-page content, selection criteria) borrowed from suggestion 3. The product is a **self-hostable, open-source, API-first waitlist and beta access platform** with an embeddable signup widget, hosted landing pages, viral referral mechanics, AI intent scoring, and cohort-based staged rollouts.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | Python 3.12 | The product's differentiators are AI-native (intent scoring, cohort composition, fraud detection, referral copy generation). Python has the strongest LLM/ML ecosystem and the cleanest path to integrate the OpenAI/Anthropic SDKs and scikit-learn. |
| API framework | FastAPI | Async-native (needed for webhook dispatch and concurrent LLM calls), auto-generates the OpenAPI 3.1 document required by `standards.md`, and integrates Pydantic v2 for request/response validation that maps directly to JSON Schema. |
| Data validation | Pydantic v2 | Single source of truth for API schemas, config models, and JSON Schema generation. Aligns API payloads with the OpenAPI/JSON Schema standards. |
| ORM / DB layer | SQLAlchemy 2.0 (async) + Alembic | Mature async ORM supporting the 22-table normalized model with recursive CTEs for referral chains; Alembic provides versioned migrations required by the Definition of Done. |
| Database | PostgreSQL 16 | The normalized model uses UUIDs, `JSONB`, `INET`, `TEXT[]`, recursive CTEs, and partial indexes — all first-class in Postgres. Self-hosters get one well-understood dependency. |
| Cache / broker | Redis 7 | Backs the task queue, rate limiting (OWASP API4), idempotency keys, and short-lived verification/double-opt-in tokens. |
| Task queue | Celery 5 (Redis broker) | Async workloads — webhook dispatch with retries, email broadcast fan-out, LLM scoring, staged cohort release — must run outside the request cycle. Celery has mature retry/backoff and beat scheduling for adaptive rollout pacing. |
| Email delivery | Pluggable provider abstraction; default SMTP, adapters for Amazon SES & Postmark | Self-hosters need SMTP; SaaS deployers want SES/Postmark for DKIM/SPF/DMARC and delivery webhooks. A provider interface keeps the core decoupled. |
| LLM provider | Pluggable LLM client; default OpenAI, adapter for Anthropic; local fallback (Ollama) | Self-hosters may not want to send prospect PII to a third party; the interface allows a local model. All AI features degrade gracefully when no provider is configured. |
| Bot / spam protection | Cloudflare Turnstile (default), ALTCHA (self-host/GDPR), pluggable | `standards.md` flags reCAPTCHA's GDPR problems; Turnstile and ALTCHA are GDPR-compatible and WCAG 2.2 AA friendly. |
| Frontend (dashboard) | Next.js 15 (App Router) + TypeScript + Tailwind + shadcn/ui | Operator dashboard needs interactivity (cohort builder, analytics, broadcast composer). Server components keep it fast; shadcn gives accessible primitives for WCAG AA. |
| Embeddable widget | Vanilla TS compiled to a single ESM + IIFE bundle (Vite) | The signup widget must embed on any site with no framework dependency and a tiny footprint. No React in the embed. |
| Hosted landing pages | Server-rendered via FastAPI + Jinja2 templates | Landing pages must render fast, be SEO-friendly, and work without the dashboard SPA. Content is JSONB-driven into Jinja templates. |
| Auth (operators) | JWT access/refresh + OAuth2 password flow; OIDC SSO adapter | OAuth2/OIDC per `standards.md`; OIDC adapter enables Google/GitHub SSO later. |
| Auth (API clients) | API keys (hashed, prefixed) with scopes | Matches the incumbent pattern (Prefinery, GetWaitlist, GrowSurf) and the `api_keys` table. |
| Webhooks | Standard Webhooks spec (HMAC-SHA256) + CloudEvents 1.0 envelope | Direct requirement from `standards.md`; ensures interop with Zapier/Make and developer integrations. |
| Containerisation | Docker + docker-compose | Self-hosting is the core differentiator; compose bundles api, worker, beat, db, redis, dashboard. |
| Testing | pytest + pytest-asyncio + httpx + testcontainers (Postgres/Redis) | Async API tests via httpx ASGI transport; testcontainers for real-DB integration tests; Playwright for dashboard/widget E2E. |
| Code quality | Ruff (lint+format), mypy (strict), pre-commit | Single fast toolchain; mypy strict enforces the typed data structures the plan specifies. |
| Package manager | uv | Fast, reproducible Python dependency resolution and lockfile. |
| API error format | RFC 7807 `application/problem+json` | Direct requirement from `standards.md`. |
| Pagination | RFC 8288 `Link` headers + cursor | Required by `standards.md` for large member lists. |

### Project Structure

```
waitlist-beta-access-manager/
├── pyproject.toml
├── uv.lock
├── Dockerfile
├── docker-compose.yml
├── alembic.ini
├── .env.example
├── README.md
├── openapi/
│   └── openapi.json            # generated, committed for diffing
├── migrations/                 # Alembic versions
│   └── versions/
├── src/
│   └── wbam/
│       ├── __init__.py
│       ├── main.py             # FastAPI app factory, router mounting
│       ├── config.py           # Pydantic Settings
│       ├── db.py               # async engine, session factory
│       ├── deps.py             # FastAPI dependencies (auth, db, pagination)
│       ├── errors.py           # RFC 7807 problem responses + handlers
│       ├── models/             # SQLAlchemy ORM models (one file per domain)
│       │   ├── base.py
│       │   ├── project.py      # projects, users, project_members
│       │   ├── signup.py       # signups, signup_attribution
│       │   ├── cohort.py       # cohorts, cohort_members
│       │   ├── invitation.py
│       │   ├── scoring.py      # intent_scores
│       │   ├── survey.py       # surveys, survey_responses
│       │   ├── email.py        # email_domains, broadcasts, broadcast_recipients
│       │   ├── reward.py       # reward_tiers, signup_rewards
│       │   ├── fraud.py        # fraud_signals, fraud_decisions
│       │   ├── landing.py      # landing_pages
│       │   ├── integration.py  # webhooks, api_keys
│       │   └── gdpr.py         # gdpr_erasure_requests
│       ├── schemas/            # Pydantic request/response models
│       ├── api/                # FastAPI routers (versioned /v1)
│       │   ├── v1/
│       │   │   ├── signups.py
│       │   │   ├── cohorts.py
│       │   │   ├── invitations.py
│       │   │   ├── broadcasts.py
│       │   │   ├── surveys.py
│       │   │   ├── referrals.py
│       │   │   ├── rewards.py
│       │   │   ├── webhooks.py
│       │   │   ├── api_keys.py
│       │   │   ├── landing.py
│       │   │   ├── analytics.py
│       │   │   ├── gdpr.py
│       │   │   └── auth.py
│       │   └── public/         # unauthenticated: widget signup, verify, unsubscribe
│       │       ├── signup.py
│       │       ├── verify.py
│       │       ├── unsubscribe.py
│       │       └── pages.py    # Jinja-rendered landing pages
│       ├── services/           # business logic (framework-agnostic)
│       │   ├── signup_service.py
│       │   ├── referral_service.py
│       │   ├── cohort_service.py
│       │   ├── invitation_service.py
│       │   ├── broadcast_service.py
│       │   ├── scoring_service.py
│       │   ├── fraud_service.py
│       │   ├── reward_service.py
│       │   ├── analytics_service.py
│       │   └── gdpr_service.py
│       ├── integrations/       # external-system adapters
│       │   ├── email/          # base.py, smtp.py, ses.py, postmark.py
│       │   ├── llm/            # base.py, openai.py, anthropic.py, ollama.py, null.py
│       │   ├── captcha/        # base.py, turnstile.py, altcha.py, null.py
│       │   └── enrichment/     # base.py, email_domain.py, null.py
│       ├── webhooks/           # dispatch engine (Standard Webhooks + CloudEvents)
│       │   ├── events.py       # event type registry + CloudEvents builder
│       │   ├── signer.py       # HMAC-SHA256 signing
│       │   └── dispatcher.py
│       ├── tasks/              # Celery tasks
│       │   ├── celery_app.py
│       │   ├── email_tasks.py
│       │   ├── webhook_tasks.py
│       │   ├── scoring_tasks.py
│       │   ├── fraud_tasks.py
│       │   └── rollout_tasks.py
│       ├── templates/          # Jinja2 (landing pages, emails)
│       └── security/           # password hashing, jwt, api-key, hmac, rate-limit
├── widget/                     # embeddable widget (separate Vite build)
│   ├── package.json
│   ├── vite.config.ts
│   └── src/widget.ts
├── dashboard/                  # Next.js operator dashboard
│   ├── package.json
│   └── app/
├── tests/
│   ├── conftest.py             # app fixture, db/redis testcontainers, factories
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   └── fixtures/               # sample payloads, sample surveys, SARIF-style outputs
└── scripts/
    ├── seed_demo.py
    └── export_openapi.py
```

---

## Phase 1: Foundation & Project Skeleton

### Purpose
Establish the runnable scaffold every later phase builds on: configuration, database connectivity, migrations, the typed error contract, the app factory, health checks, and the test harness. After this phase the API boots, connects to Postgres and Redis, returns RFC 7807 errors, and a CI pipeline runs lint/type/test against real containers.

### Tasks

#### 1.1 — Repository, tooling, and app factory

**What**: A FastAPI app that boots via `uvicorn`, exposes `/healthz`, and is configured entirely from environment variables.

**Design**:
- `pyproject.toml` with deps: `fastapi`, `uvicorn[standard]`, `pydantic`, `pydantic-settings`, `sqlalchemy[asyncio]`, `asyncpg`, `alembic`, `redis`, `celery`, `httpx`, `python-jose[cryptography]`, `passlib[argon2]`, `jinja2`. Dev: `pytest`, `pytest-asyncio`, `testcontainers`, `ruff`, `mypy`, `pre-commit`, `playwright`.
- `config.py`:
```python
class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="WBAM_", env_file=".env")
    database_url: str
    redis_url: str = "redis://localhost:6379/0"
    secret_key: str                      # JWT + token signing
    public_base_url: str = "http://localhost:8000"
    dashboard_base_url: str = "http://localhost:3000"
    email_provider: Literal["smtp", "ses", "postmark", "null"] = "null"
    llm_provider: Literal["openai", "anthropic", "ollama", "null"] = "null"
    captcha_provider: Literal["turnstile", "altcha", "null"] = "null"
    enrichment_enabled: bool = False
    access_token_ttl_seconds: int = 900
    refresh_token_ttl_seconds: int = 1209600
    rate_limit_signup_per_minute: int = 30
    @lru_cache
    def get_settings() -> Settings: ...
```
- `main.py` `create_app()` registers routers, exception handlers (Task 1.3), and a startup hook that verifies DB/Redis connectivity. `GET /healthz` returns `{"status":"ok","db":true,"redis":true}`.

**Testing**:
- `Unit: get_settings() with full env → Settings populated, defaults applied for unset fields`
- `Unit: missing WBAM_DATABASE_URL → ValidationError naming database_url`
- `Integration (real): GET /healthz with db+redis up → 200, all flags true`
- `Integration (real): GET /healthz with redis down → 503, redis flag false`

#### 1.2 — Database engine, sessions, and base model

**What**: Async SQLAlchemy engine, session dependency, and a declarative base with shared UUID PK + timestamp mixins.

**Design**:
```python
class Base(DeclarativeBase): ...

class UUIDPKMixin:
    id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)

class TimestampMixin:
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(server_default=func.now(), onupdate=func.now())
```
- `db.py`: `create_async_engine(settings.database_url, pool_pre_ping=True)`, `async_sessionmaker`. `deps.py` `get_db()` yields a session per request and rolls back on exception.

**Testing**:
- `Integration (real): get_db() yields usable session, SELECT 1 succeeds`
- `Integration (real): exception inside session scope → transaction rolled back`

#### 1.3 — RFC 7807 error contract

**What**: A `Problem` model and exception handlers returning `application/problem+json`.

**Design**:
```python
class Problem(BaseModel):
    type: str = "about:blank"
    title: str
    status: int
    detail: str | None = None
    instance: str | None = None
    errors: list[dict] | None = None   # field-level validation errors

class AppError(Exception):
    def __init__(self, status: int, title: str, detail: str | None = None, type_: str = "about:blank"): ...
```
- Handlers for `AppError`, `RequestValidationError` (→ 422 with `errors[]` of `{field, message}`), and unhandled `Exception` (→ 500, no leak). Content-Type is `application/problem+json`.

**Testing**:
- `Unit: AppError(404,"Not Found") → Problem with status 422? no — status 404, correct media type`
- `Integration: POST malformed body → 422 problem+json, errors[] lists offending fields`
- `Integration: route raising AppError(403) → 403 problem+json, detail present`

#### 1.4 — Alembic, docker-compose, and CI

**What**: Migration scaffolding, a compose stack, and a CI workflow.

**Design**:
- `alembic env.py` wired to `Base.metadata` and `settings.database_url`; async migration runner.
- `docker-compose.yml` services: `db` (postgres:16), `redis`, `api`, `worker`, `beat`, `dashboard`. Healthchecks; `api` depends_on db/redis healthy.
- `Dockerfile` multi-stage (uv install → slim runtime).
- CI (`.github/workflows/ci.yml`): `ruff check`, `ruff format --check`, `mypy`, `pytest` (testcontainers), `alembic upgrade head` against a throwaway DB, `docker build`.

**Testing**:
- `Integration (real): alembic upgrade head then downgrade base on empty DB → no errors`
- `E2E: docker compose up; curl /healthz → 200` (smoke, CI-optional)

---

## Phase 2: Domain Schema & Operator Auth

### Purpose
Materialise the full normalized data model and the operator-facing identity layer (users, projects, project membership, JWT auth, API keys). This is the data foundation; every subsequent phase reads and writes these tables. Multi-tenancy boundaries (project scoping) and object-level authorization (OWASP API1) are established here so they are not retrofitted later.

### Tasks

#### 2.1 — ORM models & first migration (all 22 tables)

**What**: SQLAlchemy models for every table in data-model-suggestion-1, plus the initial migration.

**Design**: Implement `projects, users, project_members, signups, signup_attribution, cohorts, cohort_members, invitations, intent_scores, surveys, survey_responses, email_domains, broadcasts, broadcast_recipients, reward_tiers, signup_rewards, fraud_signals, fraud_decisions, landing_pages, webhooks, api_keys, gdpr_erasure_requests` exactly per the DDL in `data-model-suggestion-1.md`, including all indexes, `UNIQUE` constraints, the self-referential `signups.referred_by`, `JSONB` columns (`settings`, `selection_criteria`, `signals`, `enrichment_data`, `questions`, `responses`, `content`, `target_filter`), `INET ip_address`, and `TEXT[]` (`webhooks.events`, `api_keys.scopes`). Status fields modelled as `str` with CHECK constraints matching the enumerated comments.

**Testing**:
- `Integration (real): create_all + insert project→signup→referral(self-ref) → rows persist, FK enforced`
- `Integration (real): duplicate (project_id,email) signup → IntegrityError`
- `Integration (real): recursive CTE referral chain returns expected depth ordering`
- `Unit: every model importable; metadata has 22 tables`

#### 2.2 — Password hashing, JWT, and operator auth

**What**: Operator signup/login issuing JWT access + refresh tokens.

**Design**:
- `security/passwords.py`: Argon2 via passlib. `security/jwt.py`: HS256 sign/verify with `settings.secret_key`, claims `{sub, role, exp, type}`.
- Endpoints:
  - `POST /v1/auth/register` `{email,name,password}` → 201 `{user}` (first user becomes platform owner).
  - `POST /v1/auth/token` (OAuth2 password form) → `{access_token, refresh_token, token_type}`.
  - `POST /v1/auth/refresh` `{refresh_token}` → new access token.
- `deps.get_current_user()` decodes Bearer token → `User`; raises `AppError(401)`.

**Testing**:
- `Unit: hash then verify password → True; wrong password → False`
- `Unit: expired token → 401; tampered signature → 401`
- `Integration: register → token → call protected echo route → 200`
- `Integration: login with wrong password → 401 problem+json`

#### 2.3 — Projects, membership, and project-scoped authorization

**What**: CRUD for projects and a dependency enforcing membership-based access.

**Design**:
- `POST /v1/projects` `{name, slug, description, settings}` → 201; creator inserted into `project_members` as `owner`.
- `GET /v1/projects`, `GET/PATCH/DELETE /v1/projects/{id}`.
- `deps.require_project_access(role_min)` resolves `{project_id}` path param, checks `project_members`; raises `AppError(404)` (not 403) for non-members to avoid existence disclosure (OWASP API1/API5).
- `slug` unique; validated `^[a-z0-9-]{3,40}$`.

**Testing**:
- `Integration: create project → appears in owner's GET /v1/projects`
- `Integration: user B accesses user A's project → 404`
- `Integration: viewer role attempts PATCH → 403`
- `Unit: invalid slug "Ab!" → 422`

#### 2.4 — API keys with scopes

**What**: Project-scoped API keys for programmatic access used by the public/integration API.

**Design**:
- Key format `wbam_<prefix8>_<secret32>`; store `key_hash` (sha256) + `key_prefix`; show plaintext once on creation.
- `POST /v1/projects/{id}/api-keys` `{name, scopes}` → 201 `{plaintext_key, prefix}`. Scopes: `signups:read, signups:write, cohorts:write, broadcasts:write, analytics:read, webhooks:write`.
- `deps.get_api_principal()` parses `Authorization: Bearer wbam_...`, looks up by prefix, constant-time compares hash, returns `(project, scopes)`.

**Testing**:
- `Unit: generated key re-hashes to stored hash; lookup by prefix succeeds`
- `Integration: call scoped endpoint with valid key → 200; with insufficient scope → 403`
- `Integration: revoked (is_active=false) key → 401`

---

## Phase 3: Signup Capture, Referrals & Public API

### Purpose
Ship the heart of the product: the public signup endpoint that captures emails, assigns waitlist positions, generates referral codes, attributes UTM parameters, and propagates referral chains. This is the minimum viable waitlist — it must work without any AI, email provider, or dashboard configured. After this phase a site can collect signups via the public API and track viral growth.

### Tasks

#### 3.1 — Public signup endpoint

**What**: Unauthenticated `POST /public/{project_slug}/signups` that creates a signup.

**Design**:
```python
class SignupCreate(BaseModel):
    email: EmailStr
    name: str | None = None
    referral_code: str | None = None      # code of the referrer
    consent: bool                          # must be true; GDPR Article 7
    survey: dict | None = None             # validated against active signup survey
    utm: UtmParams | None = None
    landing_page_url: str | None = None

class SignupPublicOut(BaseModel):
    id: UUID
    referral_code: str
    position: int
    referral_count: int
    status: str
    share_url: str                         # public_base_url + /r/{referral_code}
```
Flow (`signup_service.create_signup`):
1. Load project by slug; reject if `status != active` (`AppError(404)`).
2. Enforce `consent is True` else `AppError(422, "consent_required")`; store `consent_given_at`, `consent_text` from project settings.
3. Upsert guard on `(project_id, email)` → return existing signup with `status` if duplicate (idempotent, no error).
4. Generate unique `referral_code` (base32, 8 chars, retry on collision).
5. If `referral_code` (referrer) provided and valid: set `referred_by`, `referral_depth = referrer.depth + 1`, increment referrer's `referral_count` atomically.
6. Compute `position` = current verified+pending count + 1.
7. Capture `ip_address`, `user_agent`; write `signup_attribution` row from `utm` + `landing_page_url`.
8. If project `settings.double_opt_in` → status `pending`, enqueue verification email (Phase 6 hook; no-op if email provider null but token still created). Else status `verified`.
9. Emit `signup.created` event (Phase 7 hook).
10. Apply rate limit `rate_limit_signup_per_minute` per IP per project (Redis token bucket; OWASP API4).

**Testing**:
- `Unit: referral_code generator produces 8-char base32, retries on collision`
- `Integration: POST valid signup, no referrer → 201, position 1, status verified (double_opt_in off)`
- `Integration: POST with consent=false → 422 consent_required`
- `Integration: POST duplicate email → 200, same signup, no second row`
- `Integration: POST with valid referrer code → referrer.referral_count incremented, referred_by set, depth 1`
- `Integration: POST with unknown referrer code → signup created, referred_by null`
- `Integration: 31 signups in one minute from one IP → 31st returns 429 problem+json`
- `Integration (real): two-level referral A←B←C → CTE shows C depth 2`

#### 3.2 — UTM attribution & referral redirect

**What**: A short referral redirect and UTM capture conventions.

**Design**:
- `GET /r/{referral_code}` → 302 to project's landing page (or `settings.redirect_url`) with `?ref={referral_code}` appended; logs a click (Redis counter for analytics).
- `UtmParams`: `utm_source/medium/campaign/term/content`, each optional `str`, lowercased on store per `standards.md` convention.

**Testing**:
- `Integration: GET /r/{valid} → 302 with ref param appended`
- `Integration: GET /r/{unknown} → 302 to project default landing (no error)`
- `Unit: UtmParams stores lowercased source`

#### 3.3 — Authenticated signups management API

**What**: Operator/API-key endpoints to list, read, filter, and update signup status.

**Design**:
- `GET /v1/projects/{id}/signups?status=&cohort=&utm_source=&q=&cursor=&limit=` → cursor-paginated list with RFC 8288 `Link` headers (`next`, `prev`). Default limit 50, max 200.
- `GET /v1/projects/{id}/signups/{signup_id}` → full detail incl. attribution, latest intent score, fraud decision.
- `PATCH .../signups/{signup_id}` `{status}` → state transitions validated against the signup state machine: `pending→verified→invited→activated`; any→`rejected`/`unsubscribed`. Illegal transitions → `AppError(409)`.
- `GET /v1/projects/{id}/leaderboard?limit=20` → top referrers by `referral_count`.

**Testing**:
- `Integration: list with status=verified filter → only verified rows`
- `Integration: cursor pagination yields stable, non-overlapping pages; Link next present until exhausted`
- `Integration: PATCH pending→activated (skips invited) → 409`
- `Integration: leaderboard ordered by referral_count desc`
- `Integration: BOLA — API key for project A reads project B signup → 404`

---

## Phase 4: Cohorts, Invitations & Staged Rollout

### Purpose
Add the strongest differentiator versus newer competitors: cohort-based access management and staged rollout. Operators group signups into cohorts (manually or by selection criteria), then release them in waves, generating invitations and tracking activation. After this phase the platform manages controlled beta access, not just a list.

### Tasks

#### 4.1 — Cohort CRUD & member selection

**What**: Create cohorts and populate them manually or by criteria.

**Design**:
- `POST /v1/projects/{id}/cohorts` `{name, description, release_strategy, max_size, selection_criteria}`.
- `selection_criteria` JSONB resolved by `cohort_service.select_members`: supported keys `min_priority_score, max_priority_score, utm_source, referral_count_min, status_in[], created_before/after, exclude_cohort_ids[]`. Resolution builds a parameterised SQLAlchemy query; respects `max_size` ordered by `priority_score DESC NULLS LAST, referral_count DESC`.
- `POST .../cohorts/{cid}/members` `{signup_ids[]}` (manual add) and `POST .../cohorts/{cid}/populate` (run criteria) → inserts into `cohort_members` (idempotent on PK).
- `DELETE .../cohorts/{cid}/members/{signup_id}`.

**Testing**:
- `Unit: select_members with min_priority_score=70 and max_size=10 → ≤10 highest-scored eligible signups`
- `Integration: populate respects exclude_cohort_ids (no double-assignment)`
- `Integration: manual add duplicate signup → no error, single membership row`
- `Integration: criteria referencing another project's data → empty/scoped result`

#### 4.2 — Invitation generation & lifecycle

**What**: Generate invitations for cohort members and track open/click/activate.

**Design**:
- `invitation_service.issue(cohort)` creates one `invitations` row per member: unique `invitation_code`, `status=sent`, `expires_at = now + settings.invite_ttl_days (default 14)`, sets parent signup `status=invited`, `invited_at`.
- Tracking endpoints (public): `GET /public/i/{code}/open.gif` (1×1 pixel → `opened`), `GET /public/i/{code}` (redirect to product, mark `clicked`), `POST /public/i/{code}/activate` (mark `activated`, set signup `status=activated`, `activated_at`).
- Emits `invitation.activated` event.

**Testing**:
- `Unit: issue generates unique codes, sets expiry, flips signup to invited`
- `Integration: open pixel → status opened; subsequent click → clicked (monotonic, no regression)`
- `Integration: activate expired invitation → 410 Gone`
- `Integration: activate → signup.status activated, activated_at set`

#### 4.3 — Staged rollout engine

**What**: Release cohorts in waves with optional adaptive pacing.

**Design**:
- `cohort.release_strategy ∈ {manual, scheduled, adaptive}`; `cohort.status` state machine `draft→scheduled→releasing→released` (+`paused`).
- `POST .../cohorts/{cid}/release` `{wave_size?}`: transitions to `releasing`, issues invitations for the next `wave_size` (default = full membership) members not yet invited, sends invite emails (Phase 6), records `released_at` when all members invited → `released`.
- `scheduled`: Celery beat `rollout_tasks.process_scheduled` runs each cohort whose `scheduled_release_at <= now`.
- `adaptive`: `rollout_tasks.adaptive_pace` computes activation rate of the prior wave (`activated / invited`); if `>= settings.adaptive_min_activation` (default 0.4) releases next wave of `floor(prev_wave * 1.5)`, else holds and re-checks next interval. All decisions logged.

**Testing**:
- `Unit: state machine rejects release on already-released cohort (409)`
- `Unit: adaptive_pace with prior activation 0.6 → next wave 1.5× prior`
- `Unit: adaptive_pace with prior activation 0.2 → wave held (size 0)`
- `Integration: release wave_size=5 on 12-member cohort → 5 invitations, status releasing`
- `Integration (mocked clock): scheduled cohort past due → beat releases it`

---

## Phase 5: Email Delivery, Verification & Broadcasting

### Purpose
Connect the platform to email so double opt-in, invitations, and broadcasts actually reach users — compliantly. This phase introduces the pluggable email provider, transactional emails, and the broadcast engine with per-recipient tracking, honouring CAN-SPAM/CASL/GDPR and DKIM/SPF/DMARC guidance from `standards.md`.

### Tasks

#### 5.1 — Email provider abstraction & transactional email

**What**: A provider interface with SMTP/SES/Postmark adapters and the double-opt-in + invitation emails.

**Design**:
```python
class EmailMessage(BaseModel):
    to: EmailStr; from_email: EmailStr; from_name: str
    subject: str; html: str; text: str | None
    headers: dict[str,str] = {}            # List-Unsubscribe, etc.

class EmailProvider(Protocol):
    async def send(self, msg: EmailMessage) -> SendResult: ...   # SendResult{provider_id, status}
```
- Adapters: `smtp` (aiosmtplib), `ses` (boto3, async via thread), `postmark` (httpx), `null` (records to in-memory/DB for tests).
- Transactional templates (Jinja): `verify_email`, `invitation`. Every email includes `List-Unsubscribe` header and a footer with physical address + unsubscribe link (CAN-SPAM).
- `POST /public/{slug}/verify/{token}` confirms double opt-in: token is a signed (itsdangerous) value with TTL; sets signup `verified`, `verified_at`; emits `signup.verified`.

**Testing**:
- `Unit: null provider records sent message; EmailMessage requires List-Unsubscribe-able footer (template test)`
- `Integration (mocked SMTP): send → provider invoked once, SendResult returned`
- `Integration: valid verify token → signup verified; expired token → 410`
- `Integration: invitation email rendered contains tracking pixel + click URL for the code`

#### 5.2 — Sending-domain verification (DKIM/SPF/DMARC)

**What**: Register and verify a project's sending domain.

**Design**:
- `POST /v1/projects/{id}/email-domains` `{domain}` → returns required DNS records (SPF include, DKIM CNAME/TXT from provider, recommended DMARC `p=quarantine`).
- `POST .../email-domains/{eid}/verify` performs DNS lookups (`dnspython`): sets `spf_verified`, `dkim_verified`, parses `dmarc_policy`. Broadcasts blocked unless `spf_verified AND dkim_verified` (configurable in dev).

**Testing**:
- `Unit (mocked DNS): correct SPF+DKIM records present → both verified true`
- `Unit (mocked DNS): missing DKIM → dkim_verified false`
- `Integration: broadcast attempt on unverified domain → 422 domain_not_verified`

#### 5.3 — Broadcast engine with tracking

**What**: Compose, target, send, and track email broadcasts.

**Design**:
- `POST /v1/projects/{id}/broadcasts` `{subject, body_html, body_text, from_name, from_email, target_filter, scheduled_at?}` → `draft`.
- `target_filter` JSONB resolved like cohort criteria (`status[], cohort_id, utm_source`); excludes `unsubscribed_at IS NOT NULL`.
- `POST .../broadcasts/{bid}/send`: resolves recipients → inserts `broadcast_recipients` (`queued`), sets `total_recipients`, status `sending`; `email_tasks.send_broadcast` fans out in batches (Celery), per recipient injects open pixel + rewritten click links and a unique unsubscribe link.
- Tracking endpoints update `broadcast_recipients` and increment denormalized counters on `broadcasts` (`total_opened`, `total_clicked`, etc.).
- `GET /public/u/{token}` unsubscribe → sets signup `unsubscribed_at`, status `unsubscribed`; increments broadcast `total_unsubscribed`.

**Testing**:
- `Unit: target_filter resolution excludes unsubscribed signups`
- `Integration (null provider): send broadcast to 3 recipients → 3 broadcast_recipients rows, status sending→sent`
- `Integration: open pixel hit → total_opened increments once (idempotent per recipient)`
- `Integration: unsubscribe link → signup unsubscribed, excluded from next broadcast`
- `Integration: scheduled broadcast processed by beat at scheduled_at`

---

## Phase 6: AI Intent Scoring & Fraud Detection

### Purpose
Deliver the AI-native advantage that the research identifies as the category's biggest gap. Score signups for fit/activation probability from survey + enrichment signals, and detect fraudulent signups from email reputation and behavioural patterns. Both features degrade gracefully when no LLM provider is configured. This phase makes the platform meaningfully better than incumbents, not just open-source.

### Tasks

#### 6.1 — Surveys & survey responses

**What**: Define signup/feedback surveys and capture structured responses.

**Design**:
- `POST /v1/projects/{id}/surveys` `{name, survey_type, questions}`; `questions` JSONB list of `{key, label, type(text|select|multiselect|number), options?, required}`.
- Public signup (`SignupCreate.survey`) validated against the active `signup` survey; stored in `survey_responses.responses`.
- `survey_type ∈ {signup, beta_feedback, nps}`.

**Testing**:
- `Unit: response missing required question key → 422 listing the key`
- `Integration: signup with valid survey → survey_responses row linked to signup`
- `Integration: response with value not in select options → 422`

#### 6.2 — LLM provider abstraction & intent scoring

**What**: Score each signup 0–100 with explainable sub-signals.

**Design**:
```python
class LLMProvider(Protocol):
    async def complete_json(self, system: str, user: str, schema: dict) -> dict: ...

# scoring_service.score_signup(signup) -> IntentScore
```
- Adapters: `openai`, `anthropic`, `ollama`, `null` (returns neutral 50 with empty signals, marks `model_version="none"`).
- `scoring_tasks.score_signup` triggered on `signup.verified` (and on demand). Builds prompt from survey responses + enrichment + referral quality.
- System prompt template:
```
You are a B2B SaaS lead-qualification analyst. Given a waitlist signup's survey
responses, company/enrichment data, and referral behaviour, estimate the probability
this person becomes an activated, engaged beta user. Return JSON only matching the
schema. Score each sub-signal 0-100 and an overall 0-100. Be conservative; do not
invent facts not present in the input.
```
- Output persisted to `intent_scores` (`overall_score`, `signals`, `enrichment_data`, `model_version`); `signups.priority_score` updated to `overall_score`.
- Sub-signals: `survey_fit, email_quality, company_size_match, use_case_relevance, referral_quality`.

**Testing**:
- `Unit (mocked LLM): given fixture survey → intent_scores row, priority_score updated, signals keys present`
- `Unit: null provider → score 50, model_version "none", no exception`
- `Unit: LLM returns malformed JSON → retried once, then falls back to neutral score, error logged`
- `Integration: scoring triggered on signup.verified event`
- `Integration: re-score creates new intent_scores row (history preserved), priority_score reflects latest`

#### 6.3 — Email-reputation & fraud detection

**What**: Generate fraud signals and an aggregate decision per signup.

**Design**:
- `fraud_service.evaluate(signup)` runs detectors, each emitting a `fraud_signals` row with `signal_type`, `confidence`, `details`:
  - `disposable_email` — domain in bundled disposable-domains list.
  - `rapid_signup` — > N signups from same IP in window (Redis).
  - `duplicate_device` — repeated device fingerprint (widget-provided hash) → `seen_count`.
  - `bot_pattern` — missing/blank user agent, sub-second form fill (widget timing field).
  - `bad_email_reputation` — MX absent / domain age below threshold (via enrichment).
- `fraud_decisions` aggregates: `risk_score = weighted sum`; `decision = blocked if risk_score>=0.8, flagged if >=0.4, else approved`. Blocked signups are not invited and excluded from broadcasts.

**Testing**:
- `Unit: disposable domain (mailinator.com) → disposable_email signal, confidence 1.0`
- `Unit: 3 signups same IP in window → rapid_signup signal`
- `Unit: risk_score 0.85 → decision blocked; 0.5 → flagged; 0.1 → approved`
- `Integration: blocked signup excluded from cohort populate and broadcast targeting`

#### 6.4 — AI referral copy generation (nice-to-have, gated)

**What**: Generate personalised referral share copy per member.

**Design**: `POST /v1/projects/{id}/signups/{sid}/referral-copy` → uses LLM + survey/enrichment to produce 2–3 share messages; cached on the signup (JSONB on intent_scores enrichment or a small `referral_copy` JSONB). Null provider returns a generic template.

**Testing**:
- `Unit (mocked LLM): returns ≥2 messages; null provider → generic template`
- `Integration: endpoint requires signups:read scope`

---

## Phase 7: Webhooks & Event System

### Purpose
Provide the integration surface the research deems table-stakes and the standards document specifies precisely: Standard Webhooks signing over a CloudEvents envelope, with reliable retried delivery. After this phase Zapier/Make/custom integrations can subscribe to lifecycle events.

### Tasks

#### 7.1 — Event registry & CloudEvents envelope

**What**: A canonical event catalogue and envelope builder.

**Design**:
- Event types: `signup.created, signup.verified, signup.unsubscribed, cohort.released, invitation.sent, invitation.activated, broadcast.sent, fraud.flagged, score.computed`.
- `events.build(event_type, project_id, data) -> dict` produces a CloudEvents 1.0 JSON: `{specversion:"1.0", id, source: f"{public_base_url}/projects/{project_id}", type: f"wbam.{event_type}", time, datacontenttype:"application/json", data}`.
- A thin `emit(event_type, project, data)` enqueues `webhook_tasks.dispatch` for each matching active webhook (event in `webhooks.events`). Phase-3–6 hooks call `emit`.

**Testing**:
- `Unit: build produces valid CloudEvents with required attributes`
- `Unit: emit fans out only to webhooks subscribed to the event type`

#### 7.2 — HMAC signing & delivery dispatcher

**What**: Sign and deliver payloads with retries per Standard Webhooks.

**Design**:
- `signer.sign(secret, msg_id, timestamp, body) -> "v1,<base64 hmac-sha256>"`. Headers: `webhook-id`, `webhook-timestamp`, `webhook-signature`.
- `webhook_tasks.dispatch(webhook_id, event)`: POST with 5s timeout; success = 2xx. On failure, Celery autoretry with exponential backoff (max 5 attempts: ~5s,30s,5m,30m,2h); increments `webhooks.failure_count`; after threshold (default 15) auto-disables and emits an operator alert. Updates `last_triggered_at`.

**Testing**:
- `Unit: signature verifies with the secret and given id+timestamp+body; tampered body → mismatch`
- `Integration (mocked endpoint 200): delivered once, last_triggered_at set, failure_count 0`
- `Integration (mocked endpoint 500): retried, failure_count increments`
- `Integration: failure_count crosses threshold → webhook is_active false, alert event emitted`

#### 7.3 — Webhook management API

**What**: CRUD for webhook subscriptions with secret rotation.

**Design**: `POST /v1/projects/{id}/webhooks` `{url, events[]}` → returns signing `secret` once; `GET/DELETE`, `POST .../rotate-secret`. URL must be https (dev allows http via flag); events validated against the registry.

**Testing**:
- `Integration: create webhook → secret shown once, secret_hash stored`
- `Integration: subscribe to unknown event "foo.bar" → 422`
- `Integration: rotate-secret → new secret, old signatures fail`

---

## Phase 8: Embeddable Widget & Hosted Landing Pages

### Purpose
Deliver the non-technical on-ramp: a tiny embeddable signup widget and JSONB-driven hosted landing pages, with GDPR-compatible CAPTCHA. After this phase a founder can launch a waitlist with a snippet or a hosted page — no code beyond pasting a script tag.

### Tasks

#### 8.1 — CAPTCHA abstraction & widget signup hardening

**What**: Server-side CAPTCHA verification wired into public signup.

**Design**:
- `CaptchaProvider.verify(token, ip) -> bool`; adapters `turnstile`, `altcha`, `null`. When provider != null, `SignupCreate` requires `captcha_token`; failure → `AppError(403, "captcha_failed")`.
- Widget posts `device_fingerprint` and `form_render_ms` for fraud detectors (Phase 6).

**Testing**:
- `Unit (mocked Turnstile): valid token → True; invalid → False`
- `Integration: captcha provider set, missing token → 422; bad token → 403`
- `Integration: null provider → signup succeeds without captcha`

#### 8.2 — Embeddable widget bundle

**What**: A framework-free widget shipped as a single JS bundle.

**Design**:
- Vite build → `widget.js` (IIFE) + `widget.mjs`. Usage: `<script src=".../widget.js" data-project="slug" data-captcha="turnstile"></script><div id="wbam-form"></div>`.
- Renders email/name/consent fields + survey questions fetched from `GET /public/{slug}/form-config`; reads `ref` and UTM params from the page URL; renders ALTCHA/Turnstile; posts to the Phase-3 signup endpoint; on success shows position + share URL + leaderboard widget. WCAG 2.2 AA: labelled inputs, focus management, no CAPTCHA that blocks keyboard users.
- `GET /public/{slug}/form-config` returns active survey questions + captcha config + consent text.

**Testing**:
- `Unit (vitest): widget reads ref + utm from URL, includes them in POST body`
- `E2E (Playwright): load test page, fill form, submit → success state shows position and share URL`
- `E2E: accessibility scan (axe) on widget → no critical violations`

#### 8.3 — Hosted landing pages

**What**: Server-rendered landing pages driven by `landing_pages.content` JSONB.

**Design**:
- `landing_pages` CRUD under `/v1/projects/{id}/landing-pages`; `content` keys `{headline, subheadline, cta_text, background_color, logo_url, theme}`.
- Public render `GET /public/{slug}/p/{page_slug}` via Jinja template; embeds the widget; SEO meta tags; only `is_published` pages render publicly (else 404).
- A small set of starter templates (`template_id`): `minimal`, `viral` (shows leaderboard), `beta` (survey-forward).

**Testing**:
- `Integration: published page renders headline + widget script; unpublished → 404`
- `E2E (Playwright): visit hosted page, submit signup → confirmation`
- `Unit: missing content keys fall back to template defaults`

---

## Phase 9: Operator Dashboard

### Purpose
Give non-API operators a UI over everything built so far: signups, cohorts, broadcasts, analytics, surveys, and settings. This consumes the v1 API exclusively, validating that the API is complete and well-shaped.

### Tasks

#### 9.1 — Dashboard shell, auth, and project switcher

**What**: Next.js app with login, token storage, and project context.

**Design**: App Router; login page hits `/v1/auth/token`; access token in memory, refresh in httpOnly cookie via a Next route handler proxy; project switcher; protected layout. shadcn/ui + Tailwind.

**Testing**:
- `E2E (Playwright): login → land on project dashboard; logout clears session`
- `E2E: expired access token → silent refresh → request retried`

#### 9.2 — Signups, leaderboard & cohort builder views

**What**: Member table with filters, leaderboard, and a cohort builder.

**Design**: Paginated signup table (status/UTM/score filters, search); detail drawer showing intent score signals + fraud decision; leaderboard; cohort builder with criteria form previewing matched count before populate; release controls (wave size, strategy).

**Testing**:
- `E2E: filter signups by status verified → table updates`
- `E2E: build cohort with min score 70, preview count, populate, release wave of 5 → 5 invitations`

#### 9.3 — Broadcast composer & analytics dashboard

**What**: Compose/target/send broadcasts; view funnel and attribution analytics.

**Design**: Broadcast composer (HTML editor, target filter, test send, schedule); analytics page rendering `GET /v1/projects/{id}/analytics/*` (signups over time, conversion funnel signup→verified→invited→activated, UTM attribution table, referral viral coefficient, broadcast open/click rates).

**Testing**:
- `E2E: compose broadcast to verified cohort, send (null provider) → recipients listed, status sending`
- `E2E: analytics page renders funnel + UTM table from seeded data`

---

## Phase 10: Analytics API, GDPR, OpenAPI & Hardening

### Purpose
Close out compliance, the public API contract, and operational readiness. Implements GDPR erasure, the analytics endpoints, the committed OpenAPI document, rate limiting/security hardening, and the self-host deployment story.

### Tasks

#### 10.1 — Analytics endpoints

**What**: Aggregate metrics powering the dashboard and external reporting.

**Design**:
- `GET /v1/projects/{id}/analytics/overview` → counts by status, conversion rate, viral coefficient (`total_referrals / total_signups`).
- `.../analytics/funnel` → signup→verified→invited→activated counts + time deltas.
- `.../analytics/attribution` → per `(utm_source, utm_campaign)` signups, activated, avg `priority_score` (the example query in suggestion-1).
- `.../analytics/timeseries?metric=&interval=day` → bucketed counts.

**Testing**:
- `Integration: seeded funnel data → funnel endpoint returns correct stage counts`
- `Integration: attribution groups by source/campaign with avg score`
- `Unit: viral coefficient computed correctly for known fixture`

#### 10.2 — GDPR erasure & data export

**What**: Right-to-erasure and data access workflows.

**Design**:
- `POST /v1/projects/{id}/gdpr/erasure` `{email}` (or public verified request) → `gdpr_erasure_requests` row; `gdpr_service.process` anonymises signup PII (email→`deleted+{id}@anon`, name null, ip null, survey responses purged) while preserving referral structure (`referral_count`, `referral_depth`) for analytics; marks `completed`.
- `GET /v1/projects/{id}/signups/{sid}/export` → JSON bundle of all data held about a signup (Article 15).

**Testing**:
- `Integration: erasure anonymises PII, preserves referral_count and chain links`
- `Integration: export returns signup + attribution + survey + scores`
- `Integration: erased signup no longer appears in broadcast targeting`

#### 10.3 — OpenAPI document, rate limiting & security hardening

**What**: Commit the OpenAPI 3.1 spec; finalise OWASP-aligned protections.

**Design**:
- `scripts/export_openapi.py` writes `openapi/openapi.json`; CI fails if it drifts from the live app. All public + v1 endpoints documented with RFC 7807 error responses.
- Rate limiting middleware (Redis) on public signup/verify and auth endpoints (OWASP API4); global request size limits; security headers; CORS allowlist from settings.
- BOLA audit: every project-scoped resource resolved through `require_project_access`; add a test sweep asserting cross-project access returns 404.
- Secrets never logged; structured JSON logging with request IDs.

**Testing**:
- `Integration: generated OpenAPI matches committed file (drift check)`
- `Integration: exceed auth rate limit → 429 problem+json`
- `Integration (sweep): for each project-scoped GET, foreign principal → 404`
- `Unit: error responses never include stack traces or secrets`

#### 10.4 — Deployment, seed data & docs

**What**: One-command self-host and demo seeding.

**Design**: Finalised `docker-compose.yml` (api, worker, beat, db, redis, dashboard, optional reverse proxy) with `.env.example` documenting every setting; `scripts/seed_demo.py` creates a demo project, survey, landing page, signups with referral chains, a cohort, and a broadcast; README quickstart (`docker compose up` → dashboard at :3000).

**Testing**:
- `E2E (CI-optional): docker compose up; seed; submit signup via widget on hosted page; release a cohort wave; verify invitation activates`
- `Integration: seed_demo runs idempotently on empty DB`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Skeleton        ─── required by everything
   │
Phase 2: Domain Schema & Operator Auth ─── requires Phase 1
   │
Phase 3: Signup Capture & Referrals    ─── requires Phase 2  (core value ships here)
   │
   ├── Phase 4: Cohorts & Staged Rollout ─── requires Phase 3
   │      │
   │      └── needs Phase 5 (email) to actually send invites
   │
   ├── Phase 5: Email & Broadcasting     ─── requires Phase 3 (can parallel Phase 4)
   │
   ├── Phase 6: AI Scoring & Fraud       ─── requires Phase 3 (+ surveys); can parallel Phases 4 & 5
   │
   └── Phase 7: Webhooks & Events        ─── requires Phase 3; events from 4/5/6 plug in as built
          │
Phase 8: Widget & Landing Pages         ─── requires Phase 3 (captcha from settings); parallel with 4–7
   │
Phase 9: Operator Dashboard             ─── requires Phases 3–7 (consumes v1 API)
   │
Phase 10: Analytics, GDPR, OpenAPI, Hardening ─── requires Phases 3–8; finalises 9
```

**Parallelism opportunities**
- After Phase 3: Phases 4, 5, 6, 7, and 8 can be developed concurrently by separate workstreams (they share only the Phase-2 schema and Phase-3 services).
- Phase 4's invitation *sending* depends on Phase 5's email layer; cohort/invitation modelling and release logic do not.
- The dashboard (Phase 9) should start once the APIs it consumes (3–7) are stable.

---

## Definition of Done (per phase)

Every phase is complete only when all of the following hold:

1. All tasks in the phase are implemented.
2. All unit and integration tests for the phase pass; new code has tests for happy path and the listed edge cases.
3. `ruff check` and `ruff format --check` pass with no errors.
4. `mypy --strict` passes for `src/wbam`.
5. `docker build` succeeds and the affected services start under `docker compose up`.
6. The phase's capability works end-to-end (demonstrated by the named integration/E2E test).
7. New configuration options are added to `.env.example` and documented.
8. New or changed API endpoints appear in the regenerated `openapi/openapi.json` (drift check passes).
9. Alembic migration(s) are created for any schema change and `upgrade head`/`downgrade` run cleanly.
10. New lifecycle events (if any) are registered in the event catalogue and emit at the correct points.
11. Standards touched are honoured: RFC 7807 errors, RFC 8288 pagination, Standard Webhooks signing, CloudEvents envelopes, GDPR consent/erasure, CAN-SPAM/CASL email footers, WCAG 2.2 AA for any UI.
```
