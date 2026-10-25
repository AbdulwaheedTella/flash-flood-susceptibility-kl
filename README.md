# Flash Flood Susceptibility Mapping in Kuala Lumpur

**A multi-model machine learning framework with uncertainty quantification and explainability**

![Status](https://img.shields.io/badge/status-under%20peer%20review-orange)
![Python](https://img.shields.io/badge/python-3.12%2B-blue)
![Models](https://img.shields.io/badge/models-8-informational)
![Study area](https://img.shields.io/badge/study%20area-241.6%20km%C2%B2%20%40%2030%20m-success)

> [!IMPORTANT]
> **Confidential: manuscript under peer review.** This repository is shared privately with invited
> reviewers and collaborators only. Please do not redistribute, cite or reuse the code, figures or
> results until the paper is published. All rights reserved.

<p align="center">
  <img src="outputs/figures/decision_matrix.png" width="440" alt="Susceptibility–uncertainty decision matrix for Kuala Lumpur">
  <br><em>Susceptibility–uncertainty decision matrix: where flash flood hotspots are robust to model choice and sampling, and where they are not.</em>
</p>

---

## At a glance

| | |
|---|---|
| **Problem** | Flash floods are the most frequent hydro-hazard in Kuala Lumpur, yet susceptibility maps are usually built with a single model and presented without any measure of how much they can be trusted. |
| **Approach** | Eight machine learning models are trained on the same inventory and their disagreement and sampling variability are turned into a pixel-level uncertainty map, which is crossed with susceptibility to give a decision matrix for planners. |
| **Data** | 512 inventory points (256 flash flood locations from DID Malaysia annual flood reports, 2017–2025, and 256 non-flood points), 14 conditioning factors on a 30 m grid (254,799 pixels). |
| **Models** | Random Forest, CatBoost, XGBoost, SVM, Logistic Regression, MLP, KNN, GAM |
| **Methods** | VIF screening · grid search with 10-fold CV · bootstrap AUC CIs and DeLong tests · inter-model and bootstrap uncertainty · law of total variance · spatial-block, temporal and alternative-sample validation · calibration · SHAP · Sobol sensitivity analysis |
| **Stack** | Python, scikit-learn, CatBoost, XGBoost, pyGAM, SHAP, SALib, rasterio, GeoPandas, statsmodels |

## Key findings

- **All eight models discriminate well** (test AUC 0.930–0.970), and **none is significantly better
  than another** after Bonferroni correction (smallest adjusted DeLong p = 0.53). Picking "the best
  model" by AUC alone is not supported.
- **The models still disagree on the map.** All eight agree on the class of only **67.5%** of pixels,
  and the inter-model probability range exceeds 0.6 on **28.2%** of the city. Between-model spread
  (RMS SD 0.169) is larger than within-model bootstrap spread (0.134), so model choice is the main
  source of uncertainty.
- **The decision matrix separates robust from fragile hotspots.** 32.1% of Kuala Lumpur is a
  high-agreement hotspot and 31.2% a low-agreement hotspot. At held-out test points, the ensemble is
  **95.7% accurate in high-agreement areas versus 85.7% in low-agreement areas**, so the uncertainty
  layer tells users where the map is reliable.
- **Results hold up out of sample.** Spatial-block CV AUC 0.887–0.968; trained on 2017–2022 events,
  the ensemble detects **92.9% of the 42 new events reported in 2023–2025** (AUC 0.951).
- **Elevation dominates every model** (27–76% of mean |SHAP|), followed by NDVI, distance to river,
  TWI and monthly rainfall. Elevation baselines and elevation-matched non-flood samples are reported
  openly to show how much of the skill comes from terrain contrast.

## Workflow

```mermaid
flowchart LR
    A["<b>1. Data preparation</b><br/>512 inventory points<br/>14 factor rasters, 30 m"] --> B["<b>2. Factor screening</b><br/>VIF &lt; 10<br/>18 → 14 factors"]
    B --> C["<b>3. Model development</b><br/>8 models<br/>grid search, 10-fold CV"]
    C --> D["<b>4. Evaluation & mapping</b><br/>AUC + bootstrap CI<br/>DeLong tests, maps"]
    D --> E["<b>5. Uncertainty</b><br/>inter-model + bootstrap<br/>σ_tot, decision matrix"]
    E --> F["<b>6. Validation</b><br/>spatial, temporal<br/>calibration, baselines"]
    F --> G["<b>7. Interpretation</b><br/>SHAP, Sobol"]
```

## Results

### Model performance on the held-out test set (154 points)

| Model | Precision | Recall | F1 | Accuracy | AUC [95% CI] |
|---|---:|---:|---:|---:|---|
| Random Forest | 0.952 | 0.963 | 0.958 | 0.955 | **0.970** [0.939–0.994] |
| CatBoost | 0.951 | 0.951 | 0.951 | 0.948 | 0.967 [0.936–0.992] |
| Logistic Regression | 0.906 | 0.939 | 0.922 | 0.916 | 0.967 [0.933–0.992] |
| XGBoost | 0.963 | 0.963 | **0.963** | **0.961** | 0.965 [0.928–0.993] |
| GAM | 0.895 | 0.939 | 0.917 | 0.909 | 0.965 [0.932–0.991] |
| MLP | 0.918 | 0.951 | 0.934 | 0.929 | 0.960 [0.924–0.989] |
| SVM | 0.918 | 0.951 | 0.934 | 0.929 | 0.958 [0.921–0.988] |
| KNN | 0.867 | 0.951 | 0.907 | 0.896 | 0.930 [0.883–0.967] |

### Validation beyond a random split (AUC)

| Model | Random CV | Spatial-block CV | Temporal test (2023–25) |
|---|---:|---:|---:|
| Random Forest | 0.977 | 0.955 | 0.946 |
| CatBoost | 0.979 | 0.968 | 0.946 |
| XGBoost | 0.975 | 0.953 | 0.950 |
| SVM | 0.965 | 0.926 | 0.950 |
| Logistic Regression | 0.972 | 0.962 | 0.953 |
| MLP | 0.966 | 0.951 | 0.953 |
| KNN | 0.937 | 0.887 | 0.929 |
| GAM | 0.971 | 0.952 | 0.951 |

### Susceptibility maps from the eight models

<img src="outputs/figures/susceptibility_maps.png" alt="Susceptibility maps from eight models">

### Uncertainty

Inter-model and bootstrap uncertainty (100 refits per model) are combined with the law of total variance,

$$\sigma_{tot}^2 = \sigma_{IM}^2 + \frac{1}{M}\sum_{m=1}^{M} \sigma_{BS,m}^2 ,$$

and a pixel is classed as **high-agreement** when $|\bar{p} - 0.5| \ge 1.96\,\sigma_{tot}$.

<img src="outputs/figures/intermodel_uncertainty.png" alt="Ensemble mean and inter-model uncertainty maps">

### Explainability

<p>
  <img src="outputs/figures/shap_importance.png" width="49%" alt="SHAP factor importance">
  <img src="outputs/figures/sobol_S1_ST.png" width="49%" alt="Sobol first-order and total indices">
</p>

<details>
<summary><b>More figures</b> (click to expand)</summary>

| Figure | Description |
|---|---|
| ![](outputs/figures/flood_inventory.png) | Flood inventory |
| ![](outputs/figures/auc_comparison.png) | Test AUC with bootstrap CIs and distributions |
| ![](outputs/figures/class_areas.png) | Susceptibility class areas by model |
| ![](outputs/figures/bootstrap_uncertainty_maps.png) | Bootstrap uncertainty per model |
| ![](outputs/figures/decision_matrix_rules.png) | Decision matrix under alternative rules |
| ![](outputs/figures/validation.png) | Spatial and temporal validation |
| ![](outputs/figures/reliability_curves.png) | Calibration (reliability) curves |
| ![](outputs/figures/shap_summaries.png) | SHAP summaries for all models |
| ![](outputs/figures/importance_agreement.png) | Agreement of factor importance between models |
| ![](outputs/figures/sobol_S2.png) | Second-order Sobol indices |
| ![](outputs/figures/sobol_interactions.png) | Factor interactions |

</details>

All result tables are in [`outputs/tables`](outputs/tables).

## Repository structure

```
├── Flash_Flood_Susceptibility_KL.ipynb   full workflow (phases 1–7), with outputs
├── requirements.txt                      pinned package versions
├── data/
│   └── README.md                         description of the input data (not redistributed)
└── outputs/
    ├── figures/                          all figures produced by the notebook
    └── tables/                           all result tables (CSV)
```

## Reproducing the results

1. Install Python 3.12 or later and the packages:
   ```bash
   pip install -r requirements.txt
   ```
2. Place the input data as described in [`data/README.md`](data/README.md):
   ```
   data/points/FinalFloodPoints_512.shp   (with .shx, .dbf and .prj)
   data/factors/<factor>.tif              the 14 conditioning factors
   ```
3. Open the notebook from the repository root and run all cells from top to bottom.

A full run takes about 40 minutes on a laptop (most of it is the bootstrap in Step 5.2). Fixed random
seeds and the pinned versions give the same results on every run. The GeoTIFF maps written to
`outputs/maps/` are not tracked here because of their size.

## Data availability

Flood records are from the Department of Irrigation and Drainage (DID) Malaysia
(https://www.water.gov.my). The DEM is from the Department of Survey and Mapping Malaysia (JUPEM).
The input layers are not redistributed in this repository; they are available from the corresponding
author on reasonable request.

## Citation

The citation will be added here once the paper is published.

---

<sub>© Abdulwaheed Tella. Shared for peer-review purposes only. All rights reserved.</sub>
