# ADR-002: Authenticate guests with one API key per guest

Status: Proposed. The architect's G2 approval accepts it. When a later record replaces it, the status becomes "Superseded by ADR-<nnn>".
Date: 2026-12-02 · Intent: INT-20261202-0f79 · Shapes: TDD-7, TDD-12

## Context
NI-1 (`nfr-input.md`) requires every API route to be authenticated. The architect answered D-Q1 with "adopt an API key strategy. For development, use mocked data stored on sqlite." REQ-5 (cruise dates) and REQ-7 (one reservation per night) both need to know which guest is asking (requirements A1). Today the service has no authentication at all (`src/server.js`).

## Decision
Each guest has their own API key, sent in the `x-api-key` header. The service keeps only the SHA-256 hash of each key in the `api_keys` table, mapped to `guest_id`, with a `revoked_at` column. On every `POST /dining/reservations` it hashes the presented key and looks it up. The guest identity used by every rule comes from that row and never from the request body. A missing, unknown or revoked key gets `401`. In development, keys are mocked: they are supplied in the `RESERVATIONS_DEV_API_KEYS` environment variable and hashed into SQLite at start-up.

## Alternatives considered
- One shared API key for the guest app, with the guest id in a header or the body: anyone holding the app's key could book as any guest, so REQ-5 and REQ-7 could not be trusted.
- Signed bearer tokens (OIDC/JWT) from a guest identity provider: stronger and short-lived, but the architect chose an API-key strategy, and no identity provider is available yet.

## Consequences
- Easier: simple to build and test on SQLite with mocked data; each key can be revoked on its own.
- Harder: an API key is a long-lived secret on the phone, so a leaked key lets its holder act as that guest until it is revoked. Key issuance to the guest app is not designed yet and is needed before production.
- Follow-on: a production key source or identity provider plugs in behind `authenticate(req)` in `src/auth.js`. If the architect meant one shared app key, this record is superseded and the guest identity question (A1) reopens.

## Supersedes
None.
