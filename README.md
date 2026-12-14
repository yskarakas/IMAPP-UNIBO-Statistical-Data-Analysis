# Statistical Data Analysis for Nuclear and Subnuclear Physics — Solutions

My solutions to the hands-on exercises of the IMAPP course, based on the original material by Gabriele Sirri:
**[gabriele-sirri/statistical-data-analysis](https://github.com/gabriele-sirri/statistical-data-analysis)**.

## Lab 1 · RooFit basics and likelihood fits

| Notebook | Topic | Key result |
|---|---|---|
| [`lab1_A_gaussian_exponential_ML_fits.ipynb`](lab1_A_gaussian_exponential_ML_fits.ipynb) | Unbinned & binned ML fits on toy data | σ = 3.002 ± 0.022 (truth 3), τ = 4.96 ± 0.30 (truth 4.5) |
| [`lab1_C_B0_ppbar_signal_background_fit.ipynb`](lab1_C_B0_ppbar_signal_background_fit.ipynb) | Extended signal + background fit, B⁰ → pp̄ | N_s = 34.0 ± 7.9 (≈ 4σ) |

*Note:* in the B⁰ → pp̄ notebook (exercise C) the mass range was extended to [5080, 5560] MeV, because one event at 5540.88 MeV lies outside the original range and recent ROOT versions reject it.

## Lab 2 · Likelihood, MINUIT and nuisance parameters

| Notebook | Topic | Key result |
|---|---|---|
| [`lab2_A_B0_ppbar_migrad_hesse_minos_profile.ipynb`](lab2_A_B0_ppbar_migrad_hesse_minos_profile.ipynb) | MIGRAD, HESSE and MINOS by hand with `RooMinimizer`; correlations, NLL slice vs profile, contours | N_s = 34.0 +8.3 −7.5 (MINOS), ± 7.9 (HESSE) |
| [`lab2_B_on_off_problem_profile_likelihood.ipynb`](lab2_B_on_off_problem_profile_likelihood.ipynb) | On/off counting experiment, profile likelihood vs MINOS vs slice | s = 13.2 +4.5 −3.9, b = 3.80 ± 0.60; poorer control region → profile interval 11 % wider |

*Notes:*
- Exercise A uses the same extended mass range [5080, 5560] MeV as Lab 1 C (`RooDataSet.read` silently drops the event at 5540.88 MeV otherwise).
- Exercise B: in ROOT 6.40 `RooProfileLL::getVal()` is already relative to the minimum, so the profile scan uses `prof.getVal()` without subtracting `nll_min`.

## Lab 3 · Constraint terms and RooStats

| Notebook | Topic | Key result |
|---|---|---|
| [`lab3_A_on_off_gaussian_constraint.ipynb`](lab3_A_on_off_gaussian_constraint.ipynb) | On/off problem: Poisson auxiliary measurement vs Gaussian constraint term with a global observable | Z₀ = 4.57 (Poisson aux) vs 4.62 (Gaussian); poor control region (n_off = 4): 3.06 vs 3.54, the Gaussian is too optimistic |
| [`lab3_B_roostats_modelconfig_hypotest.ipynb`](lab3_B_roostats_modelconfig_hypotest.ipynb) | `RooWorkspace` + `ModelConfig`, `ProfileLikelihoodCalculator` intervals and hypothesis test | s = 13.2, 68 % [9.35, 17.71], 95 % [6.23, 22.67]; Z = 4.62 (p = 1.9·10⁻⁶) vs s/√b = 6.77, Z_A = 4.95 |

*Notes:*
- Exercise A: `sb` gets a strictly positive range (1e-6, 100), otherwise `RooGaussian` warns that its width range [-inf, inf] exceeds (0, inf).
- Exercise B: the provided cell imported `m["pdf"]` and `m["data"]`, but `m` is never defined; the model is imported with `w.Import(pdf)` and `w.Import(data)`. The optional B5 was not done.

## Lab 4 · Shape model, from RooFit to HistFactory

| Notebook | Topic | Key result |
|---|---|---|
| [`lab4_shape_model_roofit_histfactory.ipynb`](lab4_shape_model_roofit_histfactory.ipynb) | Higgs-like peak: analytic model (SR + CR + constraints, `RooSimultaneous`), RooStats calculators, then the same model from templates in HistFactory (`NormFactor`, `OverallSys`, `HistoSys`) | μ = 1.01 ± 0.25, 68 % [0.77, 1.28], Z₀ = 4.69, CLs limit 1.48 (expected 0.44); HistFactory: μ = 0.97 ± 0.25, Z₀ = 4.41, limit 1.42 |

*Notes:*
- `%jsroot off` so that the plots are stored as PNG and show on GitHub.
- The constraint widths `sigma_eps`, `sigma_slope` get a strictly positive range (as in Lab 3), to avoid the `RooGaussian` warning. The remaining warnings come from the given cells.
- Optional parts: the binned-fit cell is given code and was run; the finite-MC-statistics questions are answered briefly.

Run with ROOT 6.40 (Lab 1 on [CERN SWAN](https://swan.cern.ch)). Place the notebooks in `course/lab1/` … `course/lab4/` of the original repository (Labs 1–2 read the data from `../../examples/`; Labs 3–4 need no data files, Lab 4 writes the HistFactory output to `results/`).

## License

EUPL-1.2, same as the original course material.
