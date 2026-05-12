# Contributing to exopet-registry-sandbox

This is a data repo: only `registry.csv`, `print_log.csv`,
`audit_log.csv`, and the Pages deploy workflow live here. All
schema, validator, and FE changes go in
[`MorePET/part-registry`](https://github.com/MorePET/part-registry).

Mutations to this repo arrive as Pull Requests opened by the FE / Rust
CLIs via the `ProposalSink` adapter (see code-repo
`decisions/ADR-019`). Do not push directly to `main` once branch
protection is enabled.