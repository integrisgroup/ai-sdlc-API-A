# ADR-002: Guest identity from a verified bearer JWT, owner is the token's `sub`

Status: Superseded by ADR-004.
Date: 2026-12-03 · Intent: INT-20261203-909a · Shapes: TDD-5, TDD-6

## Context
The architect's NFR input (`nfr-input.md`) says "All API routes must be authenticated". REQ-10 says a guest acts only on reservations they made, and AC-10.1 / AC-10.2 need two guests to be told apart "in the way the design decides" (OQ-10). The attached repository has no authentication, no guest, cabin or booking concept, and no runtime dependencies (`package.json`). Which identity provider issues credentials to the guest mobile app is not known (question Q1 to the solution architect). The guardrail is "Must use NodeJS".

## Decision
Every reservation request must carry `Authorization: Bearer <JWT>`. accel-api verifies the token with the `jose` library (`jwtVerify`), never with hand-written signature code: algorithms allow-listed to RS256 and ES256 (`none` and HS* refused); keys from `RESERVATIONS_AUTH_JWKS` (a local JWKS document, so verification works without network at sea) or, when set instead, `RESERVATIONS_AUTH_JWKS_URL` (remote JWKS with `jose`'s caching); `iss` must equal `RESERVATIONS_AUTH_ISSUER`; `aud` must contain `RESERVATIONS_AUTH_AUDIENCE`; `exp` and `nbf` checked with a 60 s clock tolerance. The guest identifier is the `sub` claim, stored as `ownerId` on each reservation and never returned in responses. A missing, malformed or failed token gets `401` with `WWW-Authenticate: Bearer`. The process refuses to start if the reservations auth configuration is absent, so the reservation routes can never run unauthenticated.

## Alternatives considered
- Cabin or booking number sent by the app as a header: not a credential; any guest could act as any other, so REQ-10 would not hold.
- Opaque tokens checked by an introspection call per request: a network dependency on every call to a provider endpoint not yet known; fragile at sea.
- Hand-written verification on `node:crypto`: avoids one dependency, but custom signature and claim checking is an avoidable security risk, and the design already takes runtime dependencies (TDD-10).
- API keys per app install: no guest identity, so no ownership.

## Consequences
Easier: ownership is a string compare on `sub`; tests mint tokens with `jose` and a key pair generated per run. Harder: accel-api depends on an identity provider issuing JWTs with a stable `sub` to the guest app, which is not yet named; a new runtime dependency (`jose`) must be installed in CI and the image (see spec, Dependency impact, Q4). Follow-on: the architect names the issuer, audience, algorithm and key source; the story implementing TDD-5 carries it.

## Supersedes
None.
