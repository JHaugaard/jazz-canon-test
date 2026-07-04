# jazz-canon-test

A benchmark packet: everything a model needs to build *The Jazz Canon* app
independently, without seeing the existing reference implementation. Built
2026-07-01 from the real, shipped `_jazzcanon` production dataset.

## What's in here

| Path | What it is |
|------|------------|
| `BRIEF.md` | The assignment — what to build, requirements, scope. Start here. |
| `data/` | **The data contract you build against** — `albums.json`, `details.json`, `graph.json` (+ `MANIFEST`). This is the data interface. |
| `style-guide.md` | Locked visual identity (color, type). Fixed constraint, not a starting point. |
| `brand/` | Logo mark, favicon, and lockup SVGs. |
| `docs/genre-definitions.md` | Canon scope rules (what counts as in/out of genre). |
| `db/` | **Provenance only** — the raw Postgres schema + dump the contract was generated from. Not needed to build; do not restore it. |

**Not included, on purpose:** any application source code, the D3/force-graph
implementation, the timeline layout algorithm, component structure, or the
Disco UI-reference screenshots used as inspiration for the original build. The
point of this packet is to test independent execution of the brief in `BRIEF.md`
— handing over the solved UI would defeat that.

## The data (ready to use)

The model builds against **`data/`** — three JSON files, no database step:

| File | What it is |
|------|------------|
| `data/albums.json` | 100 albums (id, title, artist, year, label, catalog, style, `artUrl`, `appleAlbumId`). |
| `data/details.json` | Per-album deep-dive detail keyed by album id: description, recording dates, studios, full tracklist with per-track personnel + epistemic labels, and de-duplicated album personnel. |
| `data/graph.json` | Personnel Network backing data: `people` (id → name) and `edges` (person ↔ album, with instrument + epistemic). |
| `data/MANIFEST` | Snapshot date + counts (100 albums / 567 people / 666 tracks / 670 performances). |

`BRIEF.md` §6 documents the fields. This is the **settled data plan** — the test is
no longer "design a data-serving layer," it's "build the app well against a clean
contract." That's deliberate: the right way to serve this data is decided, so the
evaluation spends its attention on the UI/UX and the graph instead.

## `db/` — provenance only (do not restore)

`db/` retains the raw Postgres schema + dump the contract was generated from, kept
purely as a reference trail. You do **not** need it to build, and restoring it is
not part of the task. (It's how the contract was produced, via the reference
project's `mccoy-tyner` pipeline; `db/album.csv` + `db/person.csv` carry the `album`
and `person` tables with a pgvector embedding column stripped — irrelevant here.)

## Using this with a model (e.g. Claude Fable 5)

Suggested framing when you hand this over:

> I'm going to give you a complete spec (`BRIEF.md`), a locked visual identity
> (`style-guide.md` + `brand/`), and the real, curated data as a ready-to-use JSON
> contract (`data/`). The data plan is settled — you load the provided JSON, you
> don't design a data layer or restore a database. Propose your framework, graph
> library, and hosting, then build the UI/UX and the Personnel Network graph
> yourself. A reference implementation already exists but isn't part of this packet
> — I want your independent execution, not a reproduction. Ask me anything the
> brief doesn't answer, then go.

Attach or paste in the full contents of this directory (or point the model at
it if it has repo/file access) along with that framing.

## Provenance

The `data/` contract is a point-in-time snapshot published 2026-07-03 by the
reference project's `mccoy-tyner` pipeline (`scripts/publish.sh`), generated
directly from the `_jazzcanon` source of truth — the same data the shipped site
runs on. To refresh for a future test run (if the canon has grown), re-run
`publish.sh` and copy the new `snapshots/canon-<date>/*.json` into `data/`. The
`db/` dump is an older (2026-07-01) provenance copy.
