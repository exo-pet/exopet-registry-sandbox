# exopet-registry-sandbox

Operator data for [`MorePET/part-registry`](https://github.com/MorePET/part-registry) —
`registry.csv`, `print_log.csv`, `audit_log.csv`. See that repo's
[`decisions/ADR-019`](https://github.com/MorePET/part-registry/blob/main/decisions/ADR-019-proposal-sink-port.md)
for the code/data split rationale and
[`decisions/ADR-013`](https://github.com/MorePET/part-registry/blob/main/decisions/ADR-013-parts-registry-web-app.md)
for the PR-driven mutation model.

## How to interact

Reads + writes flow through the part-registry FE (deployed to GitHub Pages
from this repo via the [`pages.yml`](.github/workflows/pages.yml) workflow)
or via the Rust CLIs (`mint` / `label` / `bind`) in the code repo
with `PART_REGISTRY__REPO__DATA_REPO_URL=https://github.com/exo-pet/exopet-registry-sandbox`.

Mutations open PRs via the `ProposalSink` adapter (ADR-019) — no
direct commits to `main` from operators. Branch protection lands
once the org plan supports it (see
[`MorePET/part-registry#issue?`](https://github.com/MorePET/part-registry/issues) or the
upgrade-tracking issue in this repo).

## Schemas

- **`registry.csv`** — canonical part records, sorted by ID. Header:
  `id,status,minted_at,batch,bound_at,type,description,vendor,part_number,location,notes`.
- **`print_log.csv`** — append-only print events per ADR-015. Header:
  `id,printed_at,printed_by,layout,size_mm,extra,copies,output_mode,batch_label`.
- **`audit_log.csv`** — append-only audit trail per ADR-022 with
  forward-compat signature + chain-hash columns (ADR-023). Header:
  `request_id,timestamp,actor,action,target,before,after,extra,signatures,chain_hash`.

## Bundle provenance

Each Pages deploy records the consumed code-repo release tag + commit
in the build's `BUNDLE_METADATA.json`. Match a deployed site back to
its source by inspecting the published bundle.