# How we score

Contig F1 and ARI come from `paragvae.score`. AMBER `f1_score_seq` is a separate stage, `paragvae.amber`, on the same bins.

| Score | What it measures |
|-------|------------------|
| Contig F1 | Each predicted cluster takes its majority ground-truth genome; clusters are then ranked by the size of that majority overlap (breaking ties by cluster id), and each genome is claimed at most once (a cluster whose majority genome was already claimed contributes `0` rather than falling back to another genome). Precision and recall of the matched overlap, then their harmonic mean. |
| ARI | Adjusted Rand index from scikit-learn. It does not depend on label ids. Nodes with a negative label are left out of ARI. |

**Unlabelled nodes (`label < 0`, e.g. `-1`):** `ARI` drops negative-label nodes before scoring. `Contig F1` excludes them from the recall denominator (they do not inflate any true genome's size) and leaves any cluster whose majority true label is negative unmatched (a tie between `-1` and a genome label resolves to `-1` via `np.unique`/`np.argmax`, so tied clusters are also unmatched), while keeping every predicted node in the precision denominator `len(pred_labels)` so unlabelled nodes still lower precision and F1.

`k` for k-means and average linkage is the number of ground-truth genomes with a non-negative label, and it is at least 2. Every arm of a hypothesis uses that same `k`.

Contig F1 does not depend on cluster ids. A high contig F1 with a low ARI means the overlap can look acceptable while the partition still disagrees with the genomes.

The six-hypothesis grid clusters with k-means or average linkage. `paragvae.models.cluster_methods` also has a NumPy iterative medoid (VAMB-style, `cluster_vamb`) and HDBSCAN (`cluster_hdbscan`: `min_cluster_size=5`, `min_samples=2`, noise points `-1` assigned to the nearest cluster centroid). Those two are not columns of [Findings](Findings); they are available via `paragvae --clustering` and evaluated in `benchmark/registry/` (`methods.md`).

## AMBER

After clustering, the stage writes a CAMI binning file and runs `amber.py` (package `cami-amber`). Columns on each results row:

| Column | AMBER field |
|--------|-------------|
| `amber_ap` | `precision_avg_seq` |
| `amber_ar` | `recall_avg_seq` |
| `amber_f1` | `f1_score_seq` |

Gold sequences and lengths come from the `gold:` map in `configs/datasets.yaml` (committed with empty `""` placeholders by default) or from `VAEGBIN_GOLD_<NAME>` (for example `VAEGBIN_GOLD_STRONG100`). A gold file is a CAMI TSV or a CSV with `contig_id`, `genome_id`, and `length`. A missing sequence or a non-positive length in a provided gold file stops the run. The bubble fixture uses unitig sequence lengths from MetaMetro. When AMBER runs, it writes `amber_ap`, `amber_ar`, and `amber_f1` to `results.csv` and the chart `benchmark/<hypothesis>/amber_f1.html`. Note: the committed historical `benchmark/<hypothesis>/results.csv` files (from commit `5a45e64`) predate the AMBER stage and do not yet contain `amber_*` columns or `amber_f1.html`.

The grid flag `amber` (default `auto`) controls whether this stage runs:

- `auto`: if those gold paths are empty, AMBER is skipped with one warning; contig F1 and ARI are still computed, and the `amber_*` columns in `results.csv` stay empty
- `true`: require gold and stop with an error if it is missing
- `false`: skip AMBER even when gold is present

## What is not claimed

The May 2026 archive mixed internal contig F1, AMBER, and taxonomy macro-F1. Absolute numbers here will not match that archive. The grid repeats the direction of each question under this score.

On a simulated metagenome the scored id is the `tax_id` stored on the simulated genome before reads were generated. Kraken, CheckM, and k-means colours are not that id. The id is not a feature, an edge weight, or a colour.

Marker losses use `all_different.npy` (single-copy marker pairs). The bubble has no marker pairs, so `standard`, `diff_c`, and `proxy` match there.
