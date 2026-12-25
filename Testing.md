# Testing

## Test data

| Path | Role |
|------|------|
| `examples/toy/` | `run.py` builds the in-process bench `bubble_strain_3_n50` in a temp directory; nothing is written into the repository |
| `tests/` | Contract tests. No large assemblies in git |
| `intermediates/<dataset>/cgt/` | Cached MetaMetro CGT for a later reload |
| `configs/datasets.yaml` | VAEGbin bundle folders. MetaMetro is imported, not pathed here |

External assemblies stay outside the repository. A graph that exists only inside a test file stays there. The MetaMetro bubble used by tests is a fixture, not a new benchmark.

## Integrative testing

1. Mandatory contracts: `pytest -m mandatory`. Covers the core package contracts, including `VERSION`, CLI and `run_pipeline` JSON, hypothesis and dynamic-colouring contracts (`colourings.yaml`), MetaMetro CGT and bench loaders (`>= 0.37.0`, failing with `ImportError` if absent), native `cpp/gcn_train` (`g++`), AMBER scoring (`amber.py` / `cami-amber`), SSL, provenance and taxid guards (`provenance_checks`), GNN features and adapter (`gnn_features`, `gnn_adapter`), and `cite/tools.bib`.
2. Optional suite: `pytest -m optional` (`tests/test_optional.py`), running end-to-end `examples/toy/run.py` and SOTA encoder fits (`mixhop`, `jknet`, `gps`, `unet`, `han`, `diffpool`) on `bubble_strain_3_n50`.
3. Toy: `python examples/toy/run.py`. The JSON `status` is `ok`, with 205 nodes, 3 clusters, and `metrics`.
4. Required CI on every push and pull request: `required-tests.yml` (creates the conda env, runs `bash scripts/ci_install_metametro.sh`, then `pytest -m mandatory`).
5. Full suite on a release or a manual run: `full-tests.yml` (runs `bash scripts/ci_install_metametro.sh`, `pytest` for mandatory + optional, `examples/toy/run.py`, DS examples import and `_index()` checks plus full `examples/DS/run_all.py` when `VAEGBIN_DATA` is set, and any extra `examples/*/run.py`, `examples/*/pipeline.sh`, and `vignettes/*`).
6. Hypothesis grid: `python research/run_all.py`. Two seeds, early stopping, one provenance file per hypothesis.

CLI and `run_pipeline` contracts are in `tests/test_baseline.py`, `tests/test_cli.py`, `tests/test_integration.py`, and `tests/test_cli_validation.py` (built in-process benches `bubble_strain_3_n50` and `mock_chain`). Two DS tests skip when the optional `spb_transit` / `roxel` geometric benches are not built locally.

The grid score is contig F1 plus ARI. AMBER `f1_score_seq` is a later stage, optional when gold is missing (`amber: auto` or `amber: false`). See [How we score](How-we-score).
