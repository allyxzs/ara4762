# Theatre Comedy Chronicler · ARA 4762

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4762/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4762/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Theatre Comedy Chronicler logo">

**theatre comedy chronicler with timeline, milestones, notes and retrospective.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

theatre comedy chronicler with timeline, milestones, notes and retrospective. The demo is offline and deterministic: same input, same output, every time.

- Write the rehearsal log while it is warm: what landed, what fell flat, and the note you will thank yourself for at the premiere.
- Comedy is timing with stakes: play the want seriously, land the turn cleanly, and never laugh at your own joke before the house does.
- Progress is information, not pressure: a slower rehearsal week is data for the plan, and rest and warm-up come before speed to the premiere.
- Everything stays on this device: export a local JSON backup you control; nothing about your productions or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:47620> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Memories to record (comic scenes)** = `48.0`
- **Already recorded** = `12.0`
- **Recorded per week** = `3.0`
- **Weeks of the retrospective** = `8.0`

Outputs:

- **Still to record**: `36.0`
- **Needed per week**: `4.5`
- **Projected recorded**: `36.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4762 demo
Theatre Comedy Chronicler
{"agent": "ara4762", "name": "Theatre Comedy Chronicler", "inputs": [48.0, 12.0, 3.0, 8.0], "result": [36.0, 4.5, 36.0, 25.0]}
$ ./bin/ara4762 calculate 48.0 12.0 3.0 8.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4762","port":47620}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your stage data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. Protected plays and texts appear only as short excerpts with credit; check performance rights before staging any work that is not yours. Comedy is timing with stakes: play the want seriously, land the turn cleanly, and never laugh at your own joke before the house does.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (47xx · Theatre, Stage & Performance).
