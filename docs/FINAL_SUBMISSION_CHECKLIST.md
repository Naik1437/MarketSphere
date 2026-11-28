# Final Submission Checklist

## Internal evidence

- A04: `apps/api/tests/auth-and-db.test.ts` covers five-role authentication, RBAC, ownership isolation, refresh rotation and database uniqueness.
- A05/A06: `services/python-engine/tests/` and API checkout/recommendation integration evidence cover deterministic pricing, normalization and recommendation fallback/history inputs.
- A07: `apps/api/tests/commerce.test.ts` and `regression.test.ts` cover last-item locking, expiry, inventory validation and shipment transitions.
- A12: CI artifacts must include API, Python, frontend and Playwright results.
- A13: OpenAPI/Postman parity is enforced by `apps/api/tests/contract-parity.test.ts`.
- A15: `deploy/scripts/final-assessment-verify.ps1` produces six scenario logs and backup/restore fingerprints; only CI artifacts count as runtime evidence.

## External configuration checklist

Required environment variables: `STRIPE_SECRET_KEY` (`sk_test_`), `SHIPPING_PROVIDER_URL`, `SHIPPING_PROVIDER_TOKEN`, `RESEND_API_KEY`, `EMAIL_FROM`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_STORAGE_BUCKET`, `STAGING_SSH_HOST`, `STAGING_SSH_USER`, `STAGING_SSH_KEY`, `PROD_SSH_HOST`, `PROD_SSH_USER`, `PROD_SSH_KEY`, `STAGING_SSH_KNOWN_HOSTS`, and `PROD_SSH_KNOWN_HOSTS`.

Deployment requires HTTPS certificates and DNS, private PostgreSQL and Redis, the worker process, health/metrics monitoring, persistent backup storage, verified restore access, and rollback approval. These require user-owned infrastructure or evaluator approval and are not claimed complete at ₹0.

## Demonstration sequence

1. Open https://marketsphere-eta.vercel.app and show the two catalog products. Open https://marketsphere-api-three.vercel.app/health and https://marketsphere-python-engine.vercel.app/health to show service health.
2. Log in as `customer1@marketsphere.local` using the synthetic demo password `DemoPass!2026`. Add a product to the cart, place a simulated order and show it on My Orders. This creates an order and changes inventory; do it only when demo data is available.
3. Log out and show the other seeded role workflows using `seller1@marketsphere.local`, `warehouse@marketsphere.local`, `support@marketsphere.local` and `admin@marketsphere.local`; their seed password is controlled by `DEMO_SEED_PASSWORD` and may differ from the local default.
4. Show the GitHub CI run and its `assessment-runtime-evidence` artifact, including incident logs and backup/restore fingerprints, if available. Describe payment and shipping simulation as simulation.
5. Show the local Docker containers, worker logs, expired reservation count and corresponding `StockLedger` release rows. Explain the earlier timeout and lock errors and the subsequent successful processing. Explain that the worker has been verified locally and needs a separate continuously running host for cloud expiry.

## Observed production evidence

On 29 November 2026 (India time), the public storefront loaded two products and the synthetic customer checkout returned HTTP 201. A Vercel request log for `marketsphere-python-engine` recorded `POST /api/v1/pricing/calculate` HTTP 200 at 21:27:32 UTC, during that checkout; the browser reached My Orders immediately afterward. This is correlated service evidence, not a transaction-level trace. The storefront also made an HTTP 200 request to the Python recommendations endpoint, and the API recommendations response used `cold_start_popularity` rather than `db_fallback`.

The user reported a subsequent manual local Docker verification: all six containers were running, the BullMQ worker processed reservation expiry, PostgreSQL contained 58 `EXPIRED` reservations, and `StockLedger` showed positive `RELEASE` movements with expiry idempotency keys approximately 15 minutes after reservation. Earlier transaction timeout and lock errors were followed by successful processing. This is user-reported local evidence; the assistant did not independently inspect the logs or database. Existing test coverage and CI artifacts must not be presented as that local execution. The worker has not been deployed or verified remotely.
