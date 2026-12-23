# SparseIQP data

This repository contains numerical data and plotting code for [*Ultra-Precise Quantum Projective Designs in Constant Depth*](https://arxiv.org/abs/2609.03925) by Qingyue Zhang, Junjie Chen, Zhou You, and You Zhou. The datasets support comparisons of GHZ fidelity estimation, two-qubit gate counts, and single-shot estimator variance for sparse commuting measurement circuits.

## Start here

Open [`plot.ipynb`](plot.ipynb) in Jupyter and run all cells from the repository root. The notebook reads the processed CSVs in [`results/`](results/) and writes its figures and derived tables to `figures/`. The raw NPZ records are not required for the plotting notebook.

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab numpy pandas matplotlib
python -m jupyterlab plot.ipynb
```

## Processed data

| Files in `results/` | Contents |
| --- | --- |
| [`sparse_summary.csv`](results/sparse_summary.csv), [`shh_summary.csv`](results/shh_summary.csv) | GHZ fidelity estimates and gate counts at 48, 72, and 96 qubits; 10,000 measurement bases per setting. |
| [`sparse_costs.csv`](results/sparse_costs.csv) | Additional gate-count data from 10,000 circuits per setting. |
| [`per_state_600q_5k.csv`](results/per_state_600q_5k.csv), [`summary_600q_5k.csv`](results/summary_600q_5k.csv) | Fidelity-estimator variance at 600 qubits for 50 stabilizer states evaluated using the same 5,000 bases per setting. |

The notebook also reports theoretical bias bounds and interpolates gate counts at a GHZ deviation of 0.15.

## Sample-level data

See [the raw-data guide](raw/README.md) for the NPZ layouts, auxiliary measurement bits, and additional depth and variance records. The `raw_file` fields in the GHZ tables are relative to [`raw/`](raw/). Direct and compiled readouts use the same logical measurement bases.

## Citation

Qingyue Zhang, Junjie Chen, Zhou You, and You Zhou. *Ultra-Precise Quantum Projective Designs in Constant Depth*. [arXiv:2609.03925](https://arxiv.org/abs/2609.03925) (2026).

## License

The code and datasets in this repository are available under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE).
