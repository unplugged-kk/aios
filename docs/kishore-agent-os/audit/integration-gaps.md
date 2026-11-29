# Integration gaps - what is configured but not operational

Synthesis of the Phase 0 audit. Every row points at a slice document in this directory and, where
the underlying fact is a file or a command, at the original evidence. Status vocabulary:
implemented | partial | configured-not-operational | installed-unused | duplicated | deprecated |
missing | unknown.

Audit date 2026-11-29. Repo HEAD `12ad741` = `origin/main`. Nothing in `$HOME` or the dotfiles repo
was modified by this audit; the one pre-existing working-tree change
(`home/.pi/agent/settings.json`, Pi extension bookkeeping) was left alone.

## 1. The headline gap

The dotfiles repo is a **definition and installation layer**. It states this itself:

> "This is a set of definitions and the scripts that install them. It is not a scheduler, a task
> store, or a worker supervisor" - `dotfiles/docs/agent-os/README.md:40-42`

Everything the proposed control plane needs - durable task state, run history, approvals, cost
records, schedules, cancellation, health - is absent by design. The gap is not missing tooling, it
is missing **state**.

| Capability the Agent OS needs | Present today | Status | Evidence |
|---|---|---|---|
| Canonical agent, skill, MCP definitions | Yes, all defined and installed by scripts | implemented | `audit/repository-inventory.md` |
| Durable task store | None | missing | `docs/agent-os/README.md:40-42`; no database in any host config |
| Run lifecycle + history | Raw transcripts only (`~/.pi/agent/sessions` 80 files/106 MB, `~/.claude/projects` 375 files/495 MB, `~/.codex/sessions` 66 files, `~/.commandcode/sessions` 90 files) | partial (write-only logs) | `audit/memory-inventory.md` section 1 |
| Cross-runtime search over those transcripts | grep and ripgrep only, no index | missing | same |
| Approval gates | Runtime prompts only, per tool call, no record | partial | `audit/security-audit.md` S-02 |
| Scheduling | launchd daemons for unrelated tools (`herdr`, `no-mistakes`); no agent scheduler | partial | `audit/automation-inventory.md` section 1 |
| Cancellation / stop of a running agent | Per-runtime only (`pi` subagent stop, process kill) | partial | `audit/runtime-inventory.md` |
| Cost tracking | None; provider dashboards only | missing | `audit/memory-inventory.md`, `audit/automation-inventory.md` section 3 |
| Notifications out of a run | None wired to agent events | missing | `audit/automation-inventory.md` section 3 |
| Health / liveness of runtimes | None | missing | `audit/runtime-inventory.md` |
| Unified memory read/write path | 8 separate stores, none authoritative | duplicated + missing | `audit/memory-inventory.md` section 1, 3 |

## 2. Credentials and provider access are the sharpest operational gap

The ecosystem advertises many runtimes. On this machine, most of the credentials actually fail.
This was found by making real (cheap, read-only) requests during the audit, not by reading config:

| Provider / runtime | Declared | Verified state at audit time | Evidence |
|---|---|---|---|
| anthropic (OAuth) | 18 models including `claude-opus-5-5`, `claude-sonnet-5-5` | **expired**: `invalid_grant / Refresh token expired` - every anthropic-backed agent fails to start | `pi auth` error captured by this session; repeated on 2 subagent launches |
| openai / openai-codex (OAuth) | 42 + 10 models | access tokens past expiry (`~/.pi/agent/auth.json` `.openai.expires`, `.openai-codex.expires` < now) | `audit/runtime-inventory.md` |
| xai (OAuth) | `grok-4.7` etc. | expired | same |
| google (API key) | 24 models | **401 API key not valid** on a real call | probe run in this session |
| opencode, opencode-go (API keys) | 85 + 31 models | **401 invalid credential / api_key_expired** | probe run in this session |
| commandcode (OAuth, valid) | plan-restricted subset | `gpt-6.1-terra` refused with **403 MODEL_NOT_IN_PLAN**; `deepseek` models work | subagent launches + probe runs |
| deepseek (API key) | `deepseek-flash` (declares `image` input) | **works**, and is the only vision-capable credential that answered | probe run in this session |

