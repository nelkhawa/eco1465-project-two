# Consumption for the Connected, Jobs for the Isolated: How Cash Transfer Spillovers Travel Through Local Markets in Kenya

Nour Elkhawass. Code and outputs for the paper, built on the household, enterprise and wage-roster
files of Egger, Haushofer, Miguel, Niehaus and Walker (2022, *Econometrica*), "General Equilibrium
Effects of Cash Transfers: Experimental Evidence from Kenya".

## Abstract

The direct effects of cash transfers on recipients are well established. The indirect effects, or spillovers, on non-recipients are less explored, and why spillovers benefit some non-recipients more than others is less explored still. Understanding these wider effects matters for any program that aims to maximize its benefits with limited resources. This paper asks what the spillover of a large unconditional transfer is on non-recipient households, why some gain more than others, and whether the spillover works through the labour market. I use the experimental data of Egger et al. (2022) and define exposure as the randomized share of eligible households in other villages within 2 km that were assigned to treatment, so high exposure is as good as random given the saturation arm and own-village treatment. I estimate the spillover with OLS, LASSO and post-double selection, tree ensembles, meta-learners, double machine learning and a causal forest, and test for heterogeneity over 45 baseline characteristics. High exposure raises non-recipient consumption by about 134 PPP per year, about 5 percent, and raises participation in wage work by 4.5 percentage points. The spillover does not differ by eligibility, the one division the original paper reports. It differs by market access and by household composition. Households in connected villages gain about 390 PPP in consumption, while households in isolated villages do not gain in consumption but are 10 percentage points more likely to enter wage work. Within a village, households with two or more students at baseline gain about 360 PPP and households with fewer gain nothing. I then write the village labour market down as a simultaneous equation system, a labour supply side for the households that sell labour and a demand side for the ones that hire it. The mechanism is one demand shift that lands in two markets. Households with only labour to sell enter wage work at a wage that barely moves, and households with output to sell consume more without any wage income. Both variables that divide the gain are observable before a transfer is paid, so where a program is placed decides what its neighbours get.

## Data

All data come from the public replication package of Egger et al. (2022), hosted by the Econometric
Society: <https://www.econometricsociety.org/publications/econometrica/2022/11/01/General-Equilibrium-Effects-of-Cash-Transfers-Experimental-Evidence-From-Kenya>
(the replication package is linked from that page). The `.dta` files are not redistributed here. The notebook reads five of them:

| File | Used for |
|---|---|
| `GE_HHLevel_ECMA.dta` | the household panel: outcomes, exposure shares, baseline covariates, design variables |
| `GE_HH-Survey-BL_Analysis_AllHHs.dta` | three baseline variables that exist only in the baseline survey file (bank account, ROSCA, crop sales) |
| `GE_Enterprise_ECMA.dta` | the enterprise census (employer side) |
| `GE_HH-Survey-EL_WageProfits_Roster.dta` | the endline wage roster (worker-level hourly wages and hours) |
| `GE_HH-Survey_Tracking_Attrition.dta` | the tracking file of all target households (attrition tests) |

## Running

Everything is in one notebook, `project-two.ipynb`, which runs top to bottom. The paths are set at the
top of the cell headed `# 1. DATA LOADING & PREPARATION` (`DATA`, `OUT`, `BL`), in the summary
statistics cell (`ENT`, `ROS`), in the identification cell (`ATT`) and in the mechanism cell (`ROOT`).
Point them at the folder holding the `.dta` files and at the folder where tables and figures should
be written. Every table is written as `.tex` (booktabs) and `.csv`, every figure as `.png`, into `OUT`.

The sections, in order:

| Cell | Section | Writes |
|---|---|---|
| 0 | Packages | |
| 1 | Data loading and preparation | `egger_codebook.csv` |
| 2 | Summary statistics and descriptive analysis | Tables 1 to 3, Figures 1 and 2, Appendix Tables A1 to A7 |
| 3.1 | Identification tests: balance, attrition, compliance | Tables 4 and 5, Figure 3, Appendix Table A8, Figure A2, `tab4b_joint_balance` |
| 3.2 | DAGs: d-separation and DoWhy | `tab_dag_dsep`, `tab_dag_badcontrol`, `dowhy_dag1_noMA.txt` |
| 4 | Baseline OLS, equation (1) across conditioning sets, tau_RCT | Table 6 |
| 5 | Regularization: LASSO, ridge, post-double selection | Tables 9 and 9b, Figures 5 and 5b, Appendix Table A9 |
| 6 | Tree models: tree, bagging, random forest, boosting | Table 10, Figures 6 and 7, `tabA9_rf_importance` |
| 7.1 | Heterogeneity: meta-learners, double ML, causal forest, direct OLS test | Tables 11 to 14, Figures 8 to 10, Appendix Table A10, `tab14b_het_ols_joint` |
| 7.2 | Figure 10, final version | `fig10_causal_forest.png`, `fig10b_cells` |
| 8 | Benchmark Exercise | `tab_bench_*`, `fig_bench_overlap.png`, `numbers_bench.json`, `biased_sample.csv` |
| 9 | Robustness | `tabR1_robustness`, `tabR2_market_access` |
| 10 | Mechanism: the village labour market as a system (SEM) | `tab_mechanism_SEM_v3`, `tab17b_goods_side` |
| 11 | LaTeX tables and output index | `output_index.csv` and booktabs `.tex` versions of the tables saved only as `.csv` |

Cell 11 reads only the `.csv` files in `OUT`, so it can be re-run on its own after the rest has run
once. The heterogeneity and benchmark cells are the slow ones (LightGBM, EconML forests and village
bootstraps). Seeds are fixed at 1465 throughout.

## Folder layout

```
project-two.ipynb      the notebook
README.md
requirements.txt
.gitignore             keeps the .dta files and build artefacts out of the repo
outputs/               (created by the notebook at OUT) tab*.tex, tab*.csv, fig*.png, numbers_bench.json
```

## Requirements

Python 3.12 (the notebook was run on 3.12.4). Packages, as imported by the notebook:
`pandas`, `numpy`, `matplotlib`, `statsmodels`, `scikit-learn`, `networkx` (3.3 or later, for
`is_d_separator`), `ISLP`, `dowhy`, `lightgbm`, `econml`, `joblib`, `linearmodels`, and optionally
`causalinference` (a matching check in the Benchmark cell; skipped with a message if it is not
installed). See `requirements.txt`.

```
pip install -r requirements.txt
```
