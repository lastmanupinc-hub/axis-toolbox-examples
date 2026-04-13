# PAI'D — Payments Intelligence + Trust Fabric Marketplace

## What This Is

PAI'D is **two systems in one repo**:

1. **PAID** — an end-to-end payment processing platform (buyer → PAID → seller) with orchestration, ledger, reconciliation, provider routing, settlement, and merchant/operator dashboards.
2. **Trust Fabric** — a repair-to-certify fintech software marketplace. Most fintech products stall between prototype and production. Trust Fabric ingests broken repos, diagnoses them forensically, generates repair plans, guides patches, retests, and certifies — or tells investors exactly why it can't be certified.

PAID handles money. Trust Fabric handles trust. They share an API backend and authentication layer.

---

## Verified State (2026-03-31)

> Source: `CANONICAL_COUNTS.yaml` · Commit `04edb4d` · All numbers verified via `go test -v ./...` and file counts against live codebase.

| Metric | Value |
|--------|-------|
| Go source files | 601 |
| Go test files | 389 |
| Go tests passing | 6,906 (97 packages, 0 failures) |
| Frontend tests passing | 345 (35 files, 0 failures) |
| **Total tests** | **7,251** |
| SQL migrations | 125 |
| HTTP routes registered | 689 |
| Provider adapters | 8 (all dual-mode) |
| Trust Fabric packages | 63 |
| Total commits | 434 |
| HEAD | `04edb4d` |

These numbers are governed by `CANONICAL_COUNTS.yaml`. If any doc disagrees, that doc is stale.

---

## Repository Structure

| Path | Role |
|------|------|
| `go-backend/` | Go production server — payment orchestration, ledger, providers, Trust Fabric API, all persistence |
| `frontend/` | SvelteKit merchant/admin dashboard, buyer checkout, POS |
| `docs/` | Public site, pilot materials, pitch deck |
| `scripts/` | Bootstrap, dry run, local run, ROI report |
| `src/` | TypeScript domain model specifications — design-time reference (not runtime) |
| `archive/` | Archived artifacts (old snapshots, previous TF frontend) |

### Dual-Entrypoint Topology

| Surface | Domain | Audiences |
|---------|--------|-----------|
| PAID Web | `paid.jonathanarvay.com` | Merchants, admins, buyers (checkout) |
| Trust Fabric Web | `tf.jonathanarvay.com` | Builders, reviewers, buyers, investors |
| Shared API | `api.paid.jonathanarvay.com` | Both frontends via `/v1/*` and `/v1/trust-fabric/*` |

---

## Architecture

Domain-driven design with explicit state management, immutable financial events, and SHA-256 hash-chained audit trails.

### Core Layers

| Layer | Path | Contents |
|-------|------|----------|
| Domain Models | `internal/domain/models/` | PaymentIntent, FinancialEvent, Account, + 25 additional domain models |
| Engines | `internal/domain/engines/` | Orchestration, Ledger, Risk, Treasury, Shadow Kernel, Quote, Billing, Disputes, Vault, Geo Router, Payout |
| Platform | `internal/platform/` | AccountHolder, BalanceAccount, Transfer, Payout, Onboarding, Reserves, Verification, DCC, Capabilities, Splits |
| Trust Fabric | `internal/trustfabric/` | 63 packages: domain services + certification engine + marketplace ops + control plane |
| HTTP | `internal/http/handlers/` | 130 handler source files serving 689 routes |
| Middleware | `internal/http/middleware/` | Auth (cookie + API key), rate limiting, API versioning, scoped auth, CSRF |
| Store | `internal/store/` | GORM models + repositories (PostgreSQL), 125 migrations |
| Providers | `internal/provider/` | Stripe, PayPal, ClearBank, Plaid, Crypto, USDC, Dwolla, Binance |
| Audit | `internal/audit/` | 34 event types, SHA-256 hash chain, tamper detection, chain verification |
| Webhook | `internal/webhook/` | HMAC-SHA256 dispatch, persistent delivery queue, dead-letter, retry |
| Reconciliation | `internal/reconciliation/` | ReconciliationAuthority, 9 mismatch classifications, Merkle proofs |
| Fee | `internal/fee/` | Two-tier fee model, merchant-specific tiers, provider cost map |

### Provider Plugins (8 active)

| Provider | Rail | Implementation |
|----------|------|----------------|
| Stripe | Card | `stripe-go` v76, real API calls, webhook verification |
| PayPal | Card/Wallet | OAuth2, Orders API v2, authorize/capture/refund |
| ClearBank | UK FPS | Live FPS payments, statement sync |
| Plaid | Bank/ACH | Link flow, AES-256-GCM encrypted tokens, 6 REST endpoints |
| Crypto (Bitcoin) | Crypto | Watch-only, block-height ordering, reorg detection |
| USDC (Circle) | Stablecoin | Circle Platform API, paymentIntents + payouts |
| Dwolla | ACH | OAuth2, HMAC webhook verification, transfer management |
| Binance | Crypto/Exchange | Exchange integration, multi-asset support |

### Trust Fabric (63 packages)

Trust Fabric operates as a **repair-to-certify fintech software marketplace**.
Full vocabulary defined in `TRUST_FABRIC_GLOSSARY.md`.

#### The Repair Track — What Makes This Different

