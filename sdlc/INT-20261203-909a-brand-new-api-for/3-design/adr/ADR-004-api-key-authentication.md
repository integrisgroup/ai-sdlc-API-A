# ADR-004: API keys managed by accel-api identify guests and callers; a guest key's principal owns the reservation

Status: Proposed. The architect's G2 approval accepts it. When a later record replaces it, the status becomes "Superseded by ADR-<nnn>".
Date: 2026-12-03 · Intent: INT-20261203-909a · Shapes: TDD-5, TDD-6, TDD-12, TDD-13

## Context
Two inputs require authentication and guest identity:
- The architect's NFR input says "All API routes must be authenticated" (NI-1).
- REQ-10 says a guest acts only on reservations they made. AC-10.1 and AC-10.2 need two guests to be told apart.

ADR-002 proposed bearer JWTs from an identity provider. Asked which provider issues guest credentials (design Q1), the architect answered: "use an API key management initially for the users". The architect also chose in-memory storage for this increment (Q3).

The repository has no credentials, guest concept or identity integration today. The guardrail is "Must use NodeJS".

## Decision

**Credential.** Every request carries an API key in the `X-API-Key` header.
- Format: `ak.<keyId>.<secret>`. The separator `.` is never in the base64url alphabet. A key must split into exactly three parts.
  - `keyId`: exactly 12 base64url characters (9 random bytes), the lookup key.
  - `secret`: exactly 43 base64url characters (32 random bytes from `crypto.randomBytes`).

**Registry.**
- Location: a JSON registry file named by `ACCEL_API_KEYS_FILE`, loaded into memory at start-up.
- Each entry holds:
  - `keyId`
  - `secretHash`: hex SHA-256 of the secret. The secret itself is never stored.
  - `principalId`: for guest keys, an opaque guest identifier (a UUID unless the operator gives one) assigned when the key is issued.
  - `scopes`: a subset of `reservations`, `tasks` and `health`.
  - `status`: `active` or `revoked`.
  - `createdAt`
- Storage: the file sits on a volume mounted into every running instance. It is readable by the service user and writable only by operators.
- Reload: the file is reloaded on `SIGHUP` without a restart, so revoking or adding a key does not lose in-memory reservations. During a release, every instance (both colours) is signalled.

**Verification.**
1. Parse the key.
2. Look up `keyId` (constant time per lookup).
3. Compare SHA-256 hashes with `crypto.timingSafeEqual`.
4. Require `status: active`.

A missing, malformed, unknown, revoked or mismatching key gets `401 UNAUTHENTICATED` with `WWW-Authenticate: ApiKey realm="accel-api"`. All these cases send the same body.

**Authorization by scope.** This is a least-privilege choice of this design (spec NFR-7), not part of the architect's answer.
- Reservation routes need `reservations`.
- `/tasks` needs `tasks`.
- `/healthz` needs `health`.
- `OPTIONS` on non-reservation paths needs any valid key.
- An authenticated key without the scope gets `403 FORBIDDEN`.

**Ownership.** On a reservation, `ownerId` is the key's `principalId`. It is never returned in a response.

**Management.**
- Keys are issued and revoked by operators with a Node CLI, `scripts/api-keys.js`, which ships in the image:
  - `issue --scopes <list> [--principal <id>]` prints the full key once and writes the hashed entry. It generates a UUID principal when none is given.
  - `revoke --key-id <id>` marks the entry revoked.
  - `list` prints the entries without hashes.
- There are no HTTP management routes, because staff and other systems are out of scope.

**Start-up.** The process refuses to start without a readable registry, so no route can run unauthenticated.

## Alternatives considered
- **Bearer JWT from an identity provider (ADR-002):** no provider is available, and the architect chose API keys for now.
- **Plaintext keys in configuration:** anyone who reads the configuration could act as any guest. Storing only hashes avoids that.
- **bcrypt or scrypt hashes:** built for low-entropy passwords. Keys carry 256 bits of randomness, so SHA-256 is enough and keeps every request cheap.
- **Keys kept in a database:** the architect chose in-memory storage for this increment (Q3). A file loaded into memory and reloaded on `SIGHUP` fits that choice.
- **One shared key for the mobile app:** no guest identity, so REQ-10 could not hold.

## Consequences
**Easier:** no new runtime dependency (`node:crypto` only); tests build a registry in process; revocation needs no restart.

**Harder:**
- An API key is a long-lived bearer secret held on the guest's device. If it leaks, anyone can use it until it is revoked; there is no expiry or rotation flow.
- How a key reaches each guest's app is outside this design (see spec, Risks).
- Key issuing is manual.

**Follow-on:**
- Moving to an identity provider later replaces this record. `principalId` would then map from a token claim, and the TDD-6 ownership logic stays the same.
- The stories implementing TDD-5 and TDD-13 carry this decision.

## Supersedes
ADR-002. It used bearer JWTs verified against an identity provider. This record replaces them with API keys that accel-api manages, following the architect's answer to Q1.
