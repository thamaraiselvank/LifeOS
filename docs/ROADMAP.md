# LifeOS — Roadmap

> Status: **proposed plan, 2026-12-22**. Replaces the phase list in spec §36. The spec's order
> changed for two reasons. Mobile is now a first-class target built in Flutter. And security and
> privacy must be verified **before** real users' sensitive data or real AI processing.
>
> Related: [ARCHITECTURE.md](ARCHITECTURE.md) · [SECURITY_REQUIREMENTS.md](SECURITY_REQUIREMENTS.md) · [DEPLOYMENT.md](DEPLOYMENT.md)

## Phases at a glance

| # | Phase | Delivers | Real users? | Real sensitive data? | Real AI? |
|---|---|---|---|---|---|
| 0 | Foundations | Repo, tooling, CI, design tokens, threat model, key decisions | No | No | No |
| 1 | Web prototype | Clickable React PWA on fictional demo data, simulated AI | Demo only | No | No |
| 2 | Backend MVP | FastAPI + Postgres + auth, web app on real API, staging deployed | Internal testers | Test data only | No |
| 3 | Security & privacy gate | Hardening, encryption, export/delete, audit, external review, legal docs | Closed beta after gate | **Yes, after gate** | No |
| 4 | AI companion | Real AI through the permission gateway, memory, proposals, insights | Beta | Yes | **Yes** |
| 5 | Mobile app | Flutter Android + iOS on the same API, push, biometrics | Beta → stores | Yes | Yes |
| 6 | Public launch | Subscriptions, support, monitoring at scale, store releases | **Public** | Yes | Yes |
| 7 | Ecosystem | Calendars, wearables, finance data, family plan, voice | Public | Yes | Yes |

**Hard gates** (each must pass before the next phase starts):
- **Gate A (end of Phase 3):** no real personal data enters production until the Phase 3 checklist passes.
- **Gate B (end of Phase 4):** AI stays internal-only until the AI safety and privacy tests pass.
- **Gate C (before Phase 6):** no public launch without store compliance, legal review and an incident plan.

---

## Phase 0 — Foundations

**Goal:** make the decisions and set up the project skeleton so later phases don't need rework.

- Monorepo (`apps/web`, `apps/mobile`, `backend`, `design-tokens`, `docs`) on GitHub (private).
- Tooling: ESLint/Prettier/Vitest (web), Ruff/pytest/mypy (backend), `flutter analyze` (mobile).
- CI skeleton: lint + test + secret scanning on every PR.
- Design tokens file (colours, spacing, type) exported to Tailwind; Flutter export comes later.
- Threat model v1 (see SECURITY_REQUIREMENTS.md §2).
- Decide: cloud host, auth provider, launch country/region, domain/name (see "Decisions needed").

**Exit:** empty apps build and pass CI; decisions recorded in this file.

## Phase 1 — Web PWA prototype (fictional data)

**Goal:** prove the product experience before writing any backend. Everything from spec §40 / §38.

- Design system, light/dark, responsive layouts (sidebar ↔ bottom nav).
- Home dashboard, five pillar pages, goals/habits/tasks/planner CRUD, journal, insights, weekly review, onboarding.
- AI companion UI with a **simulated** responder behind a **mock permission gateway**. Privacy Center toggles really change what it sees.
- Action proposal cards (approve / edit / reject).
- Mock data service behind the **same API-client interface** the real backend will use.
- PWA basics: manifest, install, offline shell (app shell only. Real data is not cached offline).
- Tests: progress/finance calculations, permission filtering, proposal approval, key E2E flows.

**Exit:** spec §38 acceptance criteria pass; deployed as a static preview site (DEPLOYMENT.md §3).

## Phase 2 — Backend MVP (no AI)

**Goal:** real accounts and real persistence, with permissions enforced on the server.

- FastAPI modular monolith (ARCHITECTURE.md §3), PostgreSQL, Alembic migrations.
- Auth: managed provider + JWT verification in FastAPI; MFA available.
- Resources: profile, priorities, goals (+milestones, progress), habits (+logs), tasks, events, check-ins, journal, finance records, social reminders.
- Deterministic analytics service (progress %, budget use, habit consistency).
- Permission settings stored and enforced server-side (still no AI. The gateway is built and tested now).
- OpenAPI → generated TypeScript client; web app switches from mock to real API.
- Staging environment deployed with IaC and CI/CD.
- Tests: authorization on every endpoint (cross-user access tests), validation, calculations.

**Exit:** internal testers use staging with **test data only**; every endpoint has a cross-user denial test.

