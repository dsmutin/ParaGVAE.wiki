# Package layout

New methods go in `src/paragvae/models/`. Error-analysis code goes in `src/paragvae/ds/`. Do not start a sibling checkout for a method that belongs in this tool. `examples/DS/` only launches that analysis; the implementation is `paragvae.ds`.

```
src/paragvae/
  models/     encoders, heads, SSL, leakage, line-graph flip, bioloss, cluster_methods, candidates
  ds/         loaders (`load_vaegbin`, `load_phage`, `load_geometric`) and error-analysis tables (`analyze`, `route_cohesion`)
  cli, baseline, graphs, train, study, suite, score, amber, native, cache, plots
  colourings_used, run_record, provenance_checks, completion, heldout
  gnn_features, gnn_adapter, metametro_path, optim
research/
  run_hypothesis.py, run_all.py, run_registry.py
scripts/
  ci_install_metametro.sh   pinned MetaMetro tag (`PIN`) and install helper (local & CI)
```

`scripts/ci_install_metametro.sh` holds the single source of truth `PIN` for the required MetaMetro tag and installs it in editable mode into the active conda environment after `conda env create -f environment.yml` (used both locally and in GitHub Actions).

The top-level shims `paragvae.arch`, `paragvae.ssl`, `paragvae.heads`, `paragvae.leakage`, `paragvae.flip`, `paragvae.bioloss`, and `paragvae.cluster_methods` re-export the public symbols of the corresponding modules under `models/` (using explicit named imports, not `import *`, so private helpers are not re-exported).

## Encoders (`models/arch.py`, `models/sota.py`)

All of them take a coloured graph tensor. The default loss is edge binary cross-entropy. Evaluation taxids are not an input.

| Name | What it is |
|------|------------|
| `gcn` | Normalized sparse multiply. The hypothesis grid uses the C++ two-layer version |
| `sage` | Self features plus a neighbour aggregate |
| `gat` | One-head attention over neighbours |
| `transformer` | One global attention block (dense `N×N` attention, `O(N²)` memory), a residual, then one GCN block. The May config used four heads |
| `joint` | A linear VAE whose sample is the GCN input. The embedding concatenates both |
| `mixhop` | Identity, one hop, and two hops, concatenated |
| `jknet` | Every GCN layer is kept and concatenated |
| `gps` | A local GCN block plus one global attention block (dense `N×N` attention, `O(N²)` memory) |
| `unet` | Two-level encoder with a skip into the decoder |
| `han` | The adjacency and its square, mixed by a learned gate |
| `diffpool` | Soft assignment into a few clusters, a coarse GCN, then an unpool |

## Beside the encoder

| Module | Role |
|--------|------|
| `models/heads.py` | Node classes, multi-label edge classes, or both. One edge may carry several classes |
| `models/ssl.py` | Samovar → ISS → MEGAHIT → Kraken2 → CFA colours → a class-weighted supervised GCN. External binaries are required only when that plan runs |
| `models/leakage.py` | Decayed labels from an observed-node mask. Off unless a caller passes that mask |
| `models/flip.py` | Line graph: each undirected edge becomes a node. Embeddings can be averaged back onto the original nodes |
| `models/candidates.py` | `published_colouring` and `colour_assignment` (the tensor colour mask), `feature_kmeans` (no graph), `patch_transformer_gcn` (mix feature slices, then the GCN). Clustering of a GCN embedding is `score.cluster_embedding` / the `clustering` hypothesis, not `vaegcn_*` wrappers. `flip.cluster_embeddings` was merged into `cluster_kmeans`. |
| `models/bioloss.py` | Biological auxiliary loss (`loss="biological"` in `models/arch.py::LOSSES`): `BioTargets`, `load_kraken_targets`, `biological_gradient` (edge loss + taxonomy consistency + abundance `1 - R²` from Kraken calls; excluded from valid pre-generation taxid completion runs) |
| `models/cluster_methods.py` | `cluster_kmeans` (k-means), `cluster_vamb` (NumPy iterative medoid in the VAMB style), and `cluster_hdbscan` (HDBSCAN with `min_cluster_size=5`, `min_samples=2`, noise `-1` assigned to the nearest cluster centroid). The six-hypothesis grid uses k-means and average linkage only |
| `provenance_checks.py` | Pre-generation `sim` taxid enforcement (`simulation_tax_ids`, `assert_labels_are_simulation_taxids`, `assert_training_inputs_hide_labels`) |
| `completion.py`, `heldout.py` | Loaders for the completion benchmark (`research/run_registry.py` → `benchmark/registry/`): `phage_x10`, `heldout_genera`, `low75half`, and `half100half` |
| `colourings_used.py`, `run_record.py` | Dynamic MetaMetro colouring resolution and `colourings.yaml` metadata (`#203`), plus unified `provenance.txt` writer (`write_run_provenance`) |
| `gnn_features.py`, `gnn_adapter.py` | Leakage-free GNN feature builder from MetaMetro bench graphs (`#1294`) and optional adapter mapping MetaMalevich evidence graphs to GCN/GraphSAGE/GAT (`#1296`) |
| `ds/` | Error analysis on Strong100, ONT, Illumina, phage, SPB transit, and Roxel: `ds/load.py` (`load_vaegbin`, `load_phage`, `load_geometric`) and `ds/analyze.py` (`analyze`, `route_cohesion` for per-route stop cohesion vs 50-shuffle null on SPB transit) |

These extra encoders and candidates are implemented and tested. They are not rows of the six-hypothesis tables on [Findings](Findings); completion-benchmark results (`sage`, `gat`, `gcn_layers3`, `transformer`, `joint`, `edge_flip`, `vamb`, `hdbscan`) are recorded in `benchmark/registry/` and `methods.md`.
