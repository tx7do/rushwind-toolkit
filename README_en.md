<div align="center">

<img src="assets/logo/rushwind-icon.svg" alt="RushWind Toolkit" width="128">

# RushWind Toolkit

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Rust](https://img.shields.io/badge/Rust-1.81+-DEA584?logo=rust)](https://www.rust-lang.org/)
[![last commit](https://img.shields.io/github/last-commit/tx7do/rushwind-toolkit?label=last%20commit&color=8A8A2E)](https://github.com/tx7do/rushwind-toolkit/commits)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-2EA043)](https://github.com/tx7do/rushwind-toolkit/pulls)
[![CI](https://github.com/tx7do/rushwind-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/tx7do/rushwind-toolkit/actions/workflows/ci.yml)

[中文](./README.md) | **English** | [日本語](./README_ja.md)

**The RushWind ecosystem toolkit — the `rush` CLI, the `rush-gen` core library, and the `rush-ui` desktop shell.**

</div>

---

The development chain of [RushWind](https://github.com/tx7do/rushwind) (a Rust
microservice framework) and
[rushwind-admin](https://github.com/tx7do/rushwind-admin) (a contract-driven
admin scaffold) contains gaps that genuinely exist and have no counterpart on
the RushWind side. This repository fills only those — not an everything-box:

- **No duplicating framework-side generation**: contract and route generation
  is already covered by rushwind-gen-http inside `build.rs` (protos in; route
  tables, error mappings, and service traits out, zero hand-written routing);
- **No duplicating the cargo ecosystem**: watching and cross-compilation
  belong to existing tools.

The gaps this repository fills:

- **Full backend entity-chain generation** —
  [`rush gen entity`](./docs/rush-gen-entity.md) (Chinese): dual proto faces +
  SeaORM entity + repo + service impl + registration points + manifest
  rebuild, a compilable skeleton in one command;
- **Frontend CRUD page-group generation** —
  [`rush gen pages`](./docs/rush-gen-pages.md) (Chinese): React / Vben /
  Element stacks, templates based on each stack's real in-repo page chains;
- **A supporting cast**: downstream adoption
  ([adopt](./docs/rush-adopt.md) (Chinese)), contract manifests
  ([manifest](./docs/rush-manifest.md) (Chinese)), database introspection
  ([db-pull](./docs/rush-db-pull.md) (Chinese)), project scaffolding
  ([new](./docs/rush-new.md) (Chinese)), differential testbeds
  ([testbed](./docs/rush-testbed.md) (Chinese)), environment checkups
  ([doctor](./docs/rush-doctor.md) (Chinese)).

## Install

```shell
cargo install --git https://github.com/tx7do/rushwind-toolkit rush-cli
```

## Quick start

**One-minute scaffold tour** (memory variant, zero external dependencies):

```shell
rush new my-server && cd my-server && cargo run
# follow the prompts to curl /health, /wired, /items
```

**Full-chain generation of one entity in a rushwind-admin downstream repo**
(backend + frontend + menu):

```shell
rush gen entity widget --field code:string --field label:string --code-field code
rush gen pages widget
```

Each command's semantics, generated artifacts, and notes are in the
[command docs](#commands) (Chinese).

## Commands

| Command | What it does |
|:---|:---|
| [`rush adopt`](./docs/rush-adopt.md) | Take the rushwind-admin snapshot over from "upstream mirror" to an owned downstream repo (rebuild both MANIFESTs + strip CI sync gates) |
| [`rush manifest`](./docs/rush-manifest.md) | Verify / rebuild / watch the sha256 manifests of the proto and react sync surfaces |
| [`rush db-pull`](./docs/rush-db-pull.md) | Introspect a deployed database's schema and reverse-derive `.rush/*.json` entity specs |
| [`rush gen entity`](./docs/rush-gen-entity.md) | Full backend chain generation for a domain entity (dual proto faces + entity + repo + service + registrations) |
| [`rush gen pages`](./docs/rush-gen-pages.md) | Frontend CRUD page-group generation (React / Vben / Element stacks) |
| [`rush gen undo`](./docs/rush-gen-undo.md) | Roll back all generated artifacts of one entity via its spec file (database tables untouched) |
| [`rush new`](./docs/rush-new.md) | New-project scaffolding (memory / sqlite / postgres variants + whole-tree external-template copy) |
| [`rush testbed`](./docs/rush-testbed.md) | Differential testbed orchestration and JSONL report summaries (never starts docker for you) |
| [`rush doctor`](./docs/rush-doctor.md) | Environment checkup: every external dependency of the toolkit probed in one shot |

Global `--json`: all reports print as JSON, machine-readable.

## Repository layout

```
rushwind-toolkit/
├── crates/
│   ├── rush-cli/     # the `rush` executable entry (clap command surface)
│   └── rush-gen/     # core library: adopt + dual manifest algorithms + entity/page generation + scaffolding + testbed
├── apps/
│   └── rush-ui/      # desktop shell (Tauri 2, calls rush-gen in-process; workspace-excluded)
└── docs/             # per-command deep docs (linked above, Chinese)
```

Core library and CLI are separate: the `rush-ui` desktop shell reuses
`rush-gen` directly, not through the CLI.

## Related repositories

- [rushwind](https://github.com/tx7do/rushwind) — the Rust microservice framework itself
- [rushwind-admin](https://github.com/tx7do/rushwind-admin) — the contract-driven admin scaffold

## License

[MIT](./LICENSE)

<div align="center">

**"Swift as the wind."** — Sun Tzu, *The Art of War* (「其疾如風」)

</div>
