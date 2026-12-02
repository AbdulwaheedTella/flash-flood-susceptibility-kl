# Flash Flood Susceptibility Mapping in Kuala Lumpur

Code and results for the study *A multi-model machine learning framework with uncertainty quantification and
explainability for flash flood susceptibility mapping*.

![Status](https://img.shields.io/badge/status-under%20peer%20review-orange)
![Python](https://img.shields.io/badge/python-3.11-blue)
![Models](https://img.shields.io/badge/models-8-informational)
![Study area](https://img.shields.io/badge/study%20area-241.6%20km%C2%B2%20%40%2030%20m-success)

> [!IMPORTANT]
> **Manuscript under peer review.** This repository is private and shared with invited people only.
> Please do not redistribute or reuse the code, figures or results before the paper is published.

<p align="center">
  <img src="outputs/figures/decision_matrix.png" width="440" alt="Susceptibility–uncertainty decision matrix for Kuala Lumpur">
  <br><em>Susceptibility–uncertainty decision matrix of the main analysis.</em>
</p>

## At a glance

| | |
|---|---|
| **Aim** | Map flash flood susceptibility with eight machine learning models, quantify how much the models and the training sample affect the map, and explain what drives the predictions. |
| **Data** | 512 inventory points (256 flash flood locations from DID Malaysia annual flood reports, 2017–2025, and 256 non-flood points) and 14 conditioning factors on a 30 m grid (254,799 pixels). |
| **Models** | Random Forest, CatBoost, XGBoost, SVM, logistic regression, MLP, KNN, GAM |
| **Methods** | VIF screening · grid search with 10-fold CV · bootstrap AUC intervals and DeLong tests · inter-model and bootstrap uncertainty · spatial-block, temporal and alternative-sample validation · calibration · SHAP · Sobol · sensitivity of the whole workflow |

## Key findings

- **The eight models perform similarly.** Test AUC is 0.930–0.970, and no pair differs significantly after Bonferroni
  correction (smallest adjusted DeLong p = 0.528).
- **Similar AUC does not mean the same map.** All eight models agree on the class of 67.5% of pixels, and the
  inter-model probability range exceeds 0.6 on 28.2%. The between-model SD (RMS 0.169) is larger than the bootstrap SD
  (RMS 0.134).
- **Predictions are more accurate where the matrix shows high agreement.** With cross-validated predictions at all 512
  points, accuracy is 97.6% (95% CI 95.6–98.7%) at 414 high-agreement points and 86.7% (78.6–92.1%) at 98 low-agreement
  points. A simpler rule based on the distance from the threshold alone, |p − 0.5|, gives the same accuracies, and adding
  σ<sub>tot</sub> does not improve error detection (likelihood-ratio p = 0.56).
- **Elevation explains most of the discrimination.** It has 26.8–75.8% of the mean |SHAP| and is the top factor in all
  eight models. Logistic regression on elevation alone reaches AUC 0.956 in spatial-block CV and 0.952 in the temporal
  test, close to the eight models (0.887–0.968 and 0.945–0.954).
- **The result depends strongly on the non-flood sample.** With elevation-matched non-flood points, test AUC falls to
  0.763–0.882, elevation is no longer the top factor in any model, and only 23.0% of the city keeps its decision-matrix
  category (31.9% with random non-flood points). Changing the DEM has little effect (90.6% unchanged); removing the
  rainfall factors has a moderate one (78.4% unchanged).

## Workflow

```mermaid
flowchart LR
    A["<b>1. Data preparation</b><br/>512 points<br/>14 factors, 30 m"] --> B["<b>2. Factor screening</b><br/>VIF<br/>18 to 14 factors"]
    B --> C["<b>3. Model development</b><br/>8 models, grid search<br/>10-fold CV"]
    C --> D["<b>4. Evaluation and mapping</b><br/>AUC, DeLong tests<br/>susceptibility maps"]
    D --> E["<b>5. Uncertainty</b><br/>inter-model, bootstrap<br/>decision matrix"]
    E --> F["<b>6. Validation</b><br/>spatial, temporal<br/>calibration, baselines"]
    F --> G["<b>7. Interpretation</b><br/>SHAP, Sobol"]
    G --> H["<b>Sensitivity analysis</b><br/>non-flood sample, DEM<br/>rainfall factors"]
```

## Results

### Test-set performance (154 points)

| Model | Precision | Recall | F1 | Accuracy | AUC [95% CI] |
|---|---:|---:|---:|---:|---|
| Random Forest | 0.952 | 0.963 | 0.958 | 0.955 | 0.970 [0.939–0.994] |
| CatBoost | 0.951 | 0.951 | 0.951 | 0.948 | 0.967 [0.936–0.992] |
| XGBoost | 0.963 | 0.963 | 0.963 | 0.961 | 0.965 [0.928–0.993] |
| SVM | 0.918 | 0.951 | 0.934 | 0.929 | 0.958 [0.921–0.988] |
| Logistic Regression | 0.906 | 0.939 | 0.922 | 0.916 | 0.967 [0.933–0.992] |
| MLP | 0.918 | 0.951 | 0.934 | 0.929 | 0.960 [0.924–0.989] |
| KNN | 0.867 | 0.951 | 0.907 | 0.896 | 0.930 [0.883–0.967] |
| GAM | 0.895 | 0.939 | 0.917 | 0.909 | 0.965 [0.932–0.991] |

### Validation (AUC)

| Model | Random CV | Spatial-block CV | Temporal test (2023–2025) | Temporal test, 500 m buffer | Random non-flood | Elevation-matched non-flood |
|---|---:|---:|---:|---:|---:|---:|
| Random Forest | 0.977 | 0.955 | 0.946 | 0.936 | 0.889 | 0.882 |
| CatBoost | 0.979 | 0.968 | 0.945 | 0.939 | 0.900 | 0.857 |
| XGBoost | 0.975 | 0.953 | 0.950 | 0.939 | 0.898 | 0.848 |
| SVM | 0.965 | 0.926 | 0.952 | 0.950 | 0.860 | 0.808 |
| Logistic Regression | 0.972 | 0.962 | 0.947 | 0.950 | 0.884 | 0.835 |
| MLP | 0.966 | 0.951 | 0.954 | 0.935 | 0.878 | 0.763 |
| KNN | 0.937 | 0.887 | 0.945 | 0.939 | 0.839 | 0.778 |
| GAM | 0.971 | 0.952 | 0.951 | 0.955 | 0.894 | 0.827 |
| *Elevation only (LR)* | – | 0.956 | 0.952 | 0.952 | 0.777 | 0.518 |

In the temporal test the models are tuned and trained on 2017–2022 events only. The ensemble mean has AUC 0.948 and
detects 92.9% of the 42 events of 2023–2025; with training points within 500 m of a test point removed, 0.945 and 90.5%.

### Susceptibility maps

<img src="outputs/figures/susceptibility_maps.png" alt="Susceptibility maps from the eight models">

### Uncertainty

Inter-model and bootstrap uncertainty (100 refits per model) are combined by the law of total variance,

$$\sigma_{tot}^2 = \sigma_{IM}^2 + \frac{1}{M}\sum_{m=1}^{M} \sigma_{BS,m}^2$$

and a pixel is **high-agreement** when $|\bar{p} - 0.5| \ge 1.96\,\sigma_{tot}$.

<img src="outputs/figures/intermodel_uncertainty.png" alt="Ensemble mean and inter-model uncertainty maps">

| Category | Area (km²) | Share |
|---|---:|---:|
| High-agreement hotspot | 77.53 | 32.1% |
| Low-agreement hotspot | 75.44 | 31.2% |
| High-agreement low susceptibility | 59.15 | 24.5% |
| Low-agreement low susceptibility | 29.51 | 12.2% |

### Interpretation

<p>
  <img src="outputs/figures/shap_importance.png" width="49%" alt="SHAP factor importance">
  <img src="outputs/figures/sobol_S1_ST.png" width="49%" alt="Sobol first-order and total indices">
</p>

Elevation shares depend on the SHAP explainer: with KernelExplainer in place of TreeExplainer they rise from 45.8% to
59.6% (Random Forest) and from 51.8% to 78.4% (XGBoost), with elevation still first.

### Sensitivity of the whole workflow

| Analysis | Test AUC | Hotspot, p̄ > 0.5 | High-agreement hotspot | Same category as main | Elevation first by SHAP |
|---|---:|---:|---:|---:|---:|
| Main analysis | 0.930–0.970 | 63.3% | 32.1% | 100% | 8/8 |
| Random non-flood | 0.839–0.900 | 20.3% | 3.7% | 31.9% | 6/8 |
| Elevation-matched non-flood | 0.763–0.882 | 24.8% | 3.1% | 23.0% | 0/8 |
| Copernicus DEM | 0.923–0.964 | 61.1% | 31.1% | 90.6% | 8/8 |
| Without rainfall factors | 0.935–0.970 | 65.5% | 40.0% | 78.4% | 8/8 |

<img src="outputs/figures/workflow_sensitivity_maps.png" alt="Ensemble mean and decision matrix under four alternatives">

<details>
<summary><b>More figures</b></summary>

| Figure | Description |
|---|---|
| ![](outputs/figures/flood_inventory.png) | Flood inventory |
| ![](outputs/figures/auc_comparison.png) | Test AUC with bootstrap intervals |
| ![](outputs/figures/class_areas.png) | Susceptibility class areas |
| ![](outputs/figures/bootstrap_uncertainty_maps.png) | Bootstrap uncertainty of each model |
| ![](outputs/figures/decision_matrix_rules.png) | Decision matrix under other rules |
| ![](outputs/figures/validation.png) | Spatial and temporal validation, accuracy by agreement class |
| ![](outputs/figures/reliability_curves.png) | Reliability curves |
| ![](outputs/figures/shap_summaries.png) | SHAP summaries |
| ![](outputs/figures/importance_agreement.png) | Agreement of factor importance between models |
| ![](outputs/figures/sobol_S2.png) | Second-order Sobol indices |
| ![](outputs/figures/sobol_interactions.png) | Sobol interactions |

</details>

All result tables are in [`outputs/tables`](outputs/tables).

## Repository structure

```
├── Flash_Flood_Susceptibility_KL.ipynb   full workflow with saved outputs
├── requirements.txt                      package versions of the saved run
├── data/README.md                        description of the input data (not redistributed)
└── outputs/
    ├── figures/                          figures produced by the notebook
    └── tables/                           result tables (CSV)
```

## How to run

1. Install Python 3.11 and the packages:
   ```bash
   pip install -r requirements.txt
   pip install --no-deps SALib==1.5.2
   ```
   SALib is installed separately because it asks for numpy 2.0 or later, while the saved run used numpy 1.26.4.
2. Put the input data in the `data` folder as described in [`data/README.md`](data/README.md):
   ```
   data/points/FinalFloodPoints_512.shp   (with .shx, .dbf and .prj)
   data/factors/<factor>.tif              the 14 conditioning factors
   data/alt_dem/Copernicus_DSM_COG_10_N03_00_E101_00_DEM.tif   alternative DEM (sensitivity analysis)
   data/removed_factors/<factor>.tif      optional: the four rainfall factors removed by the VIF screening
   ```
3. Open the notebook from this folder and run all cells from top to bottom.

A full run takes about 2 hours on a laptop with two cores (less with more cores); the slowest steps are the bootstrap
(Step 5.2), the cross-validated check of the decision matrix (Step 6.8) and the sensitivity analysis at the end. Tables,
maps (GeoTIFF) and figures are saved in `outputs/`; the GeoTIFF maps are not stored in this repository because of their
size. Random seeds are fixed, and `requirements.txt` lists the package versions of the saved run.

## Data availability

The input data are not redistributed. Flood records are available from the Department of Irrigation and Drainage (DID)
Malaysia (https://www.water.gov.my). The Copernicus GLO-30 DEM is openly available (European Space Agency, 2021;
https://doi.org/10.5069/G9028PQB). The other layers are available from the corresponding author on reasonable request;
see [`data/README.md`](data/README.md).

## What the 25 November 2026 version adds

- **Factor screening of all 18 candidates** (Step 2): all seven rainfall factors have VIF > 10; after removing the four
  longer-duration ones, the largest VIF among the other factors is 3.39 (`vif_18_factors.csv`).
- **Stricter temporal test** (Step 6.2): VIF screening and hyperparameter tuning are repeated with the 2017–2022 points
  only, the test is repeated after removing the 138 training points within 500 m of a test point, and elevation-only
  logistic regression is added as a baseline.
- **Class areas** (Step 4.4): a standard-deviation scheme (map mean ± 0.5 SD) replaces the fixed probability breaks.
- **Checks of the decision matrix** (Steps 5.4 and 6.8): comparison with a rule based on |p − 0.5| alone (96.6% of
  pixels agree), and cross-validated predictions at all 512 points with a test of whether σ<sub>tot</sub> helps to detect
  errors.
- **SHAP explainer comparison** (Step 7.1): KernelExplainer against TreeExplainer for Random Forest and XGBoost.
- **City-wide Sobol analysis** (Step 7.4): factors are sampled from all 254,799 pixels; the training-point and uniform
  designs are kept for comparison.
- **Numbers quoted in the manuscript** (Step 7.5) and **sensitivity of the whole workflow** to the non-flood sample, the
  DEM and the rainfall factors (final section).
- **Run record**: the notebook prints the Python and package versions used, and 95% Wilson intervals are reported for
  accuracies.
