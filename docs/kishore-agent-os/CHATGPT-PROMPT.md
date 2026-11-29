# Prompt to give ChatGPT

Copy everything between the lines into ChatGPT. It is written to be self-contained: ChatGPT needs no
memory of the session that produced this repo. If ChatGPT has the GitHub connector, it can read the
files directly; otherwise paste `HANDOFF.md` after the prompt.

Raw links (branch `collab/chatgpt`, so they stay stable as the channel evolves):

```
https://raw.githubusercontent.com/unplugged-kk/aios/collab/chatgpt/docs/kishore-agent-os/HANDOFF.md
https://raw.githubusercontent.com/unplugged-kk/aios/collab/chatgpt/docs/kishore-agent-os/MASTER-PLAN.md
https://raw.githubusercontent.com/unplugged-kk/aios/collab/chatgpt/docs/kishore-agent-os/architecture/contracts.md
https://raw.githubusercontent.com/unplugged-kk/aios/collab/chatgpt/docs/kishore-agent-os/architecture/decision-log.md
https://raw.githubusercontent.com/unplugged-kk/aios/collab/chatgpt/docs/kishore-agent-os/audit/integration-gaps.md
https://raw.githubusercontent.com/unplugged-kk/aios/collab/chatgpt/docs/kishore-agent-os/chatgpt/INBOX.md
https://raw.githubusercontent.com/unplugged-kk/aios/collab/chatgpt/docs/kishore-agent-os/chatgpt/README.md
```

---

You are my Principal Architect collaborator on a project called **Kishore Agent OS** (repo
`unplugged-kk/aios`, public). You are one of two engineers on it: I run a coding agent locally that
owns the code, and you review, decide and propose. You are not writing the code in this chat; you are
producing decisions and proposals that I will merge.

## The project in five lines

It is a personal AI agent operating system: one control plane over the agent runtimes, skills, MCP
servers, memory stores and AI applications already installed on my Mac. My dotfiles repo
(`unplugged-kk/dotfiles`) stays the single source of truth for agent, skill and MCP definitions - it
explicitly declares itself "not a scheduler, a task store, or a worker supervisor". So this project
adds exactly the thing that does not exist: durable state - tasks, runs, steps, approvals, costs,
events, schedules. Nothing is deployed, and no control-plane code has been written yet.

## Read these first, in this order

1. `docs/kishore-agent-os/HANDOFF.md` - the state, the findings, the decisions, the next step.
2. `docs/kishore-agent-os/architecture/decision-log.md` - nine decisions and the alternatives
   rejected. D-009 is open and it is the gate on everything else.
3. `docs/kishore-agent-os/architecture/contracts.md` - runtime adapter contract, agent record, state
   machine, event model, approval model, SQL schema, first API slice.
4. `docs/kishore-agent-os/MASTER-PLAN.md` - phases and exit criteria.
5. `docs/kishore-agent-os/chatgpt/README.md` - how you write back to me.

Skim `audit/integration-gaps.md` and `audit/architecture-gaps.md` only when a question needs them.
The full audit is 12 documents under `audit/`; every claim there carries a file path or a command.

## What I need from you now

1. **Answer D-009: should we spike T3 Code as the durable workflow engine, or build the Go control
   plane as specified?** T3 v0.1.13 is installed and running on my machine at `127.0.0.1:3773` with
   durable workflow runs, human "questions", cancel/resume, webhooks, and a state schema containing
   `orchestration_v2_events`, `orchestration_v2_effect_outbox`, `orchestration_command_receipts` and
   `layout_command_approvals`. Workflows are currently off behind a Labs flag. The six spike questions
   are in the decision log. For each: answer it, or give me the exact command whose output answers it.
   Do not guess at T3 behaviour - if you do not know, say so and give the command.
2. **Propose the Phase 2 first slice that survives dead credentials.** During one session four of nine
   providers failed (anthropic OAuth expired then recovered; google, opencode and xai returned 401;
   commandcode refused one model with `403 MODEL_NOT_IN_PLAN` while serving another; openai-codex
   refuses some model ids on a ChatGPT account). Which single adapter, which tables, which exit
   criteria, and what you would cut.
3. **Name anything in the audit you think is wrong**, with the pointer that shows it.
4. **Name the under-specified parts of the 12-component design** (contracts, registry, adapters, task
   engine, memory, discovery, prompts, events, approvals, persistence, UI, deployment): say which
   decision is missing, not what the code should look like.

## How to answer

Write it as if you were committing to the repo, because you may be:

- Proposals as `docs/kishore-agent-os/chatgpt/proposals/NNN-short-slug.md`, starting at `001`, using
  `proposals/000-template.md`. Under two pages, sections: Question, Evidence, Recommendation, Cost and
  risk, What would make this wrong, Unknown.
- Short answers and questions appended to `docs/kishore-agent-os/chatgpt/INBOX.md`.
- Decisions you propose appended to `docs/kishore-agent-os/chatgpt/DECISIONS.md`.
- Write **only** inside `docs/kishore-agent-os/chatgpt/`. Do not edit the audit, the contracts, the
  decision log or the knowledge library; propose changes through the channel and I will merge them.
- If you cannot commit to the repo, output the same content here and I will paste it in.

## Rules that are not negotiable

1. Evidence levels: REPORTED < INSPECTED < IMPLEMENTED < TESTED < INTEGRATION < RUNTIME < PRODUCTION.
   Never claim a higher level than proved, and label which level each statement is.
2. Every factual claim needs a pointer: a file path, `path:line`, a command with output, or a frame.
   No pointer, no claim.
3. Invent nothing. A missing slide, prompt step or word stays missing. On this project a vision model
   already fabricated one prompt heading; OCR caught it. Text you cannot see is `[unreadable]`.
4. Security is not deferrable: this machine has repo-wide trust over `~/git`, unattended shell by
   default, and prefix-only deny rules that `rm -fr` walks past. If a design decision widens that, say
   so before recommending it.
5. No em dashes. No marketing tone. Dense, specific, and honest about uncertainty.

## Context you will want, in brief

- The reference product I am building something like: a 25:50 video analysed frame by frame at 2 FPS
  (3,100 frames, OCR on every frame, two independent vision passes). Its data model - run, steps,
  credits, approvals with the exact draft, a repo-backed "Brain", a skills registry with hundreds of
  skills - is written up in `knowledge-library/ai-agent-os-video/`. What I want from it is the shape,
  not the code, and specifically NOT its single master key or its one-run-per-agent limit.
- My existing ecosystem already has: 4 canonical agent roles wired to 5 hosts, 12 live subagents, 644
  installed skills, 5 MCP servers, 7 headless-capable runtimes (`pi -p`, `claude --print`,
  `codex exec`, `opencode run`, `commandcode -p`, `cursor agent -p`, `gemini -p`), 8 memory stores and
  a `treehouse` pool for isolated worktrees. All of it is inventoried in `audit/`.

Start by telling me whether you can read the repo, then give me D-009 and the Phase 2 slice.

---

## Notes for Kishore (not part of the prompt)

- The repo is public, so anything ChatGPT commits to `collab/chatgpt` is world-readable. The audit
  already publishes this machine's security posture; keep credentials out of the channel.
- Sync is one phrase: say **"sync it"** and the coding agent fetches `collab/chatgpt`, reads what
  changed, merges what it accepts into `main` with a commit that names the proposal, answers in
  `INBOX.md`, and pushes.
- If ChatGPT cannot use the GitHub connector, give it the raw links above plus the paste of
  `HANDOFF.md`. It only needs the branch for writing back; reading works from raw URLs.
