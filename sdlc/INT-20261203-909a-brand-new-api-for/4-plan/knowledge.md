# Knowledge pack (attached repositories)

Indexed by the supervisor from the repositories in project.md. Read the files themselves before you ask a question or design against them; cite paths. Source, commit and index time are on each repository line; nothing outside these repositories was read.

## Repositories
- integrisgroup/ai-sdlc-API-A at `ad3d621a8c` (indexed 2026-12-03T16:52:32+00:00): 53 files, 3 symbols; sdlc (32), .github (5), docs (5), . (3), src (2), test (2), .aicp (1), ai-sdlc-API-A (1); markdown 30, json 13, yaml 6, javascript 4

## Files that match this work
- `sdlc/INT-20261203-909a-brand-new-api-for/3-design/adr/ADR-003-reservations-in-accel-api-all-routes-authenticated.md` (integrisgroup/ai-sdlc-API-A, markdown, 33 lines) — ADR-003: Reservations API as its own contract in accel-api, with the Tasks API moving to 2.0.0 so that every route is authenticated
- `sdlc/INT-20261203-909a-brand-new-api-for/3-design/adr/ADR-004-api-key-authentication.md` (integrisgroup/ai-sdlc-API-A, markdown, 81 lines) — ADR-004: API keys managed by accel-api identify guests and callers; a guest key's principal owns the reservation
- `sdlc/INT-20261203-909a-brand-new-api-for/3-design/adr/ADR-001-reservations-contract-in-accel-api.md` (integrisgroup/ai-sdlc-API-A, markdown, 21 lines) — ADR-001: Reservations API as a separate contract inside the existing accel-api deployable
- `sdlc/INT-20261203-909a-brand-new-api-for/3-design/adr/ADR-002-guest-identity-bearer-jwt.md` (integrisgroup/ai-sdlc-API-A, markdown, 23 lines) — ADR-002: Guest identity from a verified bearer JWT, owner is the token's `sub`
- `sdlc/INT-20261203-909a-brand-new-api-for/2-requirements/requirements.md` (integrisgroup/ai-sdlc-API-A, markdown, 83 lines) — Requirements: Dinner reservation API for the cruise ship restaurant
- `sdlc/INT-20261203-909a-brand-new-api-for/1-intent/intent.md` (integrisgroup/ai-sdlc-API-A, markdown, 46 lines) — Intent: Dinner reservation API for the cruise ship restaurant
- `sdlc/INT-20261203-909a-brand-new-api-for/3-design/spec.md` (integrisgroup/ai-sdlc-API-A, markdown, 435 lines) — Technical design: Dinner reservation API for the cruise ship restaurant
- `src/tasks.js` (integrisgroup/ai-sdlc-API-A, javascript, 22 lines) — @typedef {{ id: string, title: string, status: 'open' | 'archived' }} Task
    - function `export function listTasks`
    - function `export function createTask`
    - function `export function contractVersion`
- `sdlc/INT-20261203-909a-brand-new-api-for/2-requirements/sessions/requirements-a1-a6eddde3/contract.json` (integrisgroup/ai-sdlc-API-A, json, 35 lines) — {
- `sdlc/INT-20261203-909a-brand-new-api-for/2-requirements/sessions/requirements-a2-a6eddde3/contract.json` (integrisgroup/ai-sdlc-API-A, json, 35 lines) — {
- `sdlc/INT-20261203-909a-brand-new-api-for/3-design/nfr-input.md` (integrisgroup/ai-sdlc-API-A, markdown, 4 lines) — Architect's NFR input
- `sdlc/INT-20261203-909a-brand-new-api-for/1-intent/sessions/intent-a1-5a3098cf/contract.json` (integrisgroup/ai-sdlc-API-A, json, 33 lines) — {

## Conflicting or uncertain context (raise with the design owner; do not pick silently)
- none found by the index
