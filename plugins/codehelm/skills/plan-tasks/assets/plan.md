# Plan: <plan name>

Approved: <date> at commit `<sha>`
Sources: `docs/specs/<spec-slug>.md`, or the request of <date>
Postman: `postman/<project>.postman_collection.json`, or `none — <reason> (approved <date>)`

## Goal
**Goal:** ...
**Out of scope:** ...

## Test commands
- Unit: `<command>`, or `<command>` (created by S01) when the setup task creates it
- Integration: `<command>`, or `none — <reason> (approved <date>)`
- Build / lint: `<command>`
- Evals: `<command>`, each case passing <n> of <runs> runs, or none

## Requirements
| ID | Requirement, or Given / When / Then | Basis |
|---|---|---|
| FR-001 | ... | EXPLICIT |
| AC-001 | FR-001: Given ... when ... then ... | EXPLICIT |

## Decisions
- [ADR-0003: <title>](../../adr/0003-<slug>.md)

## Tasks
### S01: <title>
- **Status:** `NOT STARTED`
- **Covers:** FR-001, AC-001
- **Depends on:** none
- **Branch:** `<type>/<plan-name>-s01-<task-name>`
- **Scope:** <files or components, docs to update>
- **Extra checks:** none
- **Commit:** `feat: ...`

## Risks
- ...
