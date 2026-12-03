# ADR-003: Reservations API as its own contract in accel-api, with the Tasks API moving to 2.0.0 so that every route is authenticated

Status: Proposed. The architect's G2 approval accepts it. When a later record replaces it, the status becomes "Superseded by ADR-<nnn>".
Date: 2026-12-03 · Intent: INT-20261203-909a · Shapes: TDD-1, TDD-2, TDD-12

## Context
The product owner asked for a "brand new API" so that guests can create, view, change and cancel dinner reservations (REQ-1 to REQ-10). Only one repository is attached. It holds `src/server.js` (Node `http`; routes `/healthz`, `GET /tasks`, `POST /tasks`, and `OPTIONS` on every path), `src/tasks.js`, and the published contract `openapi/openapi.yaml` "Accel Tasks API" v1.0.0. None of these routes is authenticated today.

The architect's NFR input says "All API routes must be authenticated" (NI-1). Asked whether that covers the existing routes (design Q2), the architect answered: "Change the contract to be compatible with the guidelines". ADR-001 had said the Tasks contract and `/healthz` would not change, and that statement no longer holds.

Two tests read the Tasks contract version:
- The protected `test/intent.test.js` checks that the first `version:` in `openapi/openapi.yaml` equals `contractVersion()` in `src/tasks.js`.
- `test/unit.test.js` asserts that the version is `1.0.0`.

## Decision
- **Reservations API.** The reservation routes (`/reservations`, `/reservations/{reservationId}`) run in the existing accel-api Node process, which keeps the same image and image pipeline. The `Dockerfile` gains only a dependency install and the key CLI (spec TDD-11). The code lives in new modules under `src/reservations/`. The routes are described by a new, separate OpenAPI document, `openapi/reservations.yaml`, titled "Cruise Dinner Reservations API", versioned independently from 1.0.0.
- **Every route is authenticated.** Every request to accel-api, on every path and with every method, is authenticated with an API key (ADR-004) before routing. This covers `/healthz`, `/tasks` and `OPTIONS`.
- **Tasks API 2.0.0.** The Tasks contract changes to say so. `openapi/openapi.yaml` moves to 2.0.0, a major version because existing callers without a key are now refused. It gains an `apiKey` security scheme, applied globally, and `401` and `403` responses. It also gains a `400` for a malformed `POST /tasks` body, whose parse is guarded so that it can no longer stop the process holding the in-memory reservations. The `Task` schema and the paths are unchanged. `contractVersion()` in `src/tasks.js` returns `2.0.0`, so the protected test keeps passing unchanged, and the expected value in `test/unit.test.js` is updated to `2.0.0`.

## Alternatives considered
- **Add the reservation paths to `openapi/openapi.yaml`.** This couples two unrelated products in one version line, and every reservations change would bump the Tasks API.
- **Build a separate service in a new repository.** No such repository is attached or provisioned. Moving out later stays possible, because `src/reservations/` shares only the authentication module with the Tasks code.
- **Bump the Tasks contract to 1.1.0.** Not chosen: requiring a credential breaks every existing caller, so semantic versioning makes it a major change.
- **Leave `/healthz` unauthenticated as an operational exception.** Rejected by the architect's answer to Q2.

## Consequences
- **Easier:** one deployable and one pipeline. NI-1 holds for the whole service, and the reservations contract versions on its own.
- **Harder:** every existing caller of `/tasks` and `/healthz` (including health probes and the release roll) now needs an API key with the right scope. Browser CORS preflight requests carry no credentials, so they are refused, and browser clients of the Tasks API stop working. The planned Tasks change in `README.md` (`priority`, "1.1.0") becomes 2.1.0. The two APIs share a process, so a crash in one stops the other.
- **Follow-on:** `deploy/IDENTITY.md` is updated to say that `/healthz` needs a `health`-scope key. The stories that implement TDD-1, TDD-2 and TDD-12 carry this decision.

## Supersedes
ADR-001. It kept the same placement and separate reservations contract, but said the Tasks contract and `/healthz` would not change. This record changes both to meet NI-1, following the architect's answer to Q2.
