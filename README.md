# Zero-tuning tabular foundation modeling with Xiaomi-TabLDM for multi-SCM concrete strength prediction: Leakage-controlled benchmarking, robustness, and SHAP interpretability

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg)](https://www.python.org/)
[![Google Colab](https://img.shields.io/badge/Run%20in-Google%20Colab-F9AB00.svg?logo=googlecolab)](https://colab.research.google.com/github/CivilResearchLab/Xiaomi-TabLDM-Blended-Concrete-Strength/blob/main/notebooks/xiaomi_tabldm_concrete_pipeline.ipynb)

Official reproducibility repository for the manuscript **"Zero-tuning tabular foundation modeling with Xiaomi-TabLDM for multi-SCM concrete strength prediction: Leakage-controlled benchmarking, robustness, and SHAP interpretability"** (submitted to *AI in Civil Engineering*, Springer).

---

## Overview

This repository provides the complete, end-to-end experimental pipeline benchmarking zero-tuning **Xiaomi-TabLDM** (a pretrained tabular foundation model / Large Data Model operating via in-context learning) against **10 tuned conventional regressors** (Random Forest, Extra Trees, Gradient Boosting, HistGradientBoosting, XGBoost, LightGBM, CatBoost, RBF-SVR, Ridge, and MLP/ANN) and an **out-of-fold Level-1 Ridge stacking ensemble** on **1,456 multi-SCM concrete mixtures** (8 raw constituents + engineered `w/c` and `w/b` ratios; target: 28-day cylinder compressive strength, MPa).

Key methodological components implemented in the notebook:
1. **Leakage-controlled partitioning:** Exact 64-bit constituent hashing + union–find grouping ($K = 1,365$ mutually exclusive formulation groups across $N = 1,456$ rows), followed by an 80/20 `GroupShuffleSplit` (`seed = 42`) and 5-fold `GroupKFold` for 12-configuration hyperparameter search and OOF stacking.
2. **Uncertainty & calibration diagnostics:** Paired formulation-group bootstrap 95% confidence intervals ($B = 2,000$, `seed = 42`), 5-seed outer-split sensitivity (`{42, 101, 2024, 7, 13}`), residual diagnostics, and strength-regime error/bias stratification (`<35`, `35–60`, `>60` MPa).
3. **Data-scarcity stress testing:** Nested, group-intact development subsets at 20%, 40%, 60%, and 100% of $D_{\text{dev}}$.
4. **Coupled MCAR missing-input robustness:** Missing-completely-at-random masking at 5%–30% across 10 random seeds with algebraic co-masking and deterministic ratio recomputation across 5 imputers (Mean, Median, KNN $k=5$, IterativeImputer, and sequential `TabLDM-as-imputer`).
5. **Physical interpretability:** Model-agnostic Permutation SHAP (`bg = 25`, `eval = 80`, `max_evals = 150`, `seed = 42`) plus grouped net signed attribution magnitudes with $B = 2,000$ bootstrap 95% CIs.

---

## Repository Structure

```text
xiaomi-tabldm-concrete-strength/
├── README.md                                       # Project overview, run instructions, and output map
├── LICENSE                                         # MIT License for source code
├── .gitignore                                      # Standard Python, Jupyter, and output exclusions
├── requirements.txt                                # Exact pinned Python dependencies
├── notebooks/
│   └── xiaomi_tabldm_concrete_pipeline.ipynb       # Complete end-to-end reproducibility notebook
└── data/
    └── README.md                                   # Dataset source (Liu et al., 2025, Version 2) & format
```

---

## Exact Model & Software Pins

- **Xiaomi-TabLDM repository commit:** `b8ec5c87b66434d941f701795584d86853fd7f29`
- **Pretrained checkpoint (Hugging Face):** `occams/Xiaomi-TabLDM` → `checkpoints/v1/reg_default.ckpt`
- **Inference settings:** `n_estimators = 4`, `use_amp = False` (FP32), `batch_size = 8`, `outlier_threshold = 4.0`, `kv_cache = False`, `use_fa3 = False`, `random_state = 42`
- **Hardware:** NVIDIA CUDA GPU (tested on Google Colab T4 / V100 / A100)

---

## Running the Pipeline

### Option A: Google Colab (Recommended)
1. Upload `notebooks/xiaomi_tabldm_concrete_pipeline.ipynb` to Google Colab.
2. Enable GPU acceleration: **Runtime → Change runtime type → Hardware accelerator: T4 GPU** (or A100/V100).
3. Obtain the dataset (`SCM-based concrete final(CS).xlsx`) following [`data/README.md`](data/README.md) and place it in `/content/` or upload it when prompted by the notebook.
4. Keep `QUICK_MODE = False` in Cell 2 for the complete publication run (12 tuning configs, 10 MCAR seeds, 5 imputers, $B = 2,000$ bootstrap resamples).
5. Run all cells top-to-bottom. All outputs are automatically packaged into `result.zip`.

### Option B: Local CUDA Environment
```bash
git clone https://github.com/CivilResearchLab/Xiaomi-TabLDM-Blended-Concrete-Strength.git
cd xiaomi-tabldm-concrete-strength

python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Place SCM-based concrete final(CS).xlsx in the project root (or set DATA_PATH in Cell 2)
jupyter lab notebooks/xiaomi_tabldm_concrete_pipeline.ipynb
```

---

## Output-to-Manuscript Mapping

Running the notebook generates `result/Main_Paper/` and `result/Supplementary/` (archived as `result.zip`), mapping directly to the manuscript and Online Resource 1:

| Generated File | Manuscript / SI Target |
| :--- | :--- |
| `Main_Paper/figures/15_correlation_heatmap_10features.*` | Main Paper — Fig. 2 (Pearson correlation matrix) |
| `Main_Paper/tables/final_metrics.csv`, `holdout_metric_CIs.csv` | Main Paper — Table 3 (Holdout performance & 95% CIs) |
| `Main_Paper/figures/02_actual_vs_predicted.*` | Main Paper — Fig. 4 (Parity plots) |
| `Main_Paper/tables/table4_residual_diagnostics.csv` | Main Paper — Table 4 & Table 5 (Residual & strength-regime diagnostics) |
| `Main_Paper/figures/26_taylor_diagram.*` | Main Paper — Fig. 5 (Taylor diagram) |
| `Main_Paper/figures/29_strength_regime_diagnostics.*` | Main Paper — Fig. 6 (Strength-regime error & bias) |
| `Main_Paper/tables/paired_Xiaomi_differences.csv`, `holdout_multi_seed_summary.csv` | Main Paper — Table 6 (Paired bootstrap & 5-split sensitivity) |
| `Main_Paper/figures/05_paired_RMSE_differences.*` | Main Paper — Fig. 7 (Paired RMSE forest plot) |
| `Main_Paper/tables/table7_small_sample_summary.csv` | Main Paper — Table 7 (Data-scarcity benchmark) |
| `Main_Paper/figures/small_sample_R2_RMSE_MAE_3panel.*` | Main Paper — Fig. 8 (Small-sample learning curves) |
| `Main_Paper/tables/table8_mcar_downstream.csv` | Main Paper — Table 8 (MCAR imputation & downstream robustness) |
| `Main_Paper/tables/tabldm_feature_importance_shap.csv`, `shap_grouped_attributions.csv` | Main Paper — Table 9 & Section 3.6 (Permutation SHAP & grouped attributions) |
| `Main_Paper/figures/10_shap_summary_tabldm.*` | Main Paper — Fig. 9 (Permutation SHAP beeswarm) |
| `Supplementary/figures/Fig_S1_11_feature_distributions.*` | Online Resource 1 — Fig. S1 (Raw constituent distributions) |
| `Supplementary/figures/Fig_S2_22_stack_meta_coefficients.*` | Online Resource 1 — Fig. S2 (Ridge meta-learner coefficients) |
| `Supplementary/tables/Table_S1_winning_hyperparameters_cv_rmse.csv` | Online Resource 1 — Table S1 (Winning hyperparameters & CV RMSE) |
| `Supplementary/tables/Table_S2_table10_imputation_nrmse_by_feature.csv` | Online Resource 1 — Tables S2a–S2b (Feature-level imputation NRMSE) |
| `Supplementary/tables/Table_S3_table10_mcar_downstream_all_imputers.csv` | Online Resource 1 — Table S3 (12-model MCAR breakdown across 5 imputers) |

---

## Citation

If you use this code or experimental protocol in your research, please cite our paper (update bibliographic fields upon publication):

```bibtex
@article{author2026xiaomitabldm,
  title   = {Zero-tuning tabular foundation modeling with {Xiaomi-TabLDM} for multi-{SCM} concrete strength prediction: Leakage-controlled benchmarking, robustness, and {SHAP} interpretability},
  author  = {Author, First and Author, Second and Author, Third},
  journal = {AI in Civil Engineering},
  year    = {2026},
  note    = {Under review}
}
```

Please also cite the underlying dataset (Liu et al., 2025, Version 2) and Xiaomi-TabLDM (Wang et al., 2026).

---

## License

The source code in this repository is released under the [MIT License](LICENSE). Third-party datasets and pretrained model weights remain subject to their respective original licenses.
