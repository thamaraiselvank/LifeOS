# LifeOS

**One Life. Five Pillars. One Companion. Always under human control.**

LifeOS is a personal life operating system. It covers five connected areas (Health, Career,
Financial, Social and Personal) with a calm AI companion that suggests and never acts on its own.
"LifeOS" is a working name.

## Status

Planning and UX design (Phase 0). No application code yet.

## Planned structure

| Part | Tech | Folder |
|---|---|---|
| Web app (PWA) | React + TypeScript + Vite | `apps/web` (to come) |
| Mobile app | Flutter (Android + iOS) | `apps/mobile` (to come) |
| Backend | Python + FastAPI + PostgreSQL | `backend` (to come) |
| Design tokens | JSON → Tailwind / Flutter theme | `design-tokens/` |

Hosting: Google Cloud, `asia-south1` (Mumbai). Launch market: India.

## Documents

- [Product spec](docs/LIFEOS_MASTER_SPEC.md): the full product vision
- [Roadmap](docs/ROADMAP.md): phases 0–7, gates, decisions
- [Architecture](docs/ARCHITECTURE.md)
- [Security & privacy requirements](docs/SECURITY_REQUIREMENTS.md)
- [Deployment](docs/DEPLOYMENT.md)
- [Design system & UX](docs/DESIGN_SYSTEM.md)
- [CLAUDE.md](CLAUDE.md): working rules for AI-assisted development

## Branches and environments

- `main`: deploys to **staging** (once CI/CD exists)
- Release tags `vX.Y.Z`: deploy to **production** after manual approval
- Pull requests: **preview** builds
- Local: Docker Compose on your own machine