Most fintech products stall between prototype and production. The repair track is the only system that ingests a broken repo at any maturity level (L0+), diagnoses it forensically, and either fixes it to certification or produces an honest assessment of why it can't be certified.

**11-stage pipeline:** repo ingestion → false-completion detection → architecture reality map → frontend/backend contract diff → evidence bundle bootstrap → cleanup plan → quote → guided patch batches → retest & rescore → reviewer gate → certify or scope-limit

**Unique outputs:** finishability index (0.0–1.0), investor safety memo, repair scorecard, private-only stamp (when certification fails but the product is real)

#### Three Tracks

| Track | Entry condition | Output |
|-------|----------------|--------|
| **Repair** | Any repo, any state (L0+) | Trust Passport or private-only stamp + investor memo |
| **Certification** | Working product seeking listing | Trust Passport + marketplace listing |
| **Acquisition** | Buyer/investor evaluating purchase | Acquisition-ready stamp + due diligence bundle |

#### Maturity Levels

L0 Concept → L1 Prototype → L2 Sandbox → L3 Internal Pilot → L4 Partner Pilot → L5 Production → L6 Certified Platform

#### Triage vs. Certification

| | Triage | Certification |
|---|--------|---------------|
| **Speed** | Seconds (automated) | Days (evidence + human review) |
| **Method** | Keyword/score heuristics | Evidence collection + validation + reviewer sign-off |
| **Output** | Recommended track + score | Scope-bound Trust Passport |
| **Trust level** | Indicator (can be wrong) | Binding (evidence-backed, reviewer-signed) |
| **Hard-fail thresholds** | — | Security ≥4.3, Compliance ≥4.2, Testing ≥4.2, Reliability ≥4.1 |

#### Billing

One unit: **Fabric Credits (FC)**. Four pricing models: free audit, credits, fixed scope, royalty advance. Speed tiers: standard (1.0x), 72h (1.35x), 48h (1.6x), 24h (2.1x).

---

## Design Principles

- **Immutability**: Financial records are append-only. State changes create new events.
- **Explicit failure**: All operations return explicit success/failure. No silent failures.
- **Idempotency**: All mutations enforce idempotency keys at handler, engine, and repo levels.
- **Auditability**: Every financial mutation emits a hash-chained audit event.
- **Deterministic reconciliation**: Balance calculations are repeatable. Corruption = system failure.
- **Tenant isolation**: Handler domains enforce merchant-scoped queries.
- **Default deny**: Nothing is implied safe by presence. Publication, certification, and buyer exposure are explicit gates.
- **Repair before rejection**: Weak submissions enter a repair lane before dead-end rejection.
- **Scope-bound trust**: Every trust claim is attached to level, region, rail, customer type, and target outcome.

---

## Quick Start

```bash
cd go-backend
docker-compose up -d          # PostgreSQL 16 + Redis 7
go run cmd/api/main.go        # API server on :8080
```

```bash
go test ./...                  # Run all tests (6,906 Go tests, 97 packages, 0 failures)
```

### Trust Fabric Frontend

Moved to its own repo: `lastmanupinc-hub/trust-fabric` (deployed at `tf.jonathanarvay.com`).

### Merchant Frontend

```bash
cd frontend
npm install
npm run dev                    # Dev server on :5174
```

See `go-backend/PRODUCTION_README.md` for production deployment and full API documentation.

---

## Governing Documents

| File | Purpose |
|------|---------|
| `system_contract.yaml` | Constitutional runtime contract, quality policy, cognitive modes, constitutional document index |
| `ADMISSION_DOCTRINE.yaml` | Who gets in, what they must prove, who approves, refusal/renewal/revocation logic |
| `CONFLICT_OF_INTEREST.yaml` | Structural separation of Trust Fabric certification from PAI'D commerce |
| `CANONICAL_COUNTS.yaml` | **Single source of truth for all metrics** — auto-generated by `scripts/canonicalize.ps1` |
| `TRUST_FABRIC_GLOSSARY.md` | Compressed vocabulary for Trust Fabric (tracks, levels, goals, badges, billing) |
| `begin.yaml` | Session gate, move selector, MVP directive |
| `continuation.yaml` | Live state ledger, subsystem scorecards, execution queue |
| `REPO_SNAPSHOT.yaml` | Forensic 13-section repository state capture |
| `AUDIT_PROTOCOL.yaml` | Audit and certification protocol |
| `fintech_trust_fabric_build_spec_strict.yaml` | Trust Fabric technical build spec |
| `scripts/canonicalize.ps1` | Auto-canonicalization loop — regenerates truth files from live evidence |

---

## Honest Gaps

1. **Live provider sandbox verification** — all 8 providers dual-mode (real when API keys set, stub when absent). No CI step verifies real sandbox.
2. **Frontend CI** — disabled in this repo (TF frontend moved to own repo). Vitest runs locally, not in GitHub Actions.
3. **CD pipeline** — Render deploy is manual. No automated deploy-on-green.
4. **2FA enforcement** — infrastructure exists (handlers, pages, middleware) but temporarily disabled. Must restore before go-live.
5. **POS backend integration** — 22 POS frontend routes exist; backend handlers may rely on generic payment routes.
6. **Repair track UX** — backend pipeline complete (11 stages), frontend builder console not fully productized. This is the most differentiated feature and the highest-priority frontend gap.
7. **Cursor-based pagination** — offset pagination exists, no cursor-based.
8. **ML-based fraud detection** — rule-based scoring only.
