# Training

The hypothesis grid still uses the C++ loop. Python loads a MetaMetro `Cgt`, writes a job directory, and reads the embedding back.

```
StudyGraph (holds a Cgt)
    → normalized CSR (held-out edges removed from the operator)
    → cpp/gcn_train
    → embedding.f32
    → k-means or agglomerative clustering
    → benchmark/<hypothesis>/{results.csv,summary.csv,f1.html,f1.png}
```

Other encoders in `src/paragvae/models/arch.py` and `src/paragvae/models/sota.py` are NumPy. They use the same early-stopping budget and the same tensor. They are not part of `research/run_hypothesis.py`.

## Budget

From `configs/datasets.yaml`: learning rate 0.05, at most 60 epochs, patience 8. The hypothesis grid uses `hidden=32` and `latent=16`; `cpp/gcn_train.cpp` clamps `hidden = min(hidden, max(4, 2 * d))` and `latent = min(latent, hidden)` for low-dimensional inputs. One fifth of the undirected edges are held out, except when a graph has fewer than 8 undirected edges (`paragvae.train.split_edges` does not split it and validates on the training edges; `cpp/gcn_train.cpp` also falls back to training edges when `n_val == 0`, which applies to small fixtures such as `metametro_bubble`). A stored reverse edge is the same edge, not a second sample. Held-out edges are removed from the propagation operator. For the `multiscale` arm, `paragvae.study._degree_and_clustering` ignores self-loops and sets the local clustering coefficient to `0` for nodes with degree `< 2` or `> 64`.

Illumina fits in the recorded grid hit the epoch cap, so those rows are a shared budget, not a fully stopped optimum. New runs write `benchmark/<hypothesis>/provenance.txt` via `paragvae.run_record.write_run_provenance` (recording `metametro_version`, `metametro_pin`, `metametro_commit`, `paragvae_commit`, command, Python, numpy, scikit-learn, compiler, seeds, and `colourings_file: colourings.yaml`). The committed historical `benchmark/<hypothesis>/provenance.txt` files from commit `5a45e64` predate that format and still contain older `metametro_src` / `vaegbin_data` machine paths until recomputed (`#1201`).

## What is kept

| Path | Keep it for |
|------|-------------|
| `intermediates/<dataset>/` | Features, labels, marker pairs, and the CGT directory |
| `benchmark/<hypothesis>/results.csv` | Every seed of the six-hypothesis grid |
| `benchmark/<hypothesis>/summary.csv` | Mean and scatter |
| `benchmark/<hypothesis>/f1.html` and `f1.png` | Altair chart |
| `benchmark/<hypothesis>/jobs/` | Scratch for one fit. Not committed |

New benchmark tables are added in MetaMetro (`metametro benchbuild`), not as a new results tree in this repository.

Re-run one question:

```bash
python research/run_hypothesis.py feature_source
```

All six:

```bash
python research/run_all.py
```

Names: `feature_source`, `loss`, `coloring`, `graph_type`, `multiscale`, `clustering`.

## Completion benchmark (`research/run_registry.py`)

In addition to the six-hypothesis grid, `research/run_registry.py` evaluates extra NumPy encoders and clusterers (`gcn/kmeans`, `gcn/vamb`, `gcn/hdbscan`, `sage`, `gat`, `gcn_layers3`, `transformer`, `proxy`, `contrastive`, `joint`, `edge_flip`; `biological` is excluded as Kraken-based) on four MetaMetro completion benches (`phage_x10`, `heldout_genera`, `low75half`, `half100half`) loaded via `paragvae.completion` and `paragvae.heldout`.

Results and provenance live under `benchmark/registry/` (`results.csv`, `summary.csv`, `f1.html`, `provenance.txt`, `row_provenance.csv`), summarized in `methods.md`.
