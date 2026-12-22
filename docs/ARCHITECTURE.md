# LifeOS — System Architecture

> Status: **proposed, 2026-12-22**. Stack: React PWA (web) · Flutter (mobile) · Python FastAPI
> (backend) · PostgreSQL. Related: [ROADMAP.md](ROADMAP.md) · [SECURITY_REQUIREMENTS.md](SECURITY_REQUIREMENTS.md) · [DEPLOYMENT.md](DEPLOYMENT.md)

## 1. Big picture

```
 ┌──────────────────┐      ┌──────────────────┐
 │  Web app (PWA)   │      │  Mobile app      │
 │  React + TS      │      │  Flutter / Dart  │
 └────────┬─────────┘      └────────┬─────────┘
          │  HTTPS (TLS), JSON, generated API clients
          ▼                         ▼
 ┌─────────────────────────────────────────────┐
 │  Edge: CDN + WAF + rate limiting            │
 └────────────────────┬────────────────────────┘
                      ▼
 ┌─────────────────────────────────────────────┐
 │  FastAPI backend (modular monolith)         │   GCP asia-south1 (Mumbai)
 │                                             │
 │  auth: signup · login · MFA · reset ·       │──────► Email provider
 │        sessions (own, Argon2id + JWT)       │
 │  api/ ── auth deps ── user context          │
 │   │                                         │
 │   ├─ core: goals · habits · tasks · planner │
 │   ├─ pillars: health · career · finance ·   │
 │   │           social · personal · journal   │
 │   ├─ analytics (deterministic numbers)      │
 │   ├─ privacy: consents · permissions ·      │
 │   │           export · deletion · audit     │
 │   └─ ai: gateway → context → minimise →     │──────► AI provider (Phase 4)
 │          provider adapter → validate        │        via adapter only
 └──────┬──────────────┬───────────────┬───────┘
        ▼              ▼               ▼
 ┌────────────┐ ┌─────────────┐ ┌──────────────┐  ┌────────────────────┐
 │ PostgreSQL │ │ Redis       │ │ Object store │  │ KMS + Secret Mgr   │
 │ (+RLS)     │ │ rate limit, │ │ exports,     │  │ keys for field     │
 │            │ │ job queue   │ │ backups      │  │ encryption, secrets│
 └────────────┘ └──────┬──────┘ └──────────────┘  └────────────────────┘
                       ▼
               ┌──────────────────┐
               │ Worker process   │  notifications · weekly reviews ·
               │ (same codebase)  │  exports · deletions · AI jobs
               └──────┬───────────┘
                      ▼
               Push (FCM/APNs) · Email
```

## 2. Key architectural decisions

| Decision | Choice | Why |
|---|---|---|
| Backend shape | **Modular monolith**, not microservices | One small team. Module boundaries in code keep it splittable later without paying the cost now |
| API style | REST + JSON, **OpenAPI as the contract** | FastAPI generates it; TS and Dart clients generated from it |
| Clients hold no business rules that matter | Server computes progress, budgets, permissions | Web and mobile can't disagree; client can't be trusted |
| AI only server-side | Clients never call an AI provider | Keys stay secret; permission gateway can't be bypassed |
| Numbers are deterministic | `analytics` module, not AI | Spec rule: no AI-made percentages |
| Async work | Worker + queue (e.g. arq/Dramatiq on Redis) | Notifications, exports, deletions, AI batch jobs don't block requests |
| Multi-tenancy | Single DB, every user-owned row has `user_id`, enforced twice (app + Postgres RLS) | Simple, strong isolation |

## 3. Backend structure (FastAPI)

```
backend/app/
  main.py                 app factory, middleware (CORS, headers, request id)
  config.py               settings from env / secret manager (pydantic-settings)
  api/v1/                 routers: one per module, thin
  core/
    auth.py               verify our own access JWT, build CurrentUser
    db.py                 async SQLAlchemy session; sets app.user_id for RLS
    security.py           field encryption helpers (envelope encryption)
    logging.py            structured logs with allow-list scrubbing
  modules/
    auth/                 signup, login, verify email, reset, MFA, refresh rotation, sessions
    goals/ habits/ tasks/ planner/ checkins/ journal/
    health/ career/ finance/ social/ personal/
    analytics/            pure functions, heavily unit-tested
    privacy/              permissions, consents, export, deletion, audit
    ai/
      gateway.py          who / which pillars / allowed? / needed?
      context.py          fetch minimum data per permission level
      minimise.py         summaries, pseudonymise names, strip journal unless allowed
      providers/          base.py (interface) · simulated.py · <real>.py
      proposals.py        Pydantic schemas + server-side validation
      safety.py           crisis detection, high-risk topic limits
    notifications/
  workers/                job definitions
  db/migrations/          Alembic
tests/                    unit · api · authz (cross-user) · ai-evals
```

