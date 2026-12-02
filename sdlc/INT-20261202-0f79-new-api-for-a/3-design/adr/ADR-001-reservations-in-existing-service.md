# ADR-001: Add the reservation API to the existing accel-api service

Status: Proposed. The architect's G2 approval accepts it. When a later record replaces it, the status becomes "Superseded by ADR-<nnn>".
Date: 2026-12-02 · Intent: INT-20261202-0f79 · Shapes: TDD-1, TDD-8, TDD-10

## Context
REQ-1 asks for a new API through which a guest requests a dinner reservation. The project is brownfield: the only service is `accel-api` (`src/server.js`, `src/tasks.js`) with contract `openapi/openapi.yaml` 1.0.0, built by `Dockerfile` and published by `.github/workflows/publish-image.yml`. The intent's Classification leaves open whether the reservation API belongs in this repository or is a separate service. The guardrails require only Node.js (GR-1); NI-1 requires all routes to be authenticated.

## Decision
`POST /dining/reservations` is served by the existing `accel-api` process, added to `openapi/openapi.yaml` as an additive change that bumps `info.version` to 1.1.0, and shipped in the existing image. Reservation code lives in its own modules (`src/reservations.js`, `src/reservation-rules.js`, `src/reservation-store.js`, `src/cruise-directory.js`, `src/dining-room.js`, `src/auth.js`, `src/db.js`) and its own SQLite database (`db/migrations/`), and does not import `src/tasks.js`; only `src/server.js` reads `contractVersion()`.

The answer to D-Q4 named the store (SQLite for development) but did not address placement, so the architect decides this at G2. If it is not accepted, TDD-1, TDD-8 and TDD-10 are redesigned for a separate service.

## Alternatives considered
- A new Node.js service with its own repository, contract and image: clean ownership boundary, but it needs a new pipeline, deployment target and contract for a single endpoint, and nothing in the inputs asks for it.
- A new service in this repository (second entry point and image): keeps one repository but still doubles build and deployment for one endpoint, and the existing `Dockerfile` and workflows build one image.

## Consequences
- Easier: one pipeline, one contract, one deployment (TDD-10); the protected `test/intent.test.js` keeps checking the contract version.
- Harder: the task inbox and the reservation API share releases and the contract version line (see the `priority` 1.1.0 collision in spec.md Risks); NI-1 on the shared process raises whether `/tasks` and `/healthz` must also be authenticated (D-Q1).
- Follow-on: if reservations grow (view, change, cancel are out of scope now), splitting them out later means a contract move for the guest app; separate modules keep that split cheap.

## Supersedes
None.
