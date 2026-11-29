# aios - Kishore Agent OS

Personal AI agent operating system: one control plane over the agent runtimes, skills, MCP servers,
memory stores and applications already installed on this machine.

Status: **Phase 0 (audit) and Phase 1 (contracts) complete. No control-plane code yet.**

Start here: [`docs/README.md`](docs/README.md) is the map, [`docs/STATUS.md`](docs/STATUS.md) is the
verified snapshot, and [`AGENTS.md`](AGENTS.md) is the read order for a new session. The product bundle
(plan, contracts, audit) is [`docs/kishore-agent-os/README.md`](docs/kishore-agent-os/README.md).

## What is in this repo

| Path | What it holds | State |
|---|---|---|
| `docs/` (bundle) | PROJECT, FLOW, STATUS, ACTIVE_WORK, HANDOVER, CONSTRAINTS, ENVIRONMENT, CHECKLIST, CHANGELOG, BUGS | current, updated every session |
| `docs/kishore-agent-os/audit/` | Forensic audit of the existing ecosystem: 9 inventory slices, security audit, integration and architecture gaps, external video-skill assessment | done, evidence-cited |
| `docs/kishore-agent-os/architecture/` | Runtime adapter contract, agent record, state machine, event model, approval model, SQL schema, API slice, decision log | proposal |
| `docs/kishore-agent-os/MASTER-PLAN.md` | Phases, exit criteria, definition of done for the first slice | current plan |
| `docs/kishore-agent-os/HANDOFF.md` | One-document state brief for a collaborator picking this up cold | current |
| `docs/kishore-agent-os/CHATGPT-PROMPT.md` | The prompt to paste into ChatGPT, plus the branch/channel protocol | current |
| `knowledge-library/ai-agent-os-video/` | Evidence-backed analysis of the reference product video: 3100 frames at 2 FPS, frame manifest, OCR of every frame, 124 contact sheets, 29 transcribed deck slides, the recovered build prompt, application/agent/workflow inventories, evidence ledger, quality report | done |

## Relationship to `dotfiles`

`/Users/kishore/git/unplugged-kk/dotfiles` remains the single source of truth for agent, skill, MCP and
pstack definitions. This project reads them and stores runtime state only. Nothing here edits them.

## Reproducing the video analysis

All tooling is in `knowledge-library/ai-agent-os-video/tools/` and runs on this machine with ffmpeg,
python3 + pillow, and the `pi` CLI:

```bash
cd knowledge-library/ai-agent-os-video
python3 tools/frame-states.py .                       # pixel scene grouping
python3 tools/pick-keyframes.py .                     # OCR-diff keyframe selection
swiftc -O tools/ocr.swift -o tools/ocr                # Apple Vision OCR binary
python3 tools/vision-batch.py . --workers 4           # per-keyframe vision descriptions
python3 tools/transcribe-slides.py .                  # per-slide verbatim transcription
python3 tools/transcribe-prompt.py . --reuse          # stitch the scrolled prompt
python3 tools/order-prompt.py                         # order it by its own STEP headings
python3 tools/build-ledger.py                         # evidence-ledger.json + quality-report.json
```

Frame extraction itself uses the extended skill in the dotfiles repo:

```bash
python3 ~/git/unplugged-kk/dotfiles/skills/video-knowledge/scripts/visual_sampler.py \
  knowledge-library/ai-agent-os-video/source/source.mp4 \
  --out knowledge-library/ai-agent-os-video --fps 2 --contact-sheets
```

## Not yet done

- Phase 2 control plane (Go service, Postgres schema, `pi` adapter, SSE, approvals).
- Any UI.
- Any scheduler.

See `docs/kishore-agent-os/MASTER-PLAN.md` for the exit criteria of each phase.
