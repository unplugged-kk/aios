# IMPLEMENTATION_STATUS - what is built in this phase

Phase: **agent-os, phases 0 and 1**. Snapshot authority: `../../STATUS.md`. Plan: `MASTER-PLAN.md`.

There is no product code. This phase produced evidence, contracts and a plan, and that is deliberate:
`MASTER-PLAN.md` gates Phase 2 on decision D-009.

| Component | State | Artefact |
|---|---|---|
| Forensic audit (dimensions 1-14) | done | `audit/` - 12 documents, evidence-cited |
| Runtime adapter contract | written, not implemented | `architecture/contracts.md` section 1 |
| Agent registry record | written, not implemented | `architecture/contracts.md` section 2 |
| Task and run state machine | written, not implemented | `architecture/contracts.md` section 3 |
| Event model + outbox | written, not implemented | `architecture/contracts.md` section 4 |
| Approval model + payload hash | written, not implemented | `architecture/contracts.md` section 5 |
| SQL schema (async tables) | written, not applied | `architecture/contracts.md` section 6 |
| First API slice | written, not implemented | `architecture/contracts.md` section 7 |
| Decisions | 9 recorded, 1 open (D-009) | `architecture/decision-log.md` |
| Memory / knowledge index | specified only | `architecture/contracts.md` section 6 (`knowledge_sources`) |
| Application discovery registry | seeded from the video analysis | `../../knowledge-library/ai-agent-os-video/applications-discovered.md` |
| Prompt registry | seeded, no schema | `../../knowledge-library/ai-agent-os-video/prompts-extracted.md` |
| Mission Control UI | not designed | - |
| Scheduler | not designed | - |
| Deployment | not designed | - |

## Files this phase added

- `audit/`: `repository-inventory.md`, `agent-inventory.md`, `runtime-inventory.md`,
  `skill-inventory.md`, `mcp-inventory.md`, `application-inventory.md`, `memory-inventory.md`,
  `automation-inventory.md`, `security-audit.md`, `integration-gaps.md`, `architecture-gaps.md`,
  `video-ingestion-assessment.md`.
- `architecture/`: `contracts.md`, `decision-log.md`.
- `MASTER-PLAN.md`, `HANDOFF.md`, `README.md`, `CHATGPT-PROMPT.md`, `chatgpt/` (channel),
  `IMPLEMENTATION_STATUS.md`, `END_TO_END_VALIDATION.md`.
- Outside `docs/`: `../../knowledge-library/ai-agent-os-video/` (13 deliverables, `tools/`,
  `inspection/`).

## What is not done, and what would show it done

- D-009 spike: not started. Would show as a go/no-go entry in `decision-log.md`.
- Any Go service, schema, adapter, UI: not started. Would show as files plus `go test ./...`.
- Provider-health probe against every configured provider: not built. Would show as a
  `GET /api/health/runtimes` response with a command and stderr line per provider.
