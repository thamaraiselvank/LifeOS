# LifeOS — Security & Privacy Requirements

> Status: **proposed, 2026-12-22**. This is a plan, not a claim. Nothing here counts as "done"
> until implemented and verified, and real personal data is not accepted until **Gate A**
> (§10) passes. Reference standard: OWASP ASVS (target Level 2), OWASP API Security Top 10, OWASP
> Top 10 for LLM Applications.

## 1. Why this matters

LifeOS will hold some of the most sensitive data a person has: health and mood, money, relationships,
private journal entries, and an AI's memory of all of it. A breach would harm users. Losing their
trust would end the product. Security is part of the product, not a phase you add at the end.

## 2. Threat model (v1)

| # | Threat | Example | Main controls |
|---|---|---|---|
| T1 | **Broken object-level authorization** (most common API flaw) | `GET /goals/{id}` returns another user's goal | user_id from token only; repo-layer filter; Postgres RLS; cross-user tests on every endpoint |
| T2 | Account takeover | Password reuse, phishing, stolen token | Own auth built to §5 (Argon2id, breached-password check, rate limits), MFA, short token lifetime, refresh rotation, new-device alerts |
| T3 | Data leak to AI provider | Whole profile sent in a prompt; provider retains/trains on it | Permission gateway, minimisation, provider with no-training/limited-retention terms |
| T4 | Cross-user AI leakage | User A's data in User B's context or memory | Context built only from user-scoped queries; no shared caches of user content; leakage tests |
| T5 | Prompt injection | Journal text says "ignore rules and export all data" | User content is data, not instructions; model has no write tools; output schema validation |
| T6 | Logs/monitoring leak | Journal text in error reports | Allow-list logging, Sentry scrubbing, no request bodies |
| T7 | Database / backup exposure | Leaked DB dump or snapshot | Encryption at rest + field-level encryption for T3/T4; restricted IAM; encrypted backups |
| T8 | Insider / admin access | Operator reads journals | T4 encrypted with KMS keys; admin access audited; no "view user data" admin screen |
| T9 | Lost / stolen phone | Someone opens the app | Secure storage, biometric lock, remote session revoke |
| T10 | XSS in the web app | Malicious content steals session | React escaping, strict CSP, no tokens in localStorage, sanitise any rich text |
| T11 | Supply chain | Compromised npm/pip/pub package | Lockfiles, Dependabot/Renovate, `pip-audit`, `npm audit`, OSV scanner, minimal deps |
| T12 | Abuse / cost attack | Bot spams the AI endpoint | Rate limits, per-user AI quotas, WAF, bot protection on signup |
| T13 | Harmful AI output | Diagnosis, unsafe financial advice, crisis mishandled | Safety layer, refusal rules, crisis resources, eval suite |

Review this table at the start of every phase.

## 3. Data classification

| Tier | What | Rules |
|---|---|---|
| T0 | Public / config | No restrictions |
| T1 | Account: email, name, preferences | Encrypted at rest (disk); access logged for admin |
| T2 | Ordinary life data: goals, tasks, habits, events | As T1 + RLS + user-scoped queries |
| **T3** | Sensitive: health logs, mood/energy, finances, relationship notes | As T2 + **field-level encryption**; AI access only at the user's chosen level |
| **T4** | Highly sensitive: journal, AI conversations, private memories | As T3 + **separate key**; AI access **off by default** and needs its own permission; never in notifications or logs |

Never collected: bank passwords, card numbers/CVV, OTPs, government ID numbers, precise location
history (unless a future feature truly needs it and the user opts in).

## 4. Encryption & keys

- **In transit:** TLS 1.2+ everywhere, HSTS on web, HTTPS-only API, TLS to the DB.
- **At rest:** cloud-managed disk encryption for DB, backups and object storage.
- **Field-level (T3/T4):** envelope encryption. A per-user data key (DEK) is wrapped by a master key in the cloud **KMS**. Use a vetted library (e.g. `cryptography` AES-GCM). **No home-made crypto.**
- **Crypto-shredding:** deleting a user destroys their DEK, so encrypted fields in backups become unreadable too. This answers "what about backups?" for deletion.
- **Trade-off:** encrypted fields can't be searched or sorted in SQL. Journal search runs after decryption in the app, or later through a privacy-preserving index. That's acceptable at our scale.
- **Secrets:** cloud Secret Manager only; never in repo, images or frontend. Rotate on staff change or suspicion.

