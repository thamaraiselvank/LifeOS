# LifeOS — Project Guide for Claude

> **One Life. Five Pillars. One Companion. Always under human control.**
>
> Full product spec: [docs/LIFEOS_MASTER_SPEC.md](docs/LIFEOS_MASTER_SPEC.md). Check it when a section
> is cited (e.g. "§14 goals") or before building a feature. This file is the short version plus the
> rules that apply to every change.
>
> Planning docs (these override the spec where they differ):
> [ROADMAP.md](docs/ROADMAP.md) (phases 0–7, gates, open decisions) ·
> [ARCHITECTURE.md](docs/ARCHITECTURE.md) ·
> [SECURITY_REQUIREMENTS.md](docs/SECURITY_REQUIREMENTS.md) ·
> [DEPLOYMENT.md](docs/DEPLOYMENT.md)

## What we are building

LifeOS is a **personal life operating system**. It gives people one place to see and steer five
connected areas of their life, with a calm AI companion that helps them plan. **The user stays in
charge.**

| Pillar | Covers | Colour |
|---|---|---|
| Health | sleep, activity, hydration, mood/energy check-ins, routines | emerald `#059669` |
| Career | skills, learning, certifications, job search, work balance | sky `#0284C7` |
| Financial | income/expenses, budgets, savings goals, bills, subscriptions | amber `#D97706` |
| Social | family, friends, events, shared responsibilities | pink `#DB2777` |
| Personal | hobbies, reading, journal, habits, values, rest | violet `#7C3AED` |

Design system and UX: [docs/DESIGN_SYSTEM.md](docs/DESIGN_SYSTEM.md). Tokens: [design-tokens/tokens.json](design-tokens/tokens.json),
the only source for colours, type and spacing (never hard-code hex values in components). Use the *ink*
shade when a pillar colour is text.

What sets it apart from yet another chatbot or tracker:

1. **Structured life data.** Goals, habits, tasks, check-ins and finances live in typed records, not in chat history.
2. **Cross-pillar insight.** E.g. "work hours went up and sleep went down, so maybe protect rest". These are always shown as *observations*, never as proven causes.
3. **Action proposals instead of advice.** The AI suggests a structured goal/task/habit. The user approves, edits or rejects it before anything is saved.
4. **Privacy per pillar.** Each pillar's AI access is set to `none | summary | detailed`. Defaults are minimal, and the journal needs its own permission.
5. **Useful with AI turned off.** Everything except the companion works without it.

Core loop: **Understand → Identify → Plan → Execute → Measure → Adapt.**

## Phases (see docs/ROADMAP.md)

0 Foundations → 1 Web PWA prototype → 2 Backend MVP (no AI) → 3 Security & privacy gate →
4 AI companion → 5 Flutter mobile → 6 Public launch → 7 Integrations.
**No real personal data before Gate A (end of Phase 3). No real AI on user data before Gate B (end of Phase 4).**

## Current phase: Phase 0–1 (foundations + interactive web prototype)

Build a polished, responsive web prototype that **runs entirely on fictional demo data** (user
"Alex", 25–30, working professional). It has no real backend, no real AI, no API keys and no payments.

