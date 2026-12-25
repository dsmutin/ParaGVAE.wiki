# Contracts

Change a row only together with the test that locks it.

## Implementation table

| Contract | Implementation |
|----------|----------------|
| Single version source (`VERSION`) | `paragvae.__version__` reads `VERSION` |
| CLI `--version` and JSON run | `paragvae.cli.main`. `paragvae INPUT` trains one arm on a built MetaMetro bench or a CGT directory and writes JSON with `status` `ok` (0.9.0, #245). No input exits 2; a bad input or `-o` path exits 1 with `paragvae: error: ...` (0.9.1) |
| Pipeline result keys `status`, `ok`, `input_path`, plus `input_kind`, `arm`, `clustering`, `seed`, `n_nodes`, `n_clusters`, `cluster_sizes`, `node_ids`, `clusters`, `metrics` | `paragvae.baseline.run_pipeline(input_path, arm=..., clustering=..., n_clusters=..., seed=...)`. `input_path` is required (`ValueError` if `None`). `metrics` is `null` without bench gold, else `f1`/`ari` from `paragvae.score.evaluate` |
| Conda-only scientific stack (`environment.yml`) | env file + `PYTHONPATH=src` |
| MetaMetro 0.37.0 or newer (`PIN` in `scripts/ci_install_metametro.sh`) | `paragvae.metametro_path.ensure_metametro`. No checkout path in this repo |
| Mandatory pytest on every commit | `pytest -m mandatory` |
| Optional pytest on release / manual | `pytest -m optional` (`tests/test_optional.py`: end-to-end `examples/toy/run.py` and SOTA encoder fits on `bubble_strain_3_n50`) |
| Toy example runs the tool | `examples/toy/run.py` builds the in-process bench `bubble_strain_3_n50` in a temp directory and runs the CLI on it; expects `status` `ok` |
| English docs on public APIs | module and function docstrings |
| No `git push` unless the human asks | rule `no-push` |
| Training input is a MetaMetro `Cgt` | `load_cgt`, `cdbg_to_cgt`, `cgt_from_csr`. See [Data](Data) |
| New colourings are added in MetaMetro, not here | `Arm.colourings`, `paragvae.colourings_used`, `--colourings` / `colourings.yaml` read any MetaMetro-registered colouring dynamically without code edits (`colouring_set` in `results.csv`; no silent k-means fallback on a bench) |
| New benchmarks are added in MetaMetro, not here | `metametro benchbuild` |
| GCN training reads the CGT tensor | `cpp/gcn_train` via `paragvae.native`. No dense `N×N` adjacency in the hypothesis grid (note: `transformer` in `models/arch.py` and `gps` in `models/sota.py` compute dense `N×N` global attention) |
| Other encoders | `src/paragvae/models/`. See [Package layout](Package-layout) |
| Hypothesis checks are one-factor and early-stopped | `research/<hypothesis>/` via `paragvae.suite` |
| Binning score is contig F1 and ARI | `paragvae.score` |
| AMBER `f1_score_seq` is a separate output stage | `paragvae.amber.score_bins` |
| Simulated evaluation id | `tax_id` on the `sim` row, fixed before reads are generated; enforced by `paragvae.provenance_checks` (`simulation_tax_ids`, `assert_labels_are_simulation_taxids`, `assert_training_inputs_hide_labels`). Not Kraken, CheckM, or a mock |

Genome labels are used for the score and for choosing `k`. They are not features, edge weights, or colours, and they do not enter the default loss.

## Dynamic colouring sets and `colourings.yaml` (`#203`)

Arms select MetaMetro colourings dynamically via `Arm.colourings`, CLI `--colourings` (repeatable, e.g. `--colourings composition_kmeans --colourings composition_kmeans+decaying`), or `config["colourings"]` (list of colouring-set specs or `{arm_name: [colouring_name, ...]}` mapping). Any colouring registered in MetaMetro (including runtime test registrations) is resolved via `metametro.bench.colourings` and loaded with `load_bench_cgt(bench_dir, namespaces=...)`.

- **Failure policy:** Unknown colouring names, missing bench layers, empty layers (zero painted nodes), and local k-means requests (`composition_kmeans_local` / `kmeans_raw`) on a MetaMetro bench raise `ValueError`. (`as_built` loads all colour layers already on the graph as one combined matrix and checks that the combined matrix has painted nodes rather than rejecting an individual unused layer separately.) Non-bench graphs (`metametro_bubble`, VAEGbin bundles) support only `uncoloured` or explicit local k-means (`kmeans_raw` / `composition_kmeans_local`).
- **Output files:** `results.csv` includes `colouring_set` (and `coloring_source`) on every row. `colourings.yaml` is written next to `results.csv` (recorded as `colourings_file: colourings.yaml` in `provenance.txt`) with keys `hypothesis`, `colourings_used`, `arms`, `datasets` (per-dataset `origin` and per-arm metadata), and `dataset_origins`.
- **`colourings_used` schema (matches `metaMalevich`):**
  - `name`: registered MetaMetro colouring name (or explicit local k-means variant).
  - `namespace`: colour-dictionary namespace (`null` for `as_built`).
  - `variant`: colouring variant name.
  - `method`: human-readable method description.
  - `parameters`: parameters read from bench `manifest.yaml` or defaults.
  - `source`: `{"tool": "metametro", "version", "commit"}` for benches, or `{"tool": "paragvae", "module": "paragvae.graphs.composition_colors"}` for local k-means on non-bench graphs.
  - `status`: `"applied"` (or `"skipped"` for unapplied requested entries via `describe_colourings`; missing bench layers raise `ValueError` during runs).
  - `n_colour_ids`: number of distinct `color_id` entries in that namespace.
