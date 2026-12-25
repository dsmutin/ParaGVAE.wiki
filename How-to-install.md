# How to install

Conda is the only supported install for the scientific stack. MetaMetro is a required Python package in the same environment and is not on conda. This repository does not store a path to a MetaMetro checkout.

```bash
conda env create -f environment.yml
conda activate paragvae
bash scripts/ci_install_metametro.sh
```

The env name is `paragvae`. `environment.yml` sets `PYTHONPATH=src` and pins Python 3.12. Channels are `conda-forge` and `bioconda`.

`scripts/ci_install_metametro.sh` installs the pinned MetaMetro tag (`PIN`, currently **0.37.0** or newer) and installs `paragvae` itself in editable mode (`pip install -e . --no-deps --no-build-isolation`), which puts the `paragvae` console script on `PATH`. If you already have a local MetaMetro checkout at or above `PIN`, install both with:

```bash
pip install -e /path/to/MetaMetro --no-deps
pip install -e . --no-deps
```

`paragvae.metametro_path.ensure_metametro` stops if MetaMetro is missing or older than `PIN`. Worked examples under `data/work` are read from the checkout that provided the installed package. A wheel that does not ship that tree fails instead of guessing a machine path.

Check the install:

```bash
paragvae --version
python examples/toy/run.py
pytest -m mandatory
```

`paragvae --version` (or `python -m paragvae.cli --version` before editable install) prints the `VERSION` file. The toy script builds a small in-process bench and runs the CLI on it; the JSON has `status` `ok`.

One run on your own input:

```bash
paragvae BENCH_DIR [--arm gcn] [--clustering kmeans] [--n-clusters K] [--seed 0] [-o result.json]
```

`BENCH_DIR` (or `-i/--input`) is a built MetaMetro bench directory or a CGT directory. See the README section "Command line".

## Native trainer

The hypothesis-grid epoch loop is `cpp/gcn_train.cpp`. The first hypothesis run compiles it if the binary is missing or older than the source. A recorded run used the conda-forge `g++` named in `benchmark/<hypothesis>/provenance.txt`. The binary is not committed.

Other encoders in `src/paragvae/models/` are NumPy and do not need that binary.

## Tests in CI

| Workflow | When | What |
|----------|------|------|
| `required-tests.yml` | push and pull request | `pytest -m mandatory` |
| `full-tests.yml` | release or manual | `scripts/ci_install_metametro.sh`, `pytest` (mandatory + optional), `examples/toy/run.py`, DS import/`_index` check (and full DS run when `VAEGBIN_DATA` is set), plus extra `examples/*/run.py`, `examples/*/pipeline.sh`, and `vignettes/*` |

Both workflows create the conda env from `environment.yml` and run `bash scripts/ci_install_metametro.sh`.
