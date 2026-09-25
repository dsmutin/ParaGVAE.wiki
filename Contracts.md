# Contracts

Change a row only together with the test that locks it.

## Implementation table

| Contract | Implementation |
|----------|----------------|
| Single version source (`VERSION`) | `paragvae.__version__` reads `VERSION` |
| CLI `--version` and JSON run | baseline (`paragvae.cli.main`). `status` stays `baseline` |
| Pipeline result keys `status`, `ok`, `input_path` | baseline (`paragvae.baseline.run_pipeline`) |
| Conda-only scientific stack (`environment.yml`) | env file + `PYTHONPATH=src` |
| MetaMetro 0.16.0 or newer | `paragvae.metametro_path.ensure_metametro`. No checkout path in this repo |
| Mandatory pytest on every commit | `pytest -m mandatory` |
| Optional pytest on release / manual | `pytest -m optional` |
| Toy example runs the tool | `examples/toy/run.py` |
| English docs on public APIs | module and function docstrings |
| No `git push` unless the human asks | rule `no-push` |
| Training input is a MetaMetro `Cgt` | `load_cgt`, `cdbg_to_cgt`, `cgt_from_csr`. See [Data](Data) |
| New colourings are added in MetaMetro, not here | colouring arm reads columns MetaMetro already wrote |
| New benchmarks are added in MetaMetro, not here | `metametro benchbuild` |
| GCN training reads the CGT tensor | `cpp/gcn_train` via `paragvae.native`. No dense `N×N` adjacency |
| Other encoders | `src/paragvae/models/`. See [Package layout](Package-layout) |
| Hypothesis checks are one-factor and early-stopped | `research/<hypothesis>/` via `paragvae.suite` |
| Binning score is contig F1 and ARI | `paragvae.score` |
| AMBER `f1_score_seq` is a separate output stage | `paragvae.amber.score_bins` |
| Simulated evaluation id | `tax_id` on the `sim` row, fixed before reads are generated. Not Kraken, CheckM, or a mock |

Genome labels are used for the score and for choosing `k`. They are not features, edge weights, or colours, and they do not enter the default loss.