Consequence for the design, not just for the audit: a runtime adapter must treat "configured" and
"usable" as different states and expose auth health per provider. Four of the six agent types
declared in `~/.pi/agent/subagent-manager/agents/` route to anthropic or commandcode models and
were **not runnable** at audit time (`architect`, `reviewer`, `writer` -> anthropic; `researcher` ->
commandcode/gpt-6.1-terra). Two of my four first-attempt audit subagents died on
`MODEL_NOT_IN_PLAN`; the second attempt ran on deepseek.

## 3. Configured but not operational

| Thing | Claim | Reality at audit time | Evidence |
|---|---|---|---|
| `firstmate` multi-agent crew orchestrator | referenced by `home.nix:183` as installed at `~/git/personal/firstmate` | clone exists at `/Users/kishore/git/firstmate`, expected path absent; no CLI on `PATH` | `audit/automation-inventory.md` section 1 |
| `headroom` memory | memory sub-system with scopes | "Total Memories: 0" - installed, never used | `audit/memory-inventory.md` section 1 |
| `codegraph` | symbol/call graph index | 294 MB installed, no evidence of use | same |
| `code-review-graph` | per-repo graph | one repo indexed (dotfiles, 16.9 MB) | same |
| `graft` in the new project dir | repo index | `/Users/kishore/git/aios/graft` holds only a cache dir, 3 nodes | same |
| Kiro, Windsurf, Aider | listed in the brief's inspection surface | not installed on this machine | `audit/runtime-inventory.md` |
| Gemini CLI | installed, 0.43.0 | works as a CLI; its API key for `pi` is invalid, so it is not usable as a `pi` provider | `audit/runtime-inventory.md` + this session's probe |

## 4. Duplication that a registry must absorb

| Duplicated thing | Extent | Evidence |
|---|---|---|
| Agent role definitions | 4 canonical in `dotfiles/agents/`, mirrored to 5 hosts; plus 12 live Pi subagents; plus `portable-pstack` role taxonomy with 20+ role ids | `audit/agent-inventory.md` |
| Model pins per role | `portable-pstack/adapters/*/models.yaml` + `~/.pi/agent/subagent-manager/agents/*.yml` + provider configs | same |
| Memory / context stores | 8 mechanisms, 3 of them full transcript logs | `audit/memory-inventory.md` |
| Skill directories | 645 installed skill dirs; 336 locally authored, rest from pinned upstream repos | `audit/skill-inventory.md` section 2 |
| Code-context indexing | `graft`, `trail`, `codegraph`, `code-review-graph` all build per-repo graphs | `audit/memory-inventory.md` |
| Mission-control surface | `herdr` (terminal mission control, launchd remote daemon), `lavish-axi` HTML artifacts, `pi` TUI | `audit/automation-inventory.md` |

## 5. Missing with no partial substitute

- A single task identity that survives process restart across all runtimes.
- An event stream that a UI can subscribe to (no websocket/SSE anywhere in the stack).
- Structured logging of agent runs (runtimes log to their own session files).
- Per-run scoped credentials (`audit/security-audit.md` S-02, S-07).
- An artifact store (outputs live in whatever directory the agent wrote).
- A knowledge index that spans video/topic/notebook material; `skills/video-knowledge` produces a
  self-contained library per topic with no cross-topic search.
- Approval records for anything that sent, posted, published or spent.

## 6. What this means for the build order

1. Do not build a second skill system, memory system, or agent definition store. Read
   `dotfiles` and `portable-pstack` as the source of truth; the control plane registers them.
2. Build the durable state first (task, run, event, approval, artifact, cost). It is the only
   thing with no existing implementation.
3. Treat provider auth as first-class state with a health check, because half the fleet was dead
   on the audit date.
4. Make the runtime adapter contract tolerant of "installed, configured, not usable".
