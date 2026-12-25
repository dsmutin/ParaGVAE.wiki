# Data

ParaGVAE does not invent a second graph schema. MetaMetro 0.37.0 (the CI pin in `scripts/ci_install_metametro.sh`) is installed in the environment. For MetaMetro benches, gold labels come from `load_bench_gold_cgt(bench_dir)`, never from a `taxon` colour layer, and colouring arms load whichever MetaMetro colourings `Arm.colourings` / `--colourings` selects (default `composition_kmeans`) via `load_bench_cgt(namespaces=...)`. Assemblies are not stored in git. Bundle folders come from `VAEGBIN_DATA` or `vaegbin_data` in `configs/datasets.yaml`, not from a hard-coded MetaMetro path. Gold tables for the AMBER stage come from the `gold:` map in that file or from `VAEGBIN_GOLD_<NAME>`. The `amber` flag (default `auto`) skips AMBER when those paths are empty; see [How we score](How-we-score).

| Field | Role |
|-------|------|
| `indptr`, `indices` | CSR topology |
| `node_features`, `edge_features` | Model inputs. A width-0 edge matrix means unweighted edges. Weights are not invented |
| `node_colors`, `edge_colors` | `uint8` colour mask |
| `node_color_weights`, `edge_color_weights` | Optional `float32` scores on those same colour columns. They are not features |
| `node_labels`, `edge_labels` | Evaluation ids. Not features, colours, or the default loss |

Schema version on the tensor is `1.0`. `paragvae.graphs.cgt_from_csr` checks shapes and delegates to MetaMetro's `metametro.cgt_from_csr` external-CSR builder; `validate_cgt` is called when `paragvae.metametro_path.training_arrays` reads the tensor for training. A weight vector whose length is not the CSR nnz is an error.

## Graphs in the six-hypothesis grid

| Name | What it is |
|------|------------|
| `metametro_bubble` | MetaMetro fixture CGT (sample colours already on the tensor). A test fixture, not a benchmark to add here |
| `strong100` | Strong100 Flye bundle. The only graph whose 32-d VAE latent differs from k-mer+depth |
| `ont100m` | `samovar10_ont100m_gfa` |
| `ont1b` | `samovar10_ont1b_gfa` |
| `illumina` | `samovar10_illumina_100m` |

On the bubble, both ONT graphs, and Illumina, the VAE matrix and the raw matrix are the same array. A feature-source comparison is informative only on Strong100.

Cached copies, including the CGT directory, are under `intermediates/<dataset>/`.

## Colours

Do not add a colouring method in this repository. Colouring arms dynamically load whichever MetaMetro colourings are requested via `Arm.colourings` / `--colourings` / `config.colourings` and record them in `colourings.yaml` (see [Contracts](Contracts)). `composition_colors` is MetaMetro's k-means helper used only as an explicit local variant (`kmeans_raw` / `composition_kmeans_local`) on non-bench graphs. On a MetaMetro bench, an unknown, missing, or empty colouring layer stops the run with `ValueError`.

On a simulated metagenome the scored id is the `tax_id` of the `sim` row, fixed before read generation. That id is not a colour and not a feature.

## ONT 100M assembly

That assembly graph has 23 undirected edges besides self-loops, and 353 of 383 nodes are isolated. An assembly-versus-kNN gap on this graph is not a test of a connected assembly.
