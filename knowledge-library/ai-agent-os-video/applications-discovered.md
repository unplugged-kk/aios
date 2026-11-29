# Applications discovered in the video

Every row was identified from a frame, not from the narration. Columns:

- **t / frame** - the first frame in which the product is legible, and its file under `frames/`.
- **Evidence** - `ocr:<line>` means the OCR of that frame contains the string; `deck:NN` means deck
  slide NN carries the name in a card.
- **Speech** - whether the narration also says it. YouTube ASR garbles several names
  ("Grockbot" = Grok Bot, "Ampify" = Apify, "Higsfield" = Higgsfield), so a `no` here is not a
  contradiction, it is a transcription artefact recorded honestly.
- **Site check** - HTTP status fetched on 2026-11-29 with `curl -L`. `403` means the domain answered
  but blocks curl (bot protection), which still proves the host exists; it is not a 404.
- **Confidence** - how sure the identification is, given frame legibility and cross-checks.

## A. Engines the OS plugs into

| Product | t / frame | Evidence | Category | Visible capabilities | Speech | Site check | Confidence |
|---|---|---|---|---|---|---|---|
| Grok Bot | 00:00.0 `frames/frame_000002.jpg` | `ocr:"Grok Bot"`; deck 04, 05, 07, 10, 36 | AI assistant account | one of four engines; can be the orchestrator ("the boss, great but costly"); starter agents and Grok Bots in the bundle | no (ASR: "Grockbot") | x.ai 403 | high |
| Claude / Claude Code | 00:00.0 `frames/frame_000002.jpg` | `ocr:"Claude Code"` chip; deck 04, 05, 21, 36 | coding agent | one of four engines; runs the Offer Builder best; "35+ Claude systems" | yes | claude.ai 403 | high |
| Gemini | 00:00.0 `frames/frame_000002.jpg` | `ocr:"Ask Gemini"`; deck 04, 05 | assistant | one of four engines; runs ICP research best | yes | gemini.google.com 200 | high |
| Codex | 00:00.0 `frames/frame_000002.jpg` | `ocr:"Codex"`; deck 04, 05, 33, 34 | coding agent | one of four engines; named as one of the two places to paste the build prompt | yes | openai.com/codex 200 | high |
| Meta Muse | 02:00.0 `frames/frame_000241.jpg` | deck 04 card "Meta Muse = ACCOUNT"; `ocr:"Meta Muse"` | account (engine unproven) | appears only as an extra account the author pays for; no integration shown | yes ("a Metamuse account") | not checked | medium |
| Hermes | 07:03.0 `frames/frame_000847.jpg` | deck 10 card "Hermes = Runs the team."; `ocr:"Hermes"` | orchestrator agent | intended to run every dashboard and hand tasks to the other engines | yes | unknown (author's own agent) | high |
| Fable | 07:03.0 `frames/frame_000847.jpg` | deck 10 card "Fable = Writes the code."; `ocr:"Fable"` | coding model | wrote the app; cross-checked by another model in a loop | yes | model id `claude-fable-5` exists in the local catalog (`~/.pi/agent/models-store.json`) | high |

## B. Connected apps inside the key vault

Slide 08 lists the vault as "Paste a key once / Sealed / Shared behind the scenes" with the logos
`Apify`, `Instantly`, `Whop`, `AI Ark`, `Lovable`. Slide 07 adds "Connect apps: Apify, Instantly and
more."

| Product | t / frame | Evidence | Category | Visible capabilities | Speech | Site check | Confidence |
|---|---|---|---|---|---|---|---|
| Apify | 03:36.0 `frames/frame_000433.jpg` | deck 07 card + `ocr:"Apify, Instantly and more."` | automation / scraping | listed as a connectable app whose key is stored once | no (ASR: "Ampify") | apify.com 200 | high |
| Instantly | 03:36.0 `frames/frame_000433.jpg` | deck 07 card | cold email | connectable app; key stored once, shared across engines | yes | instantly.ai 200 | high |
| Whop | 04:12.5 `frames/frame_000506.jpg` | deck 08 logo row; `ocr:"Whop"` | commerce / community | connectable app | no | whop.com 200 | medium (logo-only) |
| AI Ark | 04:12.5 `frames/frame_000506.jpg` | deck 08 logo row | unknown | connectable app, purpose not shown | no (ASR: "Arc") | not checked | low (name legible, purpose not) |
| Lovable | 03:36.0 `frames/frame_000433.jpg` | `ocr:"Lovable"` at 03:36 | app builder | connectable app | yes | lovable.dev 403 | medium |
| Higgsfield | not legible in any frame | speech only ("using Higsfield to create these amazing images") | image generation | used to render images in the Digital Product Suite | speech only | not checked | low - **not visually confirmed**, listed for completeness |

## C. The product under construction (the "AI Agent OS" itself)

| Screen | t / frame | Evidence | Category | Visible capabilities | Confidence |
|---|---|---|---|---|---|
| Hub / ask box | 00:31.5 `frames/frame_000064.jpg` | `ocr:"Ask anything, or search 99 tools"`, engine chips | control plane UI | single prompt box, engine chips, auto routing, approval of drafted email, dark/light toggle | high |
| Bot City | 00:11.5 `frames/frame_000024.jpg` | `ocr:"Bot City"`, on-screen line "Your agents and sub agents at work in one office" | agent observability | 3D office view of running agents, plus a kanban "Board" alternative | high |
| AI Systems Library | 00:41.0 `frames/frame_000083.jpg` | `ocr:"AI Systems Library"`, "0 of 4 plugged in" | skills registry | category tiles, search across skills and tools, "99 tools" claim in the ask box | high |
| Connections / vault | 04:30.0 `frames/frame_000541.jpg` | `ocr:"Sealed"` at 04:30; `ocr:"Paste it once"` at 04:44.5 `frame_000570.jpg`; deck 07/08 | secret vault | paste key once, sealed, test, per-app tiles, only last 4 characters shown | high |
| Agents | 00:11.5 + deck 09 | on-screen "new agent", backend choice, task text, sub-agents, tools | agent registry | create agent, colour/icon, upload `soul.md`, pick backend, task prompt, sub-agents, tool access, run | high |
| Digital Product Suite | 00:24.0 `frames/frame_000049.jpg` | `ocr:"Digital Product Suite"`; deck 19 | workflow | idea → buyer → plan → ebook → images → creator voice, plus Airbnb photo and ad remake variants | high |
| AI Thumbnail Studio | 00:31.5 `frames/frame_000064.jpg` | `ocr:"AI Thumbnail Studio"`; deck 22 | media tool | prompt, choose face, render count, 2K/4K, model picker, result in ~10 s | high |
| 100-Day Challenge | 00:18.0 `frames/frame_000037.jpg` | `ocr:"100-Day Challenge"`; deck 18 | tracker | day 60/100, streak ring, 100-square grid, sent/replies/calls, daily log | high |
| Subscriptions | 04:20.5 `frames/frame_000522.jpg` | `ocr:"Subscriptions"`; deck 17 | cost tracking | per-service monthly cost, total, renewal dates, "add subscription" | high |
| Approvals | ~03:20 (draft email) | deck 16 in the prompt ("Anything that would send, post, publish or spend stops in Approvals"); screen shows "approve" on a drafted email | governance | draft → edit → approve / reject | high |

## D. Platform, services and open source base

| Product | t / frame | Evidence | Role as stated on screen | Speech | Site check |
|---|---|---|---|---|---|
| Vercel Pro | 21:46.5 `frames/frame_002614.jpg` | deck 30 card "Hosting and cron jobs." | hosting + scheduled jobs | yes | vercel.com 200 |
| Neon | 21:46.5 `frames/frame_002614.jpg` | deck 30 card "The Postgres database." | Postgres | yes | neon.tech 200 |
| Resend Pro | 21:46.5 `frames/frame_002614.jpg` | deck 30 card "Sign in codes by email." | transactional email | yes | resend.com 200 |
| Upstash Redis | 21:47.0 `frames/frame_002615.jpg` | deck 30 card "Rate limits." | rate limiting | yes | upstash.com 200 |
| Sentry | 21:47.0 `frames/frame_002615.jpg` | deck 30 card "Catches errors." | error tracking | yes | sentry.io 200 |
| GitHub | 07:21.0 `frames/frame_000883.jpg` | deck 13/14/30 card "The code and the Brain." | code host + brain storage | yes | github.com (not re-checked) |
| Next.js | 21:26.5 `frames/frame_002574.jpg` | deck 29 card "The app." | framework | no (ASR: "Nex.js") | nextjs.org 200 |
| React | 21:26.5 same frame | deck 29 card "The screens." | UI library | yes | react.dev 200 |
| TypeScript | 21:26.5 same frame | deck 29 card "Strict mode." | language | yes | typescriptlang.org 200 |
| Tailwind CSS | 21:26.5 same frame | deck 29 card "The styling." | styling | yes | tailwindcss.com 200 |
| shadcn/ui | 21:26.5 same frame | deck 29 card "Free dashboard starter." | component set | no | ui.shadcn.com 200 |
| Drizzle ORM | 21:26.5 same frame | deck 29 card "Talks to the database." | ORM | yes | orm.drizzle.team 200 |
| Zod, Vitest, Playwright, ESLint, pnpm, Radix UI | 23:22 frame `frames/frame_002805.jpg`; terminal 22:25 `frames/frame_002691.jpg` | prompt STEP 3 text; `ocr:"pnpm exec playwright"` | server validation, unit tests, browser tests, lint, package manager, UI primitives | no | not individually checked (Playwright and pnpm are proven in use by the terminal frame) |

## E. Community and access surface

| Product | t / frame | Evidence | Role | Speech | Site check |
|---|---|---|---|---|---|
| Skool / Dopamine Digital / AI Systems Society | 03:22.0 `frames/frame_000405.jpg` | `ocr:"Skool"`, "Dopamine Digital", community nav (Community, Classroom, Calendar, Members, Map) | membership gate: the app logs members in by their Skool email + 6-digit code | yes | skool.com 403 (bot block) |
| app.aisystemsociety.io | 20:35.5 slide 28 | deck 28 card "app.aisystemsociety.io" under the heading "Your Skool email. A code. You're in." | the hosted app's own domain | no | not checked (private app) |

## What the video claims about scale, and what the frames show

| Claim (speech) | Frame evidence | Verdict |
|---|---|---|
| "hundreds and hundreds of skills" / "400-500 skills" | deck 25 headline "450+ skills"; library grid rendered | claim corroborated by slide text, count not independently verified |
| "99 tools" | ask box placeholder "Ask anything, or search 99 tools" | visible string, not verified |
| "1,400 tests, flew through" | slide 32 "I attacked my own app." + terminal Playwright frame | shape visible, count not verifiable from the video |
| "$2,500 this month on Grok Bot extra usage" | not shown as a screenshot; said over a slide | speech only, unverified |
| "everything updated in real time for everybody" | slide 27/28 contrast zip vs live app | product claim, unverified |

## Referenced, not discovered

Products mentioned only in speech with no frame: Higgsfield (see B). Products named in the brief
(Kiro, Windsurf, Aider, n8n, Obsidian, Karakeep) do **not** appear anywhere in this video; they are
not part of the video's inventory and are not claimed here.
