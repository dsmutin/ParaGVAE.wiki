# How to install

Conda is the only supported install for the scientific stack. MetaMetro is a required Python package in the same environment. This repository does not store a path to a MetaMetro checkout.

```bash
conda env create -f environment.yml
conda activate paragvae
```

The env name is `paragvae`. `environment.yml` sets `PYTHONPATH=src` and pins Python 3.12. Channels are conda-forge.

Install MetaMetro **0.16.0 or newer** into that environment (an editable install of the MetaMetro repository is the usual way). `paragvae.metametro_path.ensure_metametro` stops if the import is missing or older than 0.16.0. Worked examples under `data/work` are read from the checkout that provided the installed package. A wheel that does not ship that tree fails instead of guessing a machine path.

Check the install:

```bash
paragvae --version
python examples/toy/run.py
pytest -m mandatory
```

`paragvae --version` prints the `VERSION` file. The toy script builds a small in-process bench and runs the CLI on it; the JSON has `status` `ok`.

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
| `full-tests.yml` | release or manual | mandatory, optional, and `examples/toy/run.py` |

Both workflows create the conda env from `environment.yml`. They still need MetaMetro 0.16 or newer on the import path.
