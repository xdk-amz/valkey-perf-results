# Valkey performance results

Benchmark results for Valkey, one `vpb-result` file per run, and the static site built from them.

| Path | Holds | Updated by |
|---|---|---|
| `data/official-ci/<run id>.json` | Continuous benchmark runs of valkey-io/valkey unstable | CI on the benchmark repo |
| `data/curated/<owner>/<run id>.json` | Runs a maintainer curated, such as the two builds of a PR comparison | Pull request from that owner |
| `data/community/<run id>.json` | Runs anyone contributed | Pull request |
| `data/fork/<owner>/<repo>/<run id>.json` | Runs of a fork | Pull request from that fork's owner |
| `data/lineage-<lineage>-<node>-<screen\|certify>-<date>/<run id>.json` | One lineage node's runs | `python -m dashboards.explorer publish` |
| `data/pr-<repo>-<number>-<date>/<run id>.json` | One pull request's runs | `publish` |
| `data/version-matrix-<span>-<date>/<run id>.json` | One version matrix | `publish` |
| `metrics.json` | Every metric's name, unit, better direction and bar | This repo |
| `VPB_PIN` | The explorer commit the checks and the site use | `pages.yml` |
| `.github/workflows/validate.yml` | Format, fingerprint, location and identifier checks on every push and pull request | This repo |
| `.github/workflows/pages.yml` | Builds the site from `data/` and deploys it to GitHub Pages | This repo |

The views, the validator and `publish` come from `dashboards/explorer` on the default line of [xdk-amz/valkey-perf-benchmark](https://github.com/xdk-amz/valkey-perf-benchmark), pinned by the commit in `VPB_PIN`. The format is described in its `SCHEMA.md`.

`pages.yml` builds at the pin on every push to `seed`. Twice an hour, on a manual run, or on a `repository_dispatch` of type `vpb-default-line`, it reads the head of that default line, commits it to `VPB_PIN` when it moved, and rebuilds at the new pin. Each page's footer names the commit it was built with.

To publish runs from a checkout of the explorer:

```
python -m dashboards.explorer publish --dataset <data set> --repo ../valkey-perf-results <run files...>
```

To check and build locally from a checkout of that repo:

```
python3 -m dashboards.explorer check ../valkey-perf-results/data --data-root ../valkey-perf-results/data --metrics ../valkey-perf-results/metrics.json
python3 -m dashboards.explorer build ../valkey-perf-results/data --metrics ../valkey-perf-results/metrics.json --out site
```