Build order (§40):
1. Architecture and folder structure
2. Design system (tokens, light/dark, pillar colours, components)
3. Typed data models
4. Mock data service and demo reset
5. Responsive navigation (desktop sidebar, mobile bottom bar)
6. Home dashboard (greeting, pentagon/radar, pillar cards, briefing, today's plan, quick actions)
7. Five pillar pages (one shared layout, pillar-specific widgets)
8. Goals, habits, planner (full CRUD on demo data)
9. AI companion workspace (simulated replies, orb states, action proposal cards)
10. Privacy Center (per-pillar access that **really changes** what the simulated AI can see)

Then onboarding (9 steps, all skippable), insights, journal and weekly review.

Done when: the acceptance criteria in §38 pass. Every visible button works, or is clearly labelled
"Planned".

## Rules for every change

**Product and ethics**
- Never show a single "life score". The pentagon shows **goal progress**, labelled as such, and self-reported satisfaction separately. Missing data shows "Not enough information", not 0.
- Priority percentages are *the user's own priorities*, not a measure of how good their life is.
- No shaming, no guilt-trip streak copy, no manipulative notifications. Missed habits get neutral wording plus pause or reschedule.
- The AI never diagnoses, prescribes, gives guaranteed returns, moves money or makes job or medical decisions. High-risk topics get a pointer to a professional. Signs of self-harm get crisis resources.
- Rest and leisure count as valid. Don't optimise every minute.
- Never compare the user against other people by default.
- Adults only (18+) for launch. Under-18 support stays out of scope.

**Data and calculation**
- Progress, finance totals and habit streaks are **deterministic code**, never AI-made numbers.
- AI inferences and user-stated facts are stored and shown separately. An inference only becomes a fact after the user confirms it.
- All demo data is visibly labelled fictional. Never ask for real sensitive data in the prototype.

**AI architecture (follow it even while simulated)**
- Every companion request goes through `services/permissions` (the gateway), then context retrieval with data minimisation, then `services/ai` (the provider adapter), then output validation.
- The gateway and provider adapter belong in the **FastAPI backend**. Neither client ever calls an AI provider directly. In Phase 1 the web app mirrors this with a mock gateway.
- The simulated AI is just one provider behind the adapter. Phase 3 swaps it out without UI changes.
- Action proposals follow a Zod schema and are validated before they are shown or saved.
- The companion UI always shows **which pillars' data it used**.
- Journal content never enters context unless journal access is granted for that request.

**Security honesty**
- Never claim production security, encryption or legal compliance in the UI or docs. Label simulated privacy as "Simulated. Enforced server-side in a future phase."
- No secrets in frontend code. No sensitive content in logs.

## Platforms and stack (decided 2026-12-22, overrides spec §28–29)

LifeOS ships as **two client apps that share one backend**:

| Part | Technology | Notes |
|---|---|---|
| **Web app** | **React + TypeScript**, built as a **Progressive Web App** | Installable, responsive from desktop down to mobile browser |
| **Mobile app** | **Flutter (Dart)**, cross-platform | One codebase for Android and iOS |
| **Backend** | **Python + FastAPI** | Shared by both clients, and the only place AI calls and permission checks happen |

Supporting choices (proposed, change if needed):

- **Web:** Vite + React + TS (strict), `vite-plugin-pwa`, React Router, Tailwind (CSS-variable tokens for light/dark and pillar colours), shadcn/ui + Lucide, Recharts, Zustand for client state, TanStack Query for server data, Zod for validation. Tests use Vitest + Testing Library, and Playwright for E2E.
  *Why Vite and not Next.js:* the backend is FastAPI, so the web app doesn't need its own server. A static SPA is also the simplest base for a PWA.
- **Mobile:** Riverpod (state), go_router (navigation), fl_chart (charts), Material 3 theme using the same design tokens as the web. flutter_test plus integration_test.
- **Backend:** FastAPI + Pydantic v2, SQLAlchemy 2 + Alembic, PostgreSQL. **Own auth** (Argon2id password hashing, TOTP MFA, short JWT + rotating refresh tokens; requirements in docs/SECURITY_REQUIREMENTS.md §5). pytest. Ruff for linting.
- **One API contract:** FastAPI's OpenAPI schema is the source of truth. TypeScript and Dart API clients are **generated** from it, never hand-written, so web, mobile and backend can't drift apart.
- **One design system:** colour, spacing and type tokens live in a single file (`design-tokens/`) and are exported for Tailwind and for Flutter's `ThemeData`.

Proposed repo layout (monorepo):

```
apps/web/        React PWA: src/{app,components,features/<pillar|goals|habits|planner|journal|insights|assistant|privacy>,services,hooks,types,utils,config,mock-data}
apps/mobile/     Flutter app: lib/{app,core,features/...,data,theme}
backend/         FastAPI: app/{api,models,schemas,services/{ai,permissions,analytics,notifications},db}, tests/
design-tokens/   shared colours, spacing, typography
docs/            spec, roadmap, security requirements
```

Prototype data rule: until the backend exists, the web app uses a mock data service **behind the
same API-client interface** that the real FastAPI client will use, so the switch later is a single
swap. Demo data may persist in `localStorage` *only* because it is fictional. Real user data never
goes there (§24). On mobile, real data goes only in secure storage.

## Gaps and decisions noted while reading the spec

These are open points in the original spec, with my proposed answers. Confirm or change them.

1. **"Overview" vs "My Life" in the sidebar.** The spec lists both but doesn't say how they differ. *Proposal:* Overview = today's dashboard. My Life = long-range view (values, priorities, focus periods, life-stage profile).
2. **Two roadmap orders.** §36 puts AI (Phase 3) right after the MVP. The closing notes say privacy and security verification must come *before* real AI or real sensitive data. *Proposal:* follow §36, but treat backend-enforced permissions plus a security review as a **hard gate** before Phase 3 goes live.
3. **The visual mock shows one % per pillar.** That's fine only if it's labelled "goal progress", per the no-life-score rule.
4. **How the simulated AI works.** *Proposal:* a rule- and template-based responder that reads only what the gateway lets through. Turning off a pillar in the Privacy Center then visibly changes its answers. That makes acceptance criterion "privacy affects AI context" testable.
5. **Name.** Checked 2026-12-22: "LifeOS" is crowded, with existing apps of the same concept and live LIFEOS trademarks. It's a **working name only**. Keep the brand in one config constant so a rename is a single change.
8. **Launch: India, hosted on Google Cloud `asia-south1`.** Default currency INR (₹) with Indian number formatting (lakh/crore); dates DD/MM/YYYY; time zone IST. DPDP Act compliance shapes consent and privacy UX (docs/SECURITY_REQUIREMENTS.md §9).
6. **Subscription tiers.** Phase 1 shows them only as an informational settings page. Privacy features are never gated.
7. **When does mobile start?** *Decided 2026-12-22:* web PWA prototype first, then the FastAPI backend, then the Flutter app against that real API (Phase 5 in the roadmap).

## Working conventions

- Use small, reusable components. Never put a whole screen in one giant component.
- Every list or screen needs loading, empty and error states. Restricted-access state applies where privacy blocks data.
- Accessibility target is WCAG 2.2 AA: keyboard navigation, labels, contrast, `prefers-reduced-motion`, text descriptions for charts.
- Keep `README.md`, `docs/ROADMAP.md` and `docs/SECURITY_REQUIREMENTS.md` up to date as features land.
- After a build milestone, report: what's implemented, what's simulated, what isn't done, how to run it, how to test it, known limits, next step (§40).
