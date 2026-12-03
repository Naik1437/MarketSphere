# MarketSphere

Multi-Vendor Commerce, Inventory & Order Platform.

> **Status (3 December 2026):** Integrated multi-role commerce application with implemented catalog, inventory, orders, checkout, returns and warehouse/support workflows. The automated assessment verifier and local container tests provide evidence; remaining external-provider and deployment gaps are listed below.

## Evaluator verification

- **Verified baseline:** [GitHub Actions run 46195460365](https://github.com/Naik1437/MarketSphere/actions/runs/46195460365) passed on commit `45d1901`.
- **Current checks:** [GitHub Actions](https://github.com/Naik1437/MarketSphere/actions).
- CI passed frontend, API, Python, security, browser, integrated assessment runtime and GHCR image publishing jobs. GitHub staging/production deploy jobs were skipped; do not treat image publication as a live release.
- On 3 December the public storefront, API health (database and Redis) and Python health all returned HTTP 200. The background worker has local evidence only, as detailed below.
- [Final submission checklist](docs/FINAL_SUBMISSION_CHECKLIST.md) records the assessment evidence and remaining boundaries.

## Architecture Overview

| Service | Stack | Port | Network |
| --- | --- | --- | --- |
| `web` | Next.js App Router, TypeScript, Tailwind CSS, TanStack Query | `3000` | `frontend_net`, `backend_net` |
| `api` | Express, TypeScript, Prisma, Zod, BullMQ | `4000` | `backend_net`, `data_net` |
| `worker` | BullMQ worker (`apps/api/dist/worker.js`) | — | `data_net` |
| `python-engine` | Python 3.11, FastAPI, Pydantic, pytest | `8000` | `backend_net` |
| `postgres` | PostgreSQL 16 (`postgres:16-alpine`) | internal (`5432`) | `data_net` (internal) |
| `redis` | Redis 7 (`redis:7-alpine`) | internal (`6379`) | `data_net` (internal) |

## Prerequisites

- Node.js `22+`
- Python `3.11+`
- Docker & Docker Compose

## Quick Start (Docker Compose)

1. Copy the example environment file:
   ```bash
   cp .env.example .env
   ```
2. Validate and start all services:
   ```bash
   docker compose config -q
   docker compose up -d --build
   ```
3. Verify health endpoints:
   - Frontend: `http://localhost:3000/api/health`
   - Express API (includes DB + Redis checks): `http://localhost:4000/health`
   - Python FastAPI Engine: `http://localhost:8000/health`

## Local Development Checks

- **Web**: `cd apps/web && npm install && npm run typecheck && npm run build`
- **API**: `cd apps/api && npm install && npx prisma generate && npm run typecheck && npm run build`
- **Python Engine**: `cd services/python-engine && pip install -r requirements.txt && pytest`

## Final assessment verification

Run the isolated verification batch from PowerShell. It uses a separate Compose project and leaves the existing demonstration project untouched:

```powershell
.\deploy\scripts\final-assessment-verify.ps1
```

Use `-Cleanup` only for the isolated project created by that command. The script captures API incident tests, Playwright workflows, service logs, health samples, database state, and a PostgreSQL backup under `docs/evidence/runtime-*`.

For a deployed host, publish the GHCR images, set `IMAGE_OWNER` and `IMAGE_TAG`, then run `deploy/scripts/deploy.sh <tag>`. Configure the `staging` and `production` GitHub environments with SSH secrets and required reviewers; these external credentials are not stored in this repository.

## Security & Secrets

- Never commit `.env` or real credentials.
- PostgreSQL and Redis are attached only to the internal `data_net` bridge network and are not published to host ports.

## Local Demo Accounts & Password Initialization

The idempotent seed script (`apps/api/prisma/seed.ts`) initializes 7 demo accounts across all 5 roles:

| Role | Email(s) |
| --- | --- |
| `CUSTOMER` | `customer1@marketsphere.local`, `customer2@marketsphere.local` |
| `SELLER` | `seller1@marketsphere.local`, `seller2@marketsphere.local` |
| `WAREHOUSE_OPERATOR` | `warehouse@marketsphere.local` |
| `SUPPORT_AGENT` | `support@marketsphere.local` |
| `ADMIN` | `admin@marketsphere.local` |

- Set `DEMO_SEED_PASSWORD` in your local `.env` (see `.env.example` for the local-only placeholder `DemoPass!2026`), then run:
  ```bash
  docker compose exec -T api npx prisma db seed
  ```

## Auth & Scope API Routes (`/api/v1/auth`)

- `POST /api/v1/auth/login`
- `POST /api/v1/auth/refresh` (with token rotation & reuse detection)
- `POST /api/v1/auth/logout`
- `GET /api/v1/auth/me`
- `GET /api/v1/auth/admin-check`, `GET /api/v1/auth/warehouse-check`, `GET /api/v1/auth/support-check`
- `GET /api/v1/auth/sellers/:sellerId/scope`, `GET /api/v1/auth/customers/:customerId/scope`
## Final assessment submission

See `docs/FINAL_SUBMISSION_CHECKLIST.md` for the evidence map, external configuration blockers, and evaluator demonstration sequence. Runtime incident and restore claims require the CI `assessment-runtime-evidence` artifact; local simulation mode is not presented as external-provider success.

### Live deployment and verification

- Storefront: https://marketsphere-eta.vercel.app
- API: https://marketsphere-api-three.vercel.app/health
- Python engine: https://marketsphere-python-engine.vercel.app/health

On 29 November 2026 (India time), a synthetic customer checkout returned HTTP 201; the Python production request log recorded a successful pricing POST during that checkout. The storefront requested recommendations from the Python service successfully. The user subsequently reported manual local verification of all six Docker containers and BullMQ reservation expiry: PostgreSQL contained 58 `EXPIRED` reservations, and `StockLedger` showed positive `RELEASE` movements with expiry idempotency keys approximately 15 minutes after reservation. Earlier transaction timeout and lock errors were followed by successful processing. These observations were supplied by the user and were not independently rerun in this workspace. The worker is verified locally, not deployed remotely. See `docs/FINAL_SUBMISSION_CHECKLIST.md` for the recording sequence and other evidence boundaries.
