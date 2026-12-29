# Field Atlas · ARA 5998

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5998/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5998/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Field Atlas logo">

**Trilingual catalog of the 98 agents of the ARA 59xx Field, Agriculture & Rural Life family, with search and theme/role filters.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Trilingual catalog of the 98 agents of the ARA 59xx Field, Agriculture & Rural Life family, with search and theme/role filters. The demo is offline and deterministic: same input, same output, every time.

- Search by number, name, theme or role in any of the three languages; filters combine with the text search.
- 98 agents ara5900–ara5997 plus this hub, across 20 themes and 5 roles (Planner, Organizer, Chronicler, Guide, Curator).
- Everything stays on this device: nothing about your property, animals, customers or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:59980> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Agents in the catalog** = `98.0`
- **Agents catalogued with real names** = `98.0`
- **Agents reviewed per pass** = `20.0`
- **Review passes planned** = `5.0`

Outputs:

- **Agents still awaiting publication**: `0.0`
- **Needed per pass**: `0.0`
- **Projected catalogued**: `98.0`
- **Catalogued share (%)**: `100.0`

```console
$ ./bin/ara5998 demo
Field Atlas
{"agent": "ara5998", "name": "Field Atlas", "inputs": [98.0, 98.0, 20.0, 5.0], "result": [0.0, 0.0, 98.0, 100.0]}
$ ./bin/ara5998 calculate 98.0 98.0 20.0 5.0 1
```

![Agents per role](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual catalog UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5998","port":59980}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual catalog page (EN default, PT, ES, preference saved in `localStorage`) embeds the 98 agents with search and theme/role filters; specs pin the catalog, the demo and the limits.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your property, crops, animals and notes never leave this machine.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. It does not replace a qualified agronomist, veterinarian or emergency services, gives no personalized agronomic or veterinary recommendation and promises no yield or price. Animal handling, pests, health and emergencies are educational only.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (catalog of 98, hand-checked case, search/filters, educational limits in the three languages, trilingual page, accessibility example, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (59xx · Field, Agriculture & Rural Life).
