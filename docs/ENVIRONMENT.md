# ENVIRONMENT

Names only. No values, no secrets. Verified on this machine 2026-11-29.

## Runtimes

| Tool | Version seen | Used for |
|---|---|---|
| Go | `go1.26.10 darwin/arm64` | planned control plane (Phase 2) |
| Node | `v24.22.1` | planned Next.js UI |
| Python | `3.14.6` | video-knowledge scripts and tests, analysis tools |
| FFmpeg / ffprobe | `9.0.2` | frame extraction, PTS mapping, contact sheets |
| PostgreSQL client | `psql (PostgreSQL) 17.12` | no server yet; planned store |
| `pi` | CLI present (`pi -p` verified working) | first runtime adapter candidate |
| `t3` | v0.1.13, server on `127.0.0.1:3773` | subject of decision D-009 |

## Variables, by name only

Required by the planned control plane (none set yet):

- `AIOS_DATABASE_URL` - local Postgres DSN.
- `AIOS_LISTEN_ADDR` - API bind address, default `127.0.0.1:8080`.
- `AIOS_WEB_ORIGIN` - allowed origin for the UI during development.

Read by the runtimes, never by this repo:

- Provider credentials live in `~/.pi/agent/auth.json` and per-host config. This repo reads none of
  them directly; adapters inherit the CLI's own environment.
- `DEEPAPI_API_BASE_URL` and its key are read by `dotfiles/skills/video-knowledge/scripts/transcript_provider.py:288-295`.
  Note from the security audit: the endpoint is env-overridable, so anything that writes the
  environment can redirect it.

## Ports

| Port | Owner |
|---|---|
| `3773` | T3 Code app (already listening) |
| `8080` | reserved for the planned API |
| `3000` | reserved for the planned Next.js UI |
| `3230` | the reference product in the video, not present here |

## Tests

- `dotfiles` video-knowledge: `python3 -m unittest discover -s . -p 'test_*.py'` from
  `skills/video-knowledge/tests`. Local only, no network, no database.
- `dotfiles` gates: `make check`. Hermetic, offline.
- This repo: no suite yet. The first one arrives with Phase 2 (Go tests plus one real `pi -p` smoke
  test behind a build tag).
