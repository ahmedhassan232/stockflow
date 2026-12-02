# VM deployment using Neon

This is a **draft, standalone** deployment for a VM. It does not deploy anything by itself and does not modify Vercel Production or Neon. Review the migration and take a Neon backup/snapshot before first use.

## Architecture

- React stays on Vercel.
- FastAPI, Redis, Celery worker and one Celery Beat run in Docker on the VM.
- PostgreSQL is external Neon: `stockflow`, runtime role `stockflow_app`, migration role `stockflow_owner`.
- Caddy terminates TLS automatically. Only ports 80/443 are published; API 8000 and Redis 6379 remain unexposed.
- The Compose file has no local PostgreSQL service.

## VM and DNS

A VM in the current Oracle Cloud Always Free allocation is a candidate (limits and regional capacity can change). Confirm the VM is eligible for Always Free before provisioning. Do not use paid resources or trial credits for this plan.

1. Create a Linux VM only after approving the provider, region, domain and free-tier eligibility.
2. Set the VM's public IPv4 address in the DNS A record for the API hostname. Do not add a stale AAAA record.
3. Allow SSH only from a trusted source IP, and TCP 80/443 from the Internet. Do not open 8000, 6379 or PostgreSQL ports.
4. Install Docker Engine and the Compose plugin using the official instructions for the VM's OS.

## Neon and application environment

1. Copy `.env.neon.example` to `.env.neon`.
2. Replace every placeholder. Use Neon connection URLs for database `stockflow`; runtime `DATABASE_URL` must use `stockflow_app` and the pooler endpoint, while `MIGRATION_DATABASE_URL` must use `stockflow_owner` and the direct endpoint.
3. URL-encode reserved characters in database passwords. The Redis password should be URL-safe (letters/numbers/underscore/hyphen only).
4. Generate a strong JWT secret. Keep `.env.neon` out of Git.
5. Set `FRONTEND_URL` to the Vercel Production origin and `CORS_ORIGINS` to an explicit allowlist. Add a Preview origin only while testing that Preview.
6. Use a verified email sender and replace the Resend placeholders.

## Validate and start

Run from the repository root:

```bash
cp .env.neon.example .env.neon
docker compose --env-file .env.neon -f docker-compose.neon.yml config -q
# Review the configuration, URLs (without sharing them), and migration before proceeding.
docker compose --env-file .env.neon -f docker-compose.neon.yml up -d --build
```

The `migrate` service runs Alembic using `MIGRATION_DATABASE_URL`. **Do not run it against the production Neon branch without reviewing the pending migration and confirming a backup.**

## TLS and API

Caddy obtains and renews TLS automatically when the API hostname resolves to this VM and ports 80/443 are reachable.

After the API is deployed and tested, update the `/api/:path*` rewrite in `frontend/vercel.json` to:

```json
{ "source": "/api/:path*", "destination": "https://api.example.com/api/:path*" }
```

Replace the example host with the actual API domain. Do not change Vercel Production until the backend is verified.

## Verification checklist

- [ ] VM is confirmed Always Free and firewall rules are reviewed.
- [ ] Neon backup/snapshot exists and pending migration has been reviewed.
- [ ] `/api/v1/health/live` returns success.
- [ ] `/api/v1/health/ready` reports PostgreSQL, Redis and Alembic revision healthy.
- [ ] A real API request (first in a Preview/test account) succeeds through the Vercel rewrite.
- [ ] CORS/Origin and refresh-cookie flow are tested.
- [ ] Celery worker heartbeat and one task are tested; only one Beat instance is running.
- [ ] Production rewrite is changed only after explicit approval and successful tests.
