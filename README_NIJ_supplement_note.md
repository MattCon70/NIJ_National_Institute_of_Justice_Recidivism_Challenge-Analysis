# NIJ article: supplementary material, notebook and outputs (v04)

Anonymous repository for "Explainable AI and Racial Disparity in Recidivism Forecasting: A Race-Blind Model Audit of the NIJ Recidivism Challenge Data".

## Files

- `NIJ_Supplementary_Material_v04.docx` and `NIJ_Supplementary_Material_v04.pdf`: complete Supplementary Material (Tables S1–S9, Figures S1–S5), same content in both formats. The PDF can be viewed directly in the repository; the Word file is a binary document and should be downloaded.
- `NIJ_recidivism_xai_analysis_v04.ipynb`: executed notebook with outputs. Its first cell lists, for every manuscript table and figure, the section that produces it.
- `nij_outputs/`: `figures/` (PNG, named by manuscript label), `tables/` (CSV), `highlights.txt`, `summary_of_findings.txt`, `run_metadata.json`. Uploaded as an unzipped folder so that the figures can be viewed directly in the repository.
- `requirements.txt`: exact package versions of the reported run.
- `NIJ_s_Recidivism_Challenge_Full_Dataset.csv`: the public NIJ file (SHA-256 `8868ef82337af0e382e1c8338237c490d2acdbb79747855a994e4e52f6ec2847`, 25,835 rows). Place it next to the notebook.
- `compas-scores-two-years.csv` (optional): the public ProPublica COMPAS file, used only by the notebook's Section 11 (a descriptive COMPAS comparison). If it is not next to the notebook, the notebook tries to download it and skips Section 11 when that fails; no other result depends on it.
- Manuscript file (one PDF/DOCX): main text, References, then "Supplementary Material (not part of the main text)" with Tables S2, S5, S6, S7, S8 and S9. Tables S1, S3, S4 and Figures S1–S5 are only in the full supplement file.

## How to reproduce

1. Create a Python 3.13 environment and run `pip install -r requirements.txt`.
2. Put the notebook and the data file(s) in one folder (the notebook writes `nij_outputs/` next to itself).
3. Run all cells in order (`jupyter nbconvert --to notebook --execute NIJ_recidivism_xai_analysis_v04.ipynb`). All random seeds are set in the configuration cells (primary split 42; repeated splits 100–129; retrain bootstrap 2026) and no cell depends on state outside the notebook.
4. Expected run time is about 1 hour on two CPU cores; Section 12.6 (repeated splits and retrain bootstrap, now including the logistic regression) takes most of it. A quick test run is possible by lowering `N_SPLITS_NB` and `N_BOOT_RETRAIN` in the Section 12 configuration cell (the reported results use 30 and 200).
5. Compare with `nij_outputs/tables/`: the random forest and logistic regression numbers reproduce to the third decimal; XGBoost AUCs can differ by up to 0.002 and its FPR ratios by about 0.01 across library versions and machines (Section 3.11 of the manuscript).

Table 20 (illustrative monitoring protocol) is not computed.

## What changed from v03

- Section 12.3: the matched-flag-rate table has a new column, "Interval for the ratio difference excludes 0" (from unrounded bounds), used for the asterisks in Table 12.
- Section 12.6/12.7: the logistic regression is also retrained in every out-of-bag bootstrap replicate (Table 7, last-but-one column; `table_rev_retrain_bootstrap_*.csv`). Random forest and XGBoost results are unchanged.
- Section 12.20 (new): mitigation for the History models (random forest, XGBoost, logistic regression): `table_rev_mitigation_history.csv` (Table 19 rows and Table S8). The same function reproduces the Full random forest rows of Section 12.11 exactly (checked by an assertion).
- Section 12.21 (new): calibration-preserving post-processing for the History forest: `table_rev_pleiss_history.csv` (Table S6).
- Section 12.22 (new): SHAP decomposition of the group gap for the History random forest: `table_rev_shap_history_inputs.csv` (per input) and `table_rev_shap_history_clusters.csv` (Table S9).
- Section 12.23 (new): highlights G–I appended to `highlights.txt`.

## Numbering

Appendix tables of the earlier draft are now supplementary tables: A*k* → S*k* (A1→S1 … A7→S7); S8 and S9 are new in v04. Main-text table numbers (1–20) are unchanged. Figures were renumbered:

| Earlier | Now |
|---|---|
| Figure 1 | Figure 1 |
| Figure 2 (ROC) | Figure S1 |
| Figure 3 (SHAP summary) | Figure S2 |
| Figure 4 (SHAP dependence by race) | Figure 2 |
| Figure 5 (SHAP gap decomposition) | Figure 3 |
| Figure 6 (error rates by race) | Figure 4 |
| Figure 7 (calibration by race) | Figure 5 |
| Figure 8 (Georgia score predictive parity) | Figure S3 |
| Figure 9 (matched flag rate) | Figure S4 |
| Figure 10 (FPR ratio across analyses) | Figure S5 |

## Environment of the reported run

Python 3.13.18, numpy 2.5.3, pandas 3.0.5, scikit-learn 1.8.0, XGBoost 3.4.1, SHAP 0.54.1, Fairlearn 0.15.0, scipy 1.18.1, matplotlib 3.11.2 (see `requirements.txt`).
