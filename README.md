# Blockies

An agent-operated visualization platform. Users provide information and intent; external AI
agents build and operate a visual World out of a small, deliberately fixed vocabulary of
Blockies. Expression comes from composition and interaction, never from inventing new
primitives.

This repository is the entry point for the organisation. It holds the map, the conventions, and
the bootstrap script — not the code.

## Start here

```bash
git clone https://github.com/blockieslabs/home.git
cd home
./bootstrap.sh          # clones the sibling repositories next to this one
```

Then open `../docs/html/index.html` in a browser. It is a linked field guide that explains the
whole architecture in plain language, with diagrams and a glossary.

## Repositories

| Repository | What it is | Status |
|---|---|---|
| [docs](https://github.com/blockieslabs/docs) | Architecture record: decisions, specifications, traces, schema, field guide | **ratified** |
| `spec` | Normative protocol text and JSON Schemas, split out of `docs` | planned |
| [core](https://github.com/blockieslabs/core) | Document model, validator, transaction engine (Rust, WASM-capable) | **active** |
| [adapters](https://github.com/blockieslabs/adapters) | Script engines, effect executor, fuel instrumentation | **active** |
| [host](https://github.com/blockieslabs/host) | Session loop, persistence, views, grants | **active** |
| [render](https://github.com/blockieslabs/render) | Renderers and Type renderer packages | **active** |
| [clients](https://github.com/blockieslabs/clients) | CLI, TUI, web, native desktop, mobile | **active** |
| `operators` | Agent adapters, package sources | planned |

One repository per architecture level. A level gets a repository when it has something to build,
not before.

## The stack

```mermaid
flowchart TB
  A6["A6 Operators<br/>humans · agents · automation"] --> A5["A5 Clients<br/>CLI · TUI · web · native · mobile"]
  A5 --> A4["A4 Presentation<br/>renderers · Blueprints · LOD"]
  A4 --> A3["A3 Host &amp; Session<br/>loop · views · grants · persistence"]
  A3 --> A2["A2 Adapters<br/>script engines · effects · simulation"]
  A2 --> A1["A1 Core<br/>document · validator · transactions"]
  A1 --> A0["A0 Protocol<br/>ontology · schemas · conformance"]
```

Dependencies point up only. No layer reaches past its neighbour.

## What exists today

The 0.x protocol is **ratified** (decision 0016, 2026-12-18): eight specifications (BCM, BPS,
BCS, BTS, BVS, BFX, BPR, BENC), 262 requirement definitions, and 72 decisions, evidenced in the
`docs` review 0004 and guarded by conformance vectors.

- **A1 core** (`blockieslabs/core`): Rust crates for BTS value types, BENC canonical encoding,
  schema and world validation, template operations, deterministic transaction engine,
  handle-based WASM boundary, and conformance runner — 36 tests passing.
- **A2 adapters** (`blockieslabs/adapters`): Effect Schema step ABI, QuickJS sandbox runner,
  deterministic metered WASM step engine, post-commit effect executor, and WAT + Rust binary fuel
  instrumentation for compiled WASM modules — 30 Vitest + 4 Rust tests passing.
- **A3 host** (`blockieslabs/host`): single-writer Effect loop, atomic memory/SQLite stores,
  view/grant filtering and public-lens redaction, startup effect recovery, `WasmCorePort`, and a
  validated policy editor API — 19 tests passing.
- **A4 render** (`blockieslabs/render`): read-only renderer contract, digest-pinned registry,
  scene composition, SVG preview — 6 tests passing.
- **A5 clients** (`blockieslabs/clients`): runnable CLI demo and responsive Vite browser
  Midnight Auction demo over web-target WASM with auction step callbacks, effect outbox
  approve/decline/resend flow, public/operator lens projection, event log, snapshot inspector, and
  visual role/grant policy editor — 11 tests passing plus a passing web build.
- **A0 docs** (`blockieslabs/docs`): decisions, ratified specifications, traces, JSON Schema,
  fixtures, field guide, and a 178-test TypeScript + Effect conformance oracle covering BENC,
  schema, validator, runtime, template operations, and auction vectors AU-1..AU-11.

The planned `spec` repository split and A6 `operators` adapters are future work; the shipped stack
and field guide already run end to end.

## Conventions

See [`CONVENTIONS.md`](CONVENTIONS.md). The short version: decisions are append-only,
specifications own meaning, the schema owns shape, and nothing is stored that can be derived.

## Licence

Undecided. Do not assume a licence until one is added.