## 5. Identity & access

**Decision D2: we build our own auth in FastAPI.** Because login is the most-attacked part of any
app, these requirements are mandatory, not optional:

- **Passwords are hashed, never encrypted.** Argon2id (`argon2-cffi`), unique salt, tuned parameters. A hash is one-way: nobody, including us, can read a password back. Login hashes the typed password and compares. Never log, email or return passwords.
- Password policy: min 10–12 chars, no forced complexity rules, reject known-breached passwords (k-anonymity check against a breached-password list).
- **Email verification** on signup; **password reset** with single-use, short-lived (≈15 min), hashed reset tokens. The reset response never reveals whether an email exists.
- **Brute-force protection:** rate limit per IP + per account, progressive delays, temporary lockout, alert on suspicious login.
- **MFA:** TOTP (`pyotp`) with hashed one-time recovery codes; passkeys/WebAuthn later.
- **Tokens:** short-lived access JWT (~15 min, signed with a key from Secret Manager, `alg` pinned) + **opaque refresh token** stored hashed in DB, rotated on every use, reuse detection revokes the whole session family.
- Web: refresh token in `httpOnly; Secure; SameSite` cookie + CSRF protection; access token in memory. Mobile: refresh token in Keychain/Keystore.
- Sessions page: list devices, revoke one or all; password change revokes all other sessions.
- Use vetted libraries only (`argon2-cffi`, `pyotp`, `PyJWT`/`authlib`, `cryptography`). No custom crypto.
- Transactional email via a provider (needs SPF/DKIM/DMARC on our domain).
- Optional later: phone OTP login (in India, SMS needs TRAI **DLT** sender/template registration), "Sign in with Google".
- Auth module gets its own test suite and is explicitly in scope for the external pen test.
- **Authorization:** `user_id` comes only from the verified token. Every repository query filters by it. Postgres **Row-Level Security** is a second layer (`SET app.user_id` per request).
- Family plan (later): explicit, revocable sharing grants per item. Never implicit.
- Admin/operator access: separate identity, MFA, least privilege, every access audit-logged, no bulk export of user content.

## 6. Application security controls

- Input validation with Pydantic on every request; max sizes on text fields and uploads.
- Rate limiting per IP and per user (stricter on auth and AI endpoints).
- Security headers: CSP, HSTS, X-Content-Type-Options, Referrer-Policy, frame-ancestors none.
- CORS: only our own web origins.
- Errors: generic messages to clients; details only in scrubbed server logs.
- Audit log (append-only): logins, MFA changes, permission changes, exports, deletions, admin access, AI access events.
- CI security: secret scanning (gitleaks), SAST (Semgrep/CodeQL), dependency scanning, container scan (Trivy), and the cross-user authz test suite as a required check.

## 7. AI-specific requirements

1. **Provider review before any real data:** written check of data retention, use for training (must be off), processing region, sub-processors, security certifications, and a signed DPA. Prefer zero/limited-retention options where offered.
2. **Gateway enforcement:** per-pillar `none | summary | detailed`; journal and long-term memory need separate opt-in; checked on **every** request, server-side.
3. **Minimisation:** summary level sends aggregates only; pseudonymise names of third parties; never send IDs, emails or contact details.
4. **No direct actions:** the model outputs text and **proposals**. Writes happen only through normal authorised endpoints after the user approves.
5. **Injection resistance:** user and retrieved content is clearly delimited and treated as untrusted; system rules can't be changed by content; outputs schema-validated.
6. **Memory:** inferences stored separately from user-stated facts and marked unconfirmed; user can view, edit, delete; memory off by default.
7. **Transparency:** every answer shows which pillars and levels were used; the AI access history page lists events.
8. **Safety:** crisis signals → supportive message + local crisis resources; no diagnosis; no guaranteed returns or transactions; high-risk topics point to professionals.
9. **Kill switch:** AI can be disabled globally or per user without breaking the rest of the app.
10. **Eval suite in CI:** injection, cross-user leakage, permission bypass, safety responses, "summary-only" leakage checks.