Each module has `router.py` (HTTP), `service.py` (rules), `repo.py` (DB access, **always filtered by
`user_id`**), `schemas.py` (Pydantic), `models.py` (SQLAlchemy). Routers never touch the DB directly.

## 4. Data model (summary)

Grouped as in spec §31. Every user-owned table has: `id (UUID)`, `user_id`, `created_at`,
`updated_at`, and a **sensitivity tier** (SECURITY_REQUIREMENTS.md §3) that decides storage rules.

| Group | Tables | Tier |
|---|---|---|
| Identity | users, user_profiles, user_preferences | T1 |
| Auth secrets | password_hashes (Argon2id), refresh_tokens (hashed), mfa_secrets (encrypted), recovery_codes (hashed), email/reset tokens (hashed) | **T4-equivalent**; never returned by any API, never logged |
| Privacy | consent_records, ai_permissions, privacy_settings, ai_access_events, audit_events | T1–T2 |
| Planning | pillars, goals, goal_milestones, goal_progress_entries, tasks, habits, habit_logs, calendar_events, reminders, pillar_priorities | T2 |
| Sensitive pillar data | health_logs, wellness_checkins, daily_checkins, financial_transactions, budgets, social notes | **T3** (encrypted fields) |
| Highly sensitive | journal_entries, ai_messages, ai_memories (private category) | **T4** (encrypted, separate key, AI access off by default) |
| Ops | notifications, export/deletion requests, subscriptions | T1–T2 |

Rule from spec: don't add fields "just in case".

## 5. The AI request flow (Phase 4; simulated in Phase 1)

```
Client ──► POST /v1/assistant/messages
            │
            ▼
 1. Auth: verify JWT → user_id (never from request body)
 2. Gateway: classify intent → relevant pillars
            check ai_permissions per pillar (none / summary / detailed)
            journal needs its own grant; long-term memory needs opt-in
            if missing permission → ask user, don't fetch
 3. Context: fetch only allowed, only needed records (repo layer, user-scoped)
 4. Minimise: summary level = computed aggregates only (e.g. "avg sleep 6.1h, 7 days")
              detailed level = specific recent records, still trimmed
              pseudonymise names of other people; drop IDs the model doesn't need
 5. Log ai_access_event (which pillars, which level, no content)
 6. Provider adapter: system prompt + delimited user data (treated as untrusted)
 7. Validate output: proposals must match schema; safety filter; no tool can write directly
 8. Return answer + "used: Health (summary), Career (detailed)" + proposal cards
 9. User approves proposal → normal API endpoint creates the record (with authz)
```

The model **never** gets database access or tools that write. It can only *propose*. All writes go
through the same authorised endpoints the user would call.

## 6. Clients

**Web (apps/web).** Vite + React + TS SPA, built as a PWA.
- Feature folders mirror backend modules; `services/api` is the generated client (mock in Phase 1).
- Auth tokens: access token in memory, refresh via provider's secure mechanism (httpOnly cookie or provider SDK). **Never localStorage for tokens or real data.**
- Service worker caches the app shell and static assets only, not personal data (Phase 1–4).
- Strict CSP; no third-party scripts on authenticated pages.

**Mobile (apps/mobile).** Flutter, Riverpod, go_router.
- Generated Dart client from OpenAPI.
- Tokens in `flutter_secure_storage` (Keychain / Keystore); optional biometric app lock.
- Local cache, if any, is encrypted and wiped on logout.
- Push via FCM/APNs. Notification text contains **no sensitive content** (e.g. "Time for your check-in", not the journal entry).

**Shared design system.** `design-tokens/tokens.json` → generated Tailwind theme + Dart `ThemeData`.

## 7. Environments

`local` (docker compose: API, Postgres, Redis) → `preview` (per-PR web builds) → `staging` →
`production`. Separate cloud projects/accounts per environment; production data never copied to
lower environments. Details in DEPLOYMENT.md.

## 8. Observability

- Structured JSON logs with request id and user id **hash**; field allow-list, no bodies.
- Error tracking (e.g. Sentry) with PII scrubbing on, request bodies off.
- Metrics: latency, error rate, queue depth, AI token spend per user.
- Uptime checks on `/health`; alerts to the owner.
