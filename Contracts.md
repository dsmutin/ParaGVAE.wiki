# Contracts

Change a row only together with the test that locks it.

## Implementation table

| Contract | Implementation |
|----------|----------------|
| Single version source (`VERSION`) | `paragvae.__version__` reads `VERSION` |
| CLI `--version` and JSON run | `paragvae.cli.main`. `paragvae INPUT` trains one arm on a built MetaMetro bench or a CGT directory and writes JSON with `status` `ok` (0.9.0, #245). No input exits 2; a bad input or `-o` path exits 1 with `paragvae: error: ...` (0.9.1) |
| Pipeline result keys `status`, `ok`, `input_path`, plus `input_kind`, `arm`, `clustering`, `seed`, `n_nodes`, `n_clusters`, `cluster_sizes`, `node_ids`, `clusters`, `metrics` | `paragvae.baseline.run_pipeline(input_path, arm=..., clustering=..., n_clusters=..., seed=...)`. `input_path` is required (`ValueError` if `None`). `metrics` is `null` without bench gold, else `f1`/`ari` from `paragvae.score.evaluate` |
| Conda-only scientific stack (`environment.yml`) | env file + `PYTHONPATH=src` |
| MetaMetro 0.16.0 or newer | `paragvae.metametro_path.ensure_metametro`. No checkout path in this repo |
| Mandatory pytest on every commit | `pytest -m mandatory` |
| Optional pytest on release / manual | `pytest -m optional` |
| Toy example runs the tool | `examples/toy/run.py` builds the in-process bench `bubble_strain_3_n50` in a temp directory and runs the CLI on it; expects `status` `ok` |
| English docs on public APIs | module and function docstrings |
| No `git push` unless the human asks | rule `no-push` |
| Training input is a MetaMetro `Cgt` | `load_cgt`, `cdbg_to_cgt`, `cgt_from_csr`. See [Data](Data) |
| New colourings are added in MetaMetro, not here | `Arm.colourings`, `paragvae.colourings_used`, `--colourings` / `colourings.yaml` read any MetaMetro-registered colouring dynamically without code edits (`colouring_set` in `results.csv`; no silent k-means fallback on a bench) |
| New benchmarks are added in MetaMetro, not here | `metametro benchbuild` |
| GCN training reads the CGT tensor | `cpp/gcn_train` via `paragvae.native`. No dense `N×N` adjacency |
| Other encoders | `src/paragvae/models/`. See [Package layout](Package-layout) |
| Hypothesis checks are one-factor and early-stopped | `research/<hypothesis>/` via `paragvae.suite` |
| Binning score is contig F1 and ARI | `paragvae.score` |
| AMBER `f1_score_seq` is a separate output stage | `paragvae.amber.score_bins` |
| Simulated evaluation id | `tax_id` on the `sim` row, fixed before reads are generated. Not Kraken, CheckM, or a mock |

Genome labels are used for the score and for choosing `k`. They are not features, edge weights, or colours, and they do not enter the default loss.
