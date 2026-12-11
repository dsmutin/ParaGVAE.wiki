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

1. Mandatory contracts: `pytest -m mandatory` (version file, CLI JSON, hypothesis names, label alignment, the taxid guard).
2. Toy: `python examples/toy/run.py`. The JSON `status` is `ok`, with 205 nodes, 3 clusters, and `metrics`.
3. Required CI on every push and pull request: `required-tests.yml`.
4. Full suite on a release or a manual run: `full-tests.yml` (mandatory, optional, and the toy).
5. Hypothesis grid: `python research/run_all.py`. Two seeds, early stopping, one provenance file per hypothesis.

CLI and `run_pipeline` contracts are in `tests/test_baseline.py`, `tests/test_cli.py`, `tests/test_integration.py`, and `tests/test_cli_validation.py` (built in-process benches `bubble_strain_3_n50` and `mock_chain`). At 0.9.1: mandatory `pytest -m mandatory` gives 207 passed, 2 skipped, 1 deselected; the full suite gives 208 passed, 2 skipped (spb/roxel not built).

The grid score is contig F1 plus ARI. AMBER `f1_score_seq` is a later stage, optional when gold is missing (`amber: auto` or `amber: false`). See [How we score](How-we-score).
