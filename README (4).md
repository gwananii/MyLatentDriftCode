# Replication archive: Latent Boundary Drift: Why Unconditional Peaks-Over-Threshold Risk Estimates Fail in Volatile Periods

Isaac Gwanani, Lawrence Dhliwayo, Saralees Nadarajah and Shepard Makurumidze.
Manuscript jrfm-4690558, *Journal of Risk and Financial Management*.

This archive reproduces every table and figure of the paper. This README, the environment
files and the result map below are static files: they do not depend on running the code.

## Contents

| Path | What it is |
| --- | --- |
| `Latent Drift (5).ipynb` | The complete code: one Jupyter notebook, run top to bottom. |
| `environment.yml`, `requirements.txt` | Software environment (conda or pip). |
| `RESULTS_MAP.csv` | Each table and figure of the paper → the notebook part that produces it → its output file. |
| `DATA_ACCESS.md` | Data sources, tickers, and how to obtain inputs that match the paper. |
| `CHECKSUMS.csv` | SHA-256 checksums of the archived price snapshots used in the paper. |
| `outputs/tables/` | Every computed table, as CSV. |
| `outputs/forecasts/` | Every rolling forecast path, as CSV: date, volatility forecast, VaR and ES of each model, and a 0/1 violation indicator for each VaR (`hit99_*`, `hit975_*`). Daily returns and losses are not included (see `DATA_ACCESS.md`). |
| `outputs/figures*/` | Every figure, as PNG and PDF. |
| `LICENSE`, `LICENSE-outputs.md` | Licences: MIT for the code, CC BY 4.0 for the outputs. |
| `CITATION.cff` | How to cite this repository. |

## How to run

1. Create the environment: `conda env create -f environment.yml` and `conda activate latent-drift`
   (or `pip install -r requirements.txt` with Python 3.12).
2. Place the price snapshots in `data/clean/` (see `DATA_ACCESS.md`), or let the notebook download them.
3. Open `Latent Drift (5).ipynb` and run all cells in order. Results are written to `ldrift_results/`.

Set `QUICK = True` in Part 0 for a fast check with fewer simulation replications; the
numbers in the paper use `QUICK = False`. On a two-core Linux machine the full run took
88 minutes from the first cell to the last (the QUICK run, 9 minutes). Part 12V took 46 minutes of
that, almost all of it in the 92,300 GARCH re-estimations of its filter-risk bootstrap (set
`RUN_V3 = False` to skip that step).

Progress and checkpoints: the notebook shows a progress bar for every long step and a timing
line after each cell. Each finished task is saved in `ldrift_results/checkpoints/` as it is
completed; if a run stops, run all cells again from the top and finished tasks are reloaded
rather than recomputed (results are identical either way). Set `FRESH_START = True` in Part 0
to discard saved work. The checkpoints are working files and are not part of this archive.

The files in `outputs/` come from one uninterrupted full run of the notebook on 14 December 2026,
before the progress and checkpoint code was added; that code changes no result (with `QUICK = True`,
all 94 tables are identical with and without it, including after a run interrupted and resumed). Part 10's self-check of that run reports all checks passed and 0 of 36
tracked manuscript numbers differing (`outputs/tables/table_checks.csv`,
`outputs/tables/table_paper_vs_run.csv`); the run log is `outputs/logs/run.log`.

## Published outputs and a local run

The published forecast files differ from those a local run writes in one respect: the columns
`r` (return) and `loss` are removed, because they are derived from Yahoo Finance prices, and the
violation indicators are added. The indicators reproduce every violation count of Tables 6, 7, 10
(Panel B), I9 and I15. The Expected Shortfall tests need the losses on violation days, so checking them
requires running the notebook on downloaded data.

## Reproducibility details

* Every random draw uses a seed derived deterministically from base seed 20240601 and labels
  naming the task, asset, window and replication, so results do not depend on run order.
* Parallel parts (joblib) give the same numbers as serial runs (`N_JOBS = 1`).
* Software used for the paper: Python 3.12, numpy 1.26.4, pandas 2.2.2, scipy 1.13.1,
  matplotlib 3.9.2, statsmodels 0.14.2 (Part 12 only), numba and joblib.

## Audits included in the outputs

* `p12_U_gjr_constraint_audit.csv`: every rolling GJR-GARCH and skewed-t fit satisfies
  β + α + λE[Z²1{Z<0}] ≤ 0.9999, recomputed by quadrature from the fitted parameters.
* `p12_U_forecast_alignment_audit.csv`: Tables 6–8, Table 10 Panel B and Table I9 are computed
  on the same forecast dates and losses for each asset.
* `p12_S_verification.csv`: numerical checks of Propositions 2–4 and of the absence of look-ahead
  in the rolling forecasts (Appendix J).

These audits are checks by the authors. Independent verification requires running the code.

## Map of results to code

See `RESULTS_MAP.csv` for the full map. Summary:

* Parts 0–1: configuration, data download, archiving and checksums.
* Parts 2–3: estimators and tests.
* Parts 4–5: full-sample results (Tables 2–4, B1) and rolling backtests (Tables 6–9).
* Part 6: data robustness (Section 5.6). Part 7: theory tables (Table 1).
* Parts 8, 8B, 8C: simulations (Table 5, Appendices C–E, G, H) and asymmetric filters (Table 10).
* Part 9: Figure F1. Part 10: consistency checks.
* Part 12 (A–U): analyses added in the revision (Sections 4.4–5.8, Appendices I and J) and
  the revised Figures 1–9.

## Licence

The code (the notebook) is released under the MIT licence (`LICENSE`). The computed outputs in
`outputs/` are released under the Creative Commons Attribution 4.0 International licence
(`LICENSE-outputs.md`). Neither licence covers Yahoo Finance data, which are not included.

## Citation

Please cite the paper and this repository (`CITATION.cff`).
