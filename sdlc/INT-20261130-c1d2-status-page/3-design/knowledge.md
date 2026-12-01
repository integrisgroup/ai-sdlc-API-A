# Knowledge pack (attached repositories)

Indexed by the supervisor from the repositories in project.md. Read the files themselves before you ask a question or design against them; cite paths. Source, commit and index time are on each repository line; nothing outside these repositories was read.

## Repositories
- integrisgroup/ai-sdlc-API-A at `48e7dce2ca` (indexed 2026-12-01T20:53:11+00:00): 55 files, 3 symbols; sdlc (34), .github (5), docs (5), . (3), src (2), test (2), .aicp (1), ai-sdlc-API-A (1); markdown 24, json 21, yaml 6, javascript 4

## Files that match this work
- `src/tasks.js` (integrisgroup/ai-sdlc-API-A, javascript, 22 lines) — @typedef {{ id: string, title: string, status: 'open' | 'archived' }} Task
    - function `export function listTasks`
    - function `export function createTask`
    - function `export function contractVersion`
- `test/intent.test.js` (integrisgroup/ai-sdlc-API-A, javascript, 25 lines)
    - imports: ../src/tasks.js, node:assert/strict, node:fs, node:path, node:test, node:url
- `sdlc/INT-20261130-c1d2-status-page/1-intent/intent.md` (integrisgroup/ai-sdlc-API-A, markdown, 49 lines) — Intent: API status endpoint
- `ai-sdlc-API-A/project.md` (integrisgroup/ai-sdlc-API-A, markdown, 31 lines) — acceptance: "python -m pytest -p no:cacheprovider -q {files}"   # runs the protected intent tests; "" turns them off
- `test/unit.test.js` (integrisgroup/ai-sdlc-API-A, javascript, 18 lines)
    - imports: ../src/tasks.js, node:assert/strict, node:test
- `sdlc/INT-20261130-c1d2-status-page/2-requirements/requirements.md` (integrisgroup/ai-sdlc-API-A, markdown, 77 lines) — Requirements: API status endpoint
- `src/server.js` (integrisgroup/ai-sdlc-API-A, javascript, 53 lines)
    - imports: ./tasks.js, node:http
- `sdlc/INT-20261130-c1d2-status-page/1-intent/sessions/intent-a1-3320594f/contract.json` (integrisgroup/ai-sdlc-API-A, json, 33 lines) — {
- `sdlc/INT-20261130-c1d2-status-page/1-intent/sessions/intent-a1-7c1f320b/contract.json` (integrisgroup/ai-sdlc-API-A, json, 33 lines) — {
- `sdlc/INT-20261130-c1d2-status-page/1-intent/sessions/intent-a1-8052c334/contract.json` (integrisgroup/ai-sdlc-API-A, json, 35 lines) — {
- `sdlc/INT-20261130-c1d2-status-page/1-intent/sessions/intent-a1-dac0562a/contract.json` (integrisgroup/ai-sdlc-API-A, json, 35 lines) — {
- `sdlc/INT-20261130-c1d2-status-page/1-intent/sessions/intent-a2-7c1f320b/contract.json` (integrisgroup/ai-sdlc-API-A, json, 33 lines) — {

## Conflicting or uncertain context (raise with the design owner; do not pick silently)
- none found by the index
