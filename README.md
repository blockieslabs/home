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
| [docs](https://github.com/blockieslabs/docs) | Architecture record: decisions, specifications, traces, schema, field guide | **active** |
| `spec` | Normative protocol text and JSON Schemas, split out of `docs` | planned |
| `core` | Document model, validator, transaction engine (Rust, WASM-capable) | planned |
| `adapters` | Script engines, effect executor, simulation services | planned |
| `host` | Session loop, persistence, views, grants | planned |
| `render` | Renderers and Type renderer packages | planned |
| `clients` | CLI, TUI, web, native desktop, mobile | planned |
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

The design is complete enough to implement against. Implementation has started in
[`blockieslabs/core`](https://github.com/blockieslabs/core) with Rust crates for BTS type
expressions, BENC canonical encoding, schema-shape validation, invariant/authority validation,
template operations, a deterministic transaction engine, a handle-based WASM boundary and a
conformance runner;
the docs repository carries a TypeScript + Effect reference oracle in `conformance/`.

- **71 decisions**, recorded and cross-checked for consistency.
- **Eight specification drafts** — core model, process, composite, value types, value stabilisation,
  effects, protocol, canonical encoding — with numbered requirements so they can be cited.
- **Four execution traces** that the specifications were derived from and are tested against.
- **A JSON Schema** with 29 conformance vectors, validated against a complete example World.
- **A performance analysis** with 120 findings across A0–A6, each with the technique that
  removes the cost without changing a trace.
- **A field guide** in HTML for learning the model.

Normative drafts now cover value types (BTS), value stabilisation (BVS), effects (BFX), the wire
protocol (BPR), and canonical encoding (BENC), with an executable TypeScript + Effect reference
oracle covering BENC, SCH, VAL, RT, and OP conformance vectors through Effect Schema, strict JSON
and the deterministic runtime harness. Host also provides a validated World policy editor API with authority previews, and the docs
repository now includes the Midnight Auction World fixture with initial auction conformance tests.
Clients now also include a browser demo (web-target WASM, SVG scene and a visual role/grant policy
editor with recent-events log, snapshot inspector and responsive styling), adapters include a
deterministic metered WASM step engine plus WAT and Rust binary fuel instrumentation for compiled
WASM modules, and auction conformance AU-1..AU-11 covers bidding increments, closed lots,
anti-sniping, role/member grants, payment completion/decline/abort and public-lens redaction.
Still open: formal ratification.

## Conventions

See [`CONVENTIONS.md`](CONVENTIONS.md). The short version: decisions are append-only,
specifications own meaning, the schema owns shape, and nothing is stored that can be derived.

## Licence

Undecided. Do not assume a licence until one is added.
