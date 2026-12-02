# Incident — 502 on login (Kong lost host port after Docker restart)

**Date:** 2026-12-02
**Impact:** App login broke with `HTTP 502` on `auth/v1/token`, `rest/v1/rpc/sso_for_email`, and `auth/v1/otp`. The web app served by `https://notes.giscop.com` could not sign in.

## Root cause

The Cloudflare tunnel for `notes.giscop.com` terminates on the local Supabase stack's API gateway (`supabase_kong_murmur`, host port `54321`). After a Docker Desktop engine restart, Kong's **live host port publish dropped** even though its container config still declared `8000->54321`:

- `docker port supabase_kong_murmur` → empty (port not published)
- `curl http://localhost:54321/...` → connection refused (`HTTP=000`)
- the tunnel, targeting that port, returned `502` for every auth/rest call

This is a Docker Desktop port-forwarder glitch under heavy load (115+ containers), not a configuration or code defect — neither the app nor the functions were at fault.

## Fix

```powershell
docker restart supabase_kong_murmur
```

This re-registered the port publish (`8000/tcp -> 0.0.0.0:54321`). Verified end-to-end afterward:

| Endpoint | After |
|---|---|
| `auth/v1/health` | 200 (GoTrue) |
| `rest/v1/rpc/sso_for_email` | 400 (reached PostgREST) |
| `auth/v1/otp` | 400 (reached GoTrue) |
| `auth/v1/token?grant_type=refresh_token` | 400 (reached GoTrue) |

The `400`s are GoTrue/PostgREST responses, not gateway `502`s — proving the chain (tunnel → Kong → auth/rest) is healthy.

## Follow-up: reconciled migration tracking

While triaging, the local DB was found to be **drifted** relative to the Supabase CLI tracker: `supabase_migrations.schema_migrations` had 18 rows against 24 migration files, so a plain `supabase start` (or `migration up`) would re-apply migrations that already exist and fail with `relation ... already exists`.

Every one of the 6 untracked migrations was verified to already exist in the DB (tables + columns confirmed), then recorded via:

```sql
INSERT INTO supabase_migrations.schema_migrations (version, name, statements)
VALUES ... ON CONFLICT (version) DO NOTHING;
```

Tracker now holds **24/24**. `supabase start` is therefore safe to use as a recovery command going forward.

## Recovery runbook

If `notes.giscop.com` returns 502 again after a Docker Desktop restart:

1. Fast: `docker restart supabase_kong_murmur`, confirm `docker port supabase_kong_murmur` shows `8000/tcp -> 0.0.0.0:54321`, then `curl https://notes.giscop.com/auth/v1/health` → expect 200.
2. Cleaner (now safe): `supabase stop` then `supabase start`. The migration tracker is reconciled, so `start` won't re-apply existing migrations.

Do **not** run `supabase db reset` or `supabase migration up` against this stack unless a full DB rebuild is intended — the local schema is built from a drifted `db push` history.

## Known non-critical gaps (not blocking login)

- `supabase_vector_murmur` is crash-looping (pgvector; unused — no embeddings are implemented).
- `supabase_imgproxy_murmur` and `supabase_pooler_murmur` are stopped (image resizing and connection pooler; optional).
