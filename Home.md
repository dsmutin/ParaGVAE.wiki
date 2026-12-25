# ParaGVAE <img src="ParaGVAE.png" align="right" width="150" alt="ParaGVAE logo">

*Graph convolutional binning on MetaMetro coloured graph tensors*

ParaGVAE trains graph encoders on a MetaMetro coloured graph tensor (`Cgt`) and scores the bins. Each check in the six-hypothesis grid changes one factor: feature source, loss, colour channels, graph type, local graph statistics, or the clusterer. The command-line entry `paragvae INPUT` trains one arm on a built MetaMetro bench or a CGT directory, clusters the embedding, and writes the result as JSON (0.9.0). Hypothesis runs are separate scripts.

**Status:** in development. The version is read from the `VERSION` file in the code repository (currently 0.12.3).

```bash
conda env create -f environment.yml
conda activate paragvae
bash scripts/ci_install_metametro.sh
python examples/toy/run.py
python research/run_hypothesis.py feature_source
```

Source tree: [github.com/dsmutin/ParaGVAE](https://github.com/dsmutin/ParaGVAE).

---

## Where to look

### Setup

| Page | What is there |
|------|----------------|
| [How to install](How-to-install) | Conda env `paragvae`, MetaMetro 0.37.0 or newer, the C++ trainer compile. |
| [Contracts](Contracts) | What the scaffold still guarantees, and what the trainer implements. |
| [Testing](Testing) | Toy data, cached tensors, mandatory pytest, the hypothesis run. |

### Data and training

| Page | What is there |
|------|----------------|
| [Data](Data) | The CGT fields, where colours come from, the five graphs in the grid. |
| [Training](Training) | Early-stopped GCN, the other encoders, cached intermediates. |
| [Package layout](Package-layout) | `src/paragvae/models/` and `src/paragvae/ds/`. |

### Checks

| Page | What is there |
|------|----------------|
| [How we score](How-we-score) | Contig F1, ARI, and a separate AMBER `f1_score_seq` stage. |
| [Hypotheses](Hypotheses) | The six one-factor questions and their arms. |
| [Findings](Findings) | Means over seeds 0 and 1 for that six-arm grid. |

---

## Typical path

1. [How to install](How-to-install) → `conda env create -f environment.yml`, then install MetaMetro 0.37.0 or newer (`bash scripts/ci_install_metametro.sh`) into that env
2. `python examples/toy/run.py` → JSON of a real run on the in-process bench `bubble_strain_3_n50` (`status` is `ok`), or `paragvae BENCH_DIR --arm gcn --seed 0 -o result.json` on your own bench
3. Point `configs/datasets.yaml` at the VAEGbin bundles: [Data](Data). MetaMetro is the installed package, not a path in that file
4. One hypothesis: `python research/run_hypothesis.py feature_source`
5. Read the score before the table: [How we score](How-we-score), then [Findings](Findings)

## Starting call graph

```
paragvae CLI (INPUT | -i/--input, --arm, --clustering, --n-clusters, --seed, -o/--output)
        → run_pipeline(input_path) → built MetaMetro bench or CGT directory
        → one arm (gcn, sage, gat, transformer) → kmeans, hdbscan, or vamb
        → JSON {status: ok, ok, input_path, ..., clusters, metrics}

research/run_hypothesis.py
        → MetaMetro Cgt
        → cpp/gcn_train (early-stopped 2-layer GCN)
        → k-means, or average-linkage when that arm says so
        → benchmark/<hypothesis>/results.csv
```

Other encoders (GraphSAGE, GAT, MixHop, GPS, JKNet, HAN, DiffPool, a graph U-Net, a one-head transformer, a joint linear VAE) live in `src/paragvae/models/`. They are not rows of the six-hypothesis tables on [Findings](Findings); completion-benchmark runs (`sage`, `gat`, `gcn_layers3`, `transformer`, `joint`, `edge_flip`, `vamb`, `hdbscan`) are recorded in `benchmark/registry/` and `methods.md` via `research/run_registry.py`.
