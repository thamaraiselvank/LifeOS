# LifeOS — Deployment & Operations Plan

> Status: **proposed, 2026-12-22**. Host choice is decision D1 in [ROADMAP.md](ROADMAP.md).
> Prices are rough orders of magnitude only. Check current pricing before committing.

## 1. What gets deployed

| Piece | What it is | Where it runs |
|---|---|---|
| Web PWA | Static files (HTML/JS/CSS) | CDN / static hosting |
| API | FastAPI in a Docker container | Managed container platform |
| Worker | Same container image, different command | Same platform |
| Database | PostgreSQL | Managed Postgres with backups + point-in-time restore |
| Cache / queue | Redis | Managed Redis |
| Files | Exports, backups | Object storage (private buckets) |
| Keys & secrets | KMS master keys, API secrets | Cloud KMS + Secret Manager |
| Mobile apps | Android / iOS builds | Google Play / Apple App Store (not "hosted" by us) |
| Auth | User accounts, MFA | Our own FastAPI auth module (same API service); transactional email provider for verification/reset |

## 2. Hosting options

**Option A — Google Cloud (recommended).**
Cloud Run (API + worker), Cloud SQL Postgres, Memorystore or Upstash Redis, Cloud Storage, Cloud KMS
and Secret Manager, Cloud Armor (WAF). The web app goes on Firebase Hosting or Cloudflare Pages.
- Pros: containers that scale to zero (cheap early), real KMS for envelope encryption, you pick the region, Firebase fits Flutter well (FCM push, optionally Firebase Auth).
- Cons: some cloud learning curve; Cloud SQL has a fixed monthly floor.

**Option B — AWS.** App Runner or ECS Fargate, RDS Postgres, ElastiCache, S3, KMS, Secrets Manager,
CloudFront + WAF. Equivalent capability; more configuration; strong if you expect enterprise deals.

**Option C — Simple PaaS (fastest start, weaker for sensitive data).** Render / Railway / Fly.io for
the API, Neon or Supabase for Postgres, Cloudflare Pages for web. Good for **Phase 1–2 staging**.
Check KMS/key-management and region options before putting real T3/T4 data there.

**Decided (D1): Google Cloud.** Phase 1 runs on Firebase Hosting (static, same Google account).
Phase 2 staging is built directly on Cloud Run + Cloud SQL, so there's no migration before Gate A.

**Region (India launch, D3):** primary `asia-south1` (Mumbai) for all services and data, backups and
disaster recovery in `asia-south2` (Delhi). Logs stay in Indian regions too (CERT-In 180-day
retention). Without auth vendors, user identities also stay in our own Indian-hosted database.

**India payments (Phase 6):** Razorpay or Cashfree for web subscriptions (UPI AutoPay, cards);
Google Play Billing / Apple IAP inside the mobile apps.

## 3. Environments

| Env | Purpose | Data | Deployed when |
|---|---|---|---|
| local | Development | Fictional seed data | `docker compose up` |
| preview | Per-PR web builds | Mock / fictional | Every PR (web only) |
| staging | Full stack, prod-like | Test data only, never prod copies | Merge to `main` |
| production | Real users | Real data (after Gate A) | Manual approval of a tagged release |

Each env has its **own** cloud project, database, keys and secrets. Developers have no standing
access to production data.

Domains (once the name is settled, D4): `app.<domain>` (web), `api.<domain>` (API),
`staging-app.<domain>`, `staging-api.<domain>`.

## 4. CI/CD (GitHub Actions)

```
PR opened
  ├─ web:     lint · typecheck · unit tests · build · preview deploy
  ├─ backend: ruff · mypy · pytest (incl. cross-user authz suite) · pip-audit
  ├─ mobile:  flutter analyze · flutter test
  └─ security: gitleaks · Semgrep/CodeQL · dependency scan
merge to main
  ├─ build API image → scan (Trivy) → push to registry (tagged by commit)
  ├─ run DB migrations (Alembic) against staging as a separate step
  ├─ deploy API + worker to staging · deploy web to staging
  └─ smoke tests + E2E (Playwright) against staging
release tag (vX.Y.Z)
  └─ manual approval → migrate prod → deploy same image → smoke test → done
     rollback = redeploy previous image (migrations written to be backward-compatible)
```

CI authenticates to the cloud with **OIDC / workload identity federation**, not long-lived keys.

## 5. Infrastructure as code

Use Terraform from Phase 2 onward so staging and production are identical and reviewable. State
goes in a locked remote bucket. Phase 1 (static hosting) can be set up by hand.

## 6. Mobile release pipeline (Phase 5)

- Build/sign with Codemagic or GitHub Actions + fastlane. Signing keys stay in CI secrets, never in the repo.
- Accounts: Apple Developer Program (annual fee) and Google Play Console (one-time fee).
- Flow: internal build → TestFlight / Play internal testing → closed beta → staged rollout.
- Store prep: privacy policy URL, Apple privacy labels, Google Data safety form, in-app account deletion, review demo account with fictional data.
- Push: Firebase Cloud Messaging (Android, and iOS through APNs). Notification payloads contain no sensitive content.
- Force-update mechanism: API returns a minimum supported app version.

## 7. Rough cost by stage (check current pricing)

| Stage | Main costs | Rough monthly |
|---|---|---|
| Phase 1 | Static hosting, domain | ~free–$15 |
| Phase 2–3 (staging + prod, low traffic) | Managed Postgres ×2, containers, Redis, monitoring | ~$50–200 |
| Phase 4 (AI) | + AI tokens (scales with usage; set per-user quotas) | + variable |
| One-off | Security review / pen test, legal review, store accounts | budget separately |

## 8. Operations

- **Backups:** automated daily + point-in-time recovery; quarterly **tested restore** into staging.
- **Monitoring:** uptime check, error tracking (scrubbed), latency/error alerts, AI spend alerts.
- **Incident response:** runbook in `docs/` covering how to revoke sessions, rotate keys, disable AI (kill switch) and notify users/regulators within legal deadlines.
- **Patching:** Renovate/Dependabot weekly; base images rebuilt monthly or on CVE.
- **Access:** production cloud access limited to named owners with MFA; all access audited.
