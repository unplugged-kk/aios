# Kishore Agent OS - documentation index

One human, one control plane, many runtimes, durable state. This directory holds the Phase 0 audit,
the Phase 1 contracts, and the plan. No control-plane code exists yet.

## Read in this order

| If you want to | Read |
|---|---|
| know what already exists and what is broken | [`audit/integration-gaps.md`](audit/integration-gaps.md), [`audit/architecture-gaps.md`](audit/architecture-gaps.md) |
| see the evidence behind a claim about this machine | the slice document: [`audit/repository-inventory.md`](audit/repository-inventory.md), [`audit/agent-inventory.md`](audit/agent-inventory.md), [`audit/runtime-inventory.md`](audit/runtime-inventory.md), [`audit/skill-inventory.md`](audit/skill-inventory.md), [`audit/mcp-inventory.md`](audit/mcp-inventory.md), [`audit/application-inventory.md`](audit/application-inventory.md), [`audit/memory-inventory.md`](audit/memory-inventory.md), [`audit/automation-inventory.md`](audit/automation-inventory.md) |
| understand the security posture before building on it | [`audit/security-audit.md`](audit/security-audit.md) |
| know what happened with the external video skill | [`audit/video-ingestion-assessment.md`](audit/video-ingestion-assessment.md) |
| start implementing | [`architecture/contracts.md`](architecture/contracts.md) then [`MASTER-PLAN.md`](MASTER-PLAN.md) |
| know why a decision was made | [`architecture/decision-log.md`](architecture/decision-log.md) |
| use the reference product analysis | [`../../knowledge-library/ai-agent-os-video/`](../../knowledge-library/ai-agent-os-video/) - start at `visual-observations.md`, then `applications-discovered.md`, `agents-discovered.md`, `prompts-extracted.md`, `workflows-discovered.md`, `technical-architecture.md`, `recommendations.md` |

## Status

| Phase | State | Proof |
|---|---|---|
| 0 Forensic audit | done | 12 documents, every claim carries a file path or a command |
| 1 Contracts | proposal | `architecture/contracts.md`, `architecture/decision-log.md` |
| 2 Control plane core | not started | exit criteria in `MASTER-PLAN.md` |
| 3 Runtime breadth | not started | |
| 4 Intelligence + discovery | partially seeded by the video analysis | |
| 5 Mission Control UI | not started | |
| 6 Automation + hardening | not started | |
| 7 Production readiness | not started | |

## Ground rules

1. `dotfiles` owns definitions. This project owns runtime state. Never the reverse.
2. No claim without evidence: a file path, a command, or a frame.
3. Provider credentials die; the design must survive that.
4. Nothing that sends, posts, publishes or spends happens without an approval record holding the
   exact payload.
5. No infrastructure without a written justification in the decision log.
