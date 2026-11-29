# Decision log

Format: context, decision, alternatives rejected, consequence, revisit trigger. Append-only.

## D-001 - Build a new project, keep `dotfiles` authoritative

**Context.** `dotfiles` already owns agent, skill, MCP and pstack definitions, and its own docs say it
is "not a scheduler, a task store, or a worker supervisor" (`dotfiles/docs/agent-os/README.md:40-42`).

**Decision.** The control plane lives in `/Users/kishore/git/aios` and reads `dotfiles` as a source of
truth. It stores runtime state only; definition changes go through the dotfiles scripts.

**Rejected.** (a) Add services inside `dotfiles` - would break its hermetic `make check` and its stated
boundary. (b) Fork the definitions into a new database - two sources of truth for the same agents.

**Consequence.** Registry ingestion needs a commit pin so a run can name the definition revision it used.

**Revisit.** If a definition genuinely needs runtime fields (cost, health), add them as a separate
control-plane table keyed by agent id, still never editing the repo.

## D-002 - Go for the control plane, Next.js for the UI

**Context.** Go 1.26.10 and Node 24 are installed. No existing service in this ecosystem needs reusing;
the only running agent-adjacent daemons are `herdr` and `no-mistakes`, both single-purpose.

**Decision.** Go HTTP service + Postgres, Next.js/TypeScript UI, REST + SSE between them.

**Rejected.** (a) A single Next.js app with route handlers - cheapest, but the brief asks for a runtime-
independent control plane and the process supervision, event fan-out and cancellation logic would sit
inside a framework's request lifecycle. (b) Python - the installed interpreters are 3.11/3.12/3.13/3.14
with no project scaffold, and no advantage over Go here.

**Consequence.** Two deployables, one compose file, one migration tool.

## D-003 - Postgres with a transactional outbox; no Kafka, no Temporal, no Redis first

**Context.** Zero event volume today; no workflow history to migrate; Redis is installed but unused by
anything in the agent layer (`audit/automation-inventory.md`).

**Decision.** Postgres for state and events, outbox publisher for delivery, SSE for the UI.

**Rejected.** Kafka (no stream), Temporal (no existing workflows; would add a server), Redis (nothing to
cache that Postgres cannot serve for one user).

**Consequence.** Event delivery is at-least-once; consumers must be idempotent on `(run_id, seq)`.

**Revisit.** If scheduled jobs exceed what one Postgres-backed worker can do, or if event replay needs
independent retention, revisit Redis/Temporal with measured numbers.

## D-004 - Provider health is data, and model choice has fallbacks

**Context.** On 2026-11-29, anthropic OAuth was expired, google's API key returned 401, opencode keys
were expired, openai/xai were past expiry, and commandcode refused `gpt-6.1-terra` with
`403 MODEL_NOT_IN_PLAN` while accepting deepseek models (`audit/integration-gaps.md` section 2).

**Decision.** Each runtime reports `provider -> state + usable models` from a real request; agents
declare ordered model preferences; the router records why it chose.

**Rejected.** A static provider config validated only by presence of a key file - exactly what failed.

**Consequence.** Health checks cost money if they are real generations; they must use the cheapest
valid call (a one-token prompt) and be cached with a TTL.

## D-005 - Approvals carry the payload and its hash

**Context.** Unattended shell is the default posture in every runtime here, `~/git` is trusted
repo-wide, and there is no approval record anywhere (`audit/security-audit.md` S-01, S-02, S-05).

**Decision.** An approval stores the exact outbound payload (or diff) plus `payload_hash`; the executor
verifies the hash before acting.

**Rejected.** Approving an intent ("send the email") - the payload can change between approval and send.

**Consequence.** Payloads must be materialised as artifacts, which also gives the audit trail for free.

## D-006 - Reuse `treehouse` for isolation, do not build a worktree manager

**Context.** `treehouse` 3.1.8 is installed with a pool of 16 pre-warmed worktrees
(`dotfiles/home/.config/treehouse/config.toml`).

**Decision.** A run's `Cwd` is always a treehouse worktree; the control plane records which tree.

**Rejected.** `git worktree add` inside the control plane - duplicates a working tool.

## D-007 - Extend `skills/video-knowledge`; do not adopt the upstream video skill

**Context.** The local implementation has a schema contract, hierarchical extraction, resumability,
PDF output and 36 passing tests; the upstream `bradautomates/claude-video` was assessed on
2026-11-29 (`audit/video-ingestion-assessment.md`).

**Decision.** Added to the local skill: explicit `fps` sampling (`sample_video_at_fps`), a
`frame-manifest.json` with ffmpeg `showinfo` PTS plus nearest source-frame PTS mapping, contact sheets
with a sheet manifest, `--fps`/`--contact-sheets` CLI flags, and 3 regression tests. The upstream skill
is not installed; only its scene-detection idea is worth porting.

**Rejected.** Installing a second video pipeline; replacing the existing one (it would lose the
existing tests and contract).

**Consequence.** The legacy budget sampler still defaults to a 12-frame budget with a 5 s floor, so
existing users see no change. Its `is_key_change=True` is hard-coded and its "perceptual
deduplication" docstring overstates what it does - documented, not silently fixed, because changing
it would change existing output.

## D-008 - Do not build a 3D office view

**Context.** The analysed product has a 3D "Bot City" (`agents-discovered.md` section 4). It looks
great and hides state.

**Decision.** Mission Control ships tables, queues and a "waiting on you" counter first. A 3D view, if
ever built, reads the same run events.

**Rejected.** Copying the delight surface before the operating surface exists.
