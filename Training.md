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

From `configs/datasets.yaml`: learning rate 0.05, at most 60 epochs, patience 8. One fifth of the undirected edges are held out. A stored reverse edge is the same edge, not a second sample. Those edges are removed from the propagation operator.

Illumina fits in the recorded grid hit the epoch cap, so those rows are a shared budget, not a fully stopped optimum. Each folder writes `benchmark/<hypothesis>/provenance.txt` (command, Python, numpy, scikit-learn, compiler, seeds, and the MetaMetro version).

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