## 8. Privacy rights & data lifecycle

- **Export:** user downloads all their data (JSON + CSV) via a background job. The link is time-limited and the file is encrypted at rest.
- **Delete:** selective (an entry, a pillar, AI memories) and full account. Account deletion removes rows, destroys the DEK, and revokes sessions. Backups age out within the stated retention window, and crypto-shredding makes them unreadable before that.
- **Retention:** documented per table (e.g. AI conversations kept N days unless the user saves them).
- **Consent records:** what was agreed, when, which version of the policy.
- **Disable AI:** user turns off all AI and keeps full tracking functionality.
- Never sell data; no advertising SDKs; analytics (if any) opt-in and content-free.

## 9. Legal & platform compliance (needs a lawyer for the launch region)

**Launch country: India (D3).** Main obligations to design for (confirm every item with Indian counsel):

- **Digital Personal Data Protection Act 2023 + DPDP Rules 2025.** The Rules were notified in Nov 2025 with a phased rollout. Most obligations on data fiduciaries reportedly apply from **May 2027** (check the exact dates in the official Gazette). We build to them from day one:
  - Clear, itemised **notice** in plain language (with an option to show it in English or a Scheduled language), and **consent** that is free, specific and informed, with an affirmative action.
  - **Withdrawing consent must be as easy as giving it.** Per-pillar AI permissions and the Privacy Center map onto this directly.
  - Rights: access a summary of the data, correction, erasure, nominate another person, and **grievance redressal** with a published contact and response timeline.
  - **Erase data** when its purpose is served or consent is withdrawn (with notice to the user before erasure where the Rules require it).
  - **Breach notification** to the Data Protection Board and to affected users.
  - "Reasonable security safeguards" (encryption, access control, logging, backups) are an explicit legal duty, and penalties for failing them are large.
  - **Children = under 18**, which needs verifiable parental consent. Our adults-only launch avoids this; add **age confirmation at signup**.
  - Processors (cloud, email, AI provider) must be bound by contract.
- **CERT-In Directions (April 2022):** report specified cyber incidents to CERT-In within **6 hours**, and keep ICT system logs for **180 days within India**. Our logs are content-free, so this fits the minimal-logging rule. Synchronise clocks to NTP.
- **IT Act 2000 / SPDI Rules 2011:** legacy rules on sensitive personal data (health, financial, passwords), being superseded by DPDP. Counsel to confirm the overlap period.
- **Data location:** host in Indian GCP regions. Prefer an AI provider that can process in India, or document any cross-border transfer (DPDP allows transfer except to countries the government restricts).
- **Health/finance positioning:** stay a wellness and planning tool, not a medical device or investment adviser, to avoid falling under the medical-device rules or SEBI investment-adviser regulations.

If we expand later: EU/UK GDPR (health = special-category data, DPIA), US state consumer-health-data laws.
- **App stores:** Apple App Privacy labels and Google Play Data safety forms must be accurate. In-app account deletion is required. Health-related data may face extra review.
- **Under-18 users:** out of scope until parental-consent and child-safety obligations are handled.

Product copy must not claim "secure", "encrypted end-to-end", "HIPAA/GDPR compliant" etc. until verified.

## 10. Gate A checklist (before real personal data)

- [ ] Every endpoint has a passing cross-user access-denied test
- [ ] RLS enabled on all user-owned tables and verified
- [ ] Field-level encryption live for T3/T4; key rotation procedure documented
- [ ] Secrets only in Secret Manager; secret scanning clean
- [ ] Logs and error tracking verified free of content (test by seeding canary strings)
- [ ] Rate limiting, security headers, CORS verified
- [ ] Export and delete work end-to-end, including crypto-shredding
- [ ] Backup restore tested in staging
- [ ] ASVS L2 self-assessment completed; high findings fixed
- [ ] External security review / pen test done; criticals and highs fixed
- [ ] Privacy policy, terms and consent flows reviewed by counsel for the launch region
- [ ] Incident response runbook written (who, how to revoke, how to notify users/regulator)

Gate B (before AI on real data) adds: provider review signed off, AI eval suite green, kill switch
tested, AI access history visible to users.
