# ADR-001: Reservations API as a separate contract inside the existing accel-api deployable

Status: Superseded by ADR-003.
Date: 2026-12-03 · Intent: INT-20261203-909a · Shapes: TDD-1, TDD-2

## Context
The product owner asked for a "brand new API" for guests to create, view, change and cancel dinner reservations (REQ-1 to REQ-10). Whether that means a new service or new endpoints in the existing accel-api is open (requirements OQ-10, routed to the solution architect). Only one repository is attached: `src/server.js` (Node `http`, routes `/healthz`, `GET /tasks`, `POST /tasks`), `src/tasks.js`, and the published contract `openapi/openapi.yaml` "Accel Tasks API" v1.0.0. The protected test `test/intent.test.js` (`.aicp/protected-tests.json`) checks that the first `version:` in `openapi/openapi.yaml` equals `contractVersion()` from `src/tasks.js`, and `test/unit.test.js` asserts `1.0.0`. The README names a separate future change to the Tasks contract (1.1.0, `priority`). The guardrail is "Must use NodeJS".

## Decision
The reservation routes (`/reservations`, `/reservations/{reservationId}`) are served by the existing accel-api Node process (same `Dockerfile`, same image pipeline), in new modules under `src/reservations/`. They are described by a new, separate OpenAPI document `openapi/reservations.yaml`, titled "Cruise Dinner Reservations API", versioned independently starting at 1.0.0. `openapi/openapi.yaml`, `src/tasks.js` and the `/healthz` response are not changed by this work.

## Alternatives considered
- New paths added to `openapi/openapi.yaml`: forces a Tasks API version bump that collides with the protected intent test, the unit test's `1.0.0` assertion and the planned Tasks 1.1.0 change, and couples two unrelated products in one version line.
- A separate service in a new repository: matches "brand new" most literally, but no such repository is attached or provisioned, and it needs its own pipeline, image and deployment that this intent does not have. Can be reached later by moving `src/reservations/` and `openapi/reservations.yaml` out, because they share no code with the tasks module.

## Consequences
Easier: one deployable and one pipeline; the Tasks contract and its tests stay untouched; the reservations contract versions on its own. Harder: the two APIs share a process, so a crash in one (for example the existing unguarded `JSON.parse` in `POST /tasks`) takes down the other, and they scale and deploy together. Follow-on: if the architect wants a separate service (OQ-10), a later ADR supersedes this one and the module moves; the stories that implement TDD-1 and TDD-2 carry this decision.

## Supersedes
None.
