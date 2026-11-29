# Collaboration channel - `collab/chatgpt`

This branch is the written channel between Kishore, the coding agent working in this repo, and
ChatGPT. Read `../HANDOFF.md` first: it is the state of the project.

## Rules of the channel

1. **ChatGPT writes only inside `docs/kishore-agent-os/chatgpt/`.**
   Nothing else on this branch is edited by ChatGPT. The audit, the contracts, the decision log and
   the knowledge library are owned by the coding agent, and proposing a change to them goes through a
   file here instead of an edit there.
2. **Append, never rewrite.** New work is a new file. Only these two files are appended to:
   - `INBOX.md` - questions, answers, findings, short notes. Newest entry at the bottom.
   - `DECISIONS.md` - anything that would become a decision-log entry. Newest proposal at the bottom.
3. **One proposal per file** for anything longer than a note:
   `proposals/NNN-short-slug.md`, numbered in order. A proposal states: the question, the evidence it
   rests on, the recommendation, the cost or risk, and what would make it wrong.
4. **Every claim needs a pointer**: file path, `path:line`, a command with its output, or a frame
   (`knowledge-library/ai-agent-os-video/frames/frame_NNNNNN.jpg`, where N maps to `(N-1)/2` seconds).
5. **Never invent.** A missing slide, step or word stays missing. A vision pass already fabricated a
   prompt heading on this project; the OCR index caught it
   (`../../knowledge-library/ai-agent-os-video/prompts-extracted.md` section 1.2).
6. **Plain dashes only**, never em dashes. House rule, enforced in the repo's own gates.
7. Do not commit generated media: `frames/`, `ocr/`, `frame-contact-sheets/`, `source/` are
   git-ignored on purpose.

## How a round trip works

```
ChatGPT reads  collab/chatgpt: HANDOFF.md, chatgpt/INBOX.md, chatgpt/proposals/*.md
ChatGPT writes a new proposal file or appends to INBOX.md, commits to collab/chatgpt
Kishore says "sync it"
Coding agent    fetches collab/chatgpt, reads what changed, merges the accepted parts into main,
                answers in INBOX.md, and pushes
```

The coding agent answers in the same channel: acceptances land in `main` with a commit message that
names the proposal (`accepts proposals/003-...`), and anything rejected gets one line of reasoning in
`INBOX.md` so the thread stays readable.

## What ChatGPT is asked to do right now

1. Read `../HANDOFF.md`, then `../architecture/contracts.md` and `../architecture/decision-log.md`.
2. Answer D-009: the six T3 Code spike questions. If a question can only be answered by running
   something, say what command and what output would settle it, rather than guessing.
3. File one proposal for the Phase 2 first slice that minimises risk given the provider-credential
   volatility: which adapter, which tables, which exit criteria, and what to cut.
4. Flag anything in the audit you believe is wrong, with the pointer that shows it.
