# Package layout

New methods go in `src/paragvae/models/`. Error-analysis code goes in `src/paragvae/ds/`. Do not start a sibling checkout for a method that belongs in this tool. `examples/DS/` only launches that analysis; the implementation is `paragvae.ds`.

```
src/paragvae/
  models/     encoders, heads, SSL, leakage, line-graph flip, binning candidates
  ds/         loaders and the error-analysis tables
  cli, baseline, graphs, train, study, suite
scripts/
  ci_install_metametro.sh   pinned MetaMetro tag (`PIN`) and install helper (local & CI)
```

`scripts/ci_install_metametro.sh` holds the single source of truth `PIN` for the required MetaMetro tag and installs it in editable mode into the active conda environment after `conda env create -f environment.yml` (used both locally and in GitHub Actions).

The files `paragvae.arch`, `paragvae.ssl`, `paragvae.heads`, `paragvae.leakage`, and `paragvae.flip` re-export the modules under `models/` so older imports keep working.

## Encoders (`models/arch.py`, `models/sota.py`)

All of them take a coloured graph tensor. The default loss is edge binary cross-entropy. Evaluation taxids are not an input.

| Name | What it is |
|------|------------|
| `gcn` | Normalized sparse multiply. The hypothesis grid uses the C++ two-layer version |
| `sage` | Self features plus a neighbour aggregate |
| `gat` | One-head attention over neighbours |
| `transformer` | One global attention block, a residual, then one GCN block. The May config used four heads |
| `joint` | A linear VAE whose sample is the GCN input. The embedding concatenates both |
| `mixhop` | Identity, one hop, and two hops, concatenated |
| `jknet` | Every GCN layer is kept and concatenated |
| `gps` | A local GCN block plus one global attention block |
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
| `models/cluster_methods.py` | K-means, a NumPy iterative medoid in the VAMB style, and HDBSCAN. The six-hypothesis grid uses k-means and average linkage only |
| `ds/` | Where the early-stopped GCN is wrong on Strong100, ONT, Illumina, the phage graph, SPB transit, and Roxel |

These extra encoders and candidates are implemented and tested. They are not rows of the tables on [Findings](Findings).
