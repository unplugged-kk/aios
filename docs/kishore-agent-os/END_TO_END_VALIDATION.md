# END_TO_END_VALIDATION - what was actually run

Verified 2026-11-29 on this machine. Everything below was executed in this session; anything not run is
listed at the end and was not run.

## Environment

macOS arm64. `ffmpeg 9.0.2`, `python3 3.14.6`, `go1.26.10`, `node v24.22.1`, `psql 17.12`,
`pi` CLI (headless `-p` verified), `t3` v0.1.13 (listening on `127.0.0.1:3773`). No database server for
this project.

## Video pipeline (the analysis behind the knowledge library)

| Step | Command | Result |
|---|---|---|
| Download | `python3 -m yt_dlp -f 'bv*[height<=1080]+ba' --merge-output-format mp4 ...` | `source.mp4` 246 MB, 1550.234 s, 60 fps CFR, 1920x1080, 93,009 source frames |
| Captions | `--write-auto-subs --sub-langs en-orig` | `source.en-orig.json3`, 683 events, 0.32 s to 1547.68 s |
| Frames at 2 FPS | `visual_sampler.py ... --fps 2 --contact-sheets` | **3,100 frames**, interval 0.5 s, `frame-manifest.json` with `showinfo` PTS and nearest source-frame PTS |
| Contact sheets | same run | 124 sheets, 25 frames each, plus `sheet-manifest.json` |
| OCR | `tools/ocr` (Apple Vision) over all frames | 3,100 JSON files, 0 failures |
| Scene grouping | `tools/frame-states.py` | 353 pixel scenes |
| Keyframes | `tools/pick-keyframes.py` | 372 text keyframes (Jaccard < 0.75 or 20 s) |
| Vision pass | `tools/vision-batch.py --workers 4` | 372/372 frames described, 0 failures |
| Slides | `tools/transcribe-slides.py` | 29 of 36 deck slides, twice (deepseek then sonnet) |
| Prompt | `tools/transcribe-prompt.py` + `order-prompt.py` | 21 sections, 99 lines, 18 of 20 STEP headings |
| Ledger | `tools/build-ledger.py` | 87 claims; quality report 11 requirements, 8 known gaps |

Slide and card agreement between the two transcription passes: 1 of 29 headings, 7 of 29 card lists;
all resolved in favour of the pass that read more text.

## Test suites

| Suite | Command | Result |
|---|---|---|
| `dotfiles` video-knowledge | `python3 -m unittest discover -s . -p 'test_*.py'` | `Ran 36 tests`, `OK` (0.480 s) |
| `dotfiles` gates | `make check` | exit 0; node runner `tests 52`, `skipped 0`, `todo 0`; selftest all passed |
| this repo | none | no suite exists |

## Git

`main` at `83c9c29f63c96e031823213150d6f1c9264eb414`, upstream `origin/main`, 0 ahead / 0 behind,
working tree clean at verification. `collab/chatgpt` at the same SHA. `collab/chatgpt` was rebased onto
the remote's initial commit `d69b6dd42ed93860a0513e2543e061eae7adcedf`; no force-push was used.

## Not run, and therefore not claimed

- No CI run was observed for either repo. All results above are local.
- No T3 workflow was started (`workflowsEnabled` is off; switching it on is the owner's call).
- No MCP server was launched; reachability of the 5 servers in `dotfiles/mcp/servers.json` is unverified.
- No live runtime adapter test: `claude --print`, `codex exec`, `opencode run`, `cursor agent -p` were
  read from `--help` output, not executed.
- The prompt pass was not re-run on the second model; only the slides were.
- The transcript was not independently verified; it remains supporting evidence only.