## Phase 3 — Security & privacy gate

**Goal:** make the system fit to hold real people's health, money and journal data.

- Field-level encryption for sensitive tiers (SECURITY_REQUIREMENTS.md §4).
- Data export (JSON/CSV) and deletion (selective + full account, including crypto-shredding).
- Audit log, consent records, AI-access history (empty until Phase 4, but wired).
- Rate limiting, security headers/CSP, log scrubbing, backup + **tested restore**.
- OWASP ASVS Level 2 self-assessment; dependency/container/SAST scanning in CI.
- **External penetration test** (or at least an independent review) before Gate A.
- Privacy policy, terms, data processing records; legal review for launch region(s).
- Production environment created.

**Exit = Gate A:** checklist in SECURITY_REQUIREMENTS.md §10 passes → closed beta with real users (no AI yet).

## Phase 4 — AI companion

**Goal:** the real companion, built on the gateway from Phase 2.

- AI provider adapter (provider chosen after reviewing its retention/training/region terms).
- Context retrieval with data minimisation; per-pillar `none | summary | detailed` enforced.
- Structured action proposals (validated server-side; user approves before saving).
- Memory system (session / profile / progress / private), user-reviewable and deletable.
- Cross-pillar insights + AI weekly review (clearly separated from measured numbers).
- Safety layer: crisis detection and resources, medical/financial/legal limits, no diagnosis.
- AI evaluation suite: prompt-injection tests, cross-user leakage tests, permission-bypass tests, tone/safety checks.
- Cost controls: per-user quotas, token budgets, caching.

**Exit = Gate B:** AI eval suite passes; AI access history visible to users; kill switch tested.

## Phase 5 — Flutter mobile app

**Goal:** Android + iOS apps on the same API and design system.

- Flutter app with generated Dart API client, shared design tokens, same feature set as web (prioritise dashboard, check-in, planner, habits, companion).
- Secure token storage (Keychain/Keystore), biometric app lock, certificate-pinning decision.
- Push notifications (FCM / APNs) via backend notification worker; quiet hours respected.
- Store prep: privacy labels (Apple) / Data safety form (Google), in-app account deletion, review notes.
- TestFlight + Play internal testing → staged rollout.

**Exit:** apps approved in both stores (beta tracks at minimum).

## Phase 6 — Public launch

- Subscriptions: web via a payment provider (e.g. Stripe); mobile via **App Store / Play billing** (store rules generally require in-app purchase for digital subscriptions). Single entitlement service in backend.
- Support/feedback channel, status page, on-call/incident runbook.
- Scaling review (DB size, worker queues, AI cost per user).
- Privacy features never gated behind payment.

**Exit = Gate C passed** and public release.

## Phase 7 — Connected ecosystem

Each item gets its own security + legal review: Google/Microsoft calendar sync, Apple Health / Health Connect, wearables, authorised financial data aggregators (read-only, never credentials), learning platforms, family plan (separate private accounts + explicit sharing), voice interaction and voice journaling, under-18 support (only with parental consent and the legal work done).

---

## Decisions needed (owner: product)

| # | Decision | Status | Notes |
|---|---|---|---|
| D1 | Cloud host | **Decided: Google Cloud** | Region `asia-south1` (Mumbai), DR in `asia-south2` (Delhi). See DEPLOYMENT.md §2 |
| D2 | Auth | **Decided: build our own** (email + password) | Must meet SECURITY_REQUIREMENTS.md §5 exactly. Passwords are **hashed (Argon2id), never encrypted/decrypted**. Auth is in scope for the external security review |
| D3 | Launch country | **Decided: India** | DPDP Act 2023 + DPDP Rules 2025 and CERT-In directions apply. See SECURITY_REQUIREMENTS.md §9 |
| D4 | Product name + domain | **Open. "LifeOS" is a working name only** | Name check 2026-12-22: crowded. Several apps already use "LifeOS" for the same idea, and there are live "LIFEOS" trademarks (incl. US Class 9 health/routine software and an education brand in the same productivity space). Pick a distinct brand before buying a domain or creating store listings; check IP India + Play/App Store |
| D5 | AI provider | Open (Phase 4) | Pick after reviewing retention, training, region (India processing preferred) and contract terms |
| D6 | Budget per month | Deferred | Revisit before Phase 2 |
| D7 | Who builds / reviews | Open | Budget for an external security review in Phase 3 |
| D8 | GitHub repo | **Pending: owner will provide** | Then set up branches, the preview/staging/production GitHub Environments, and CI |
