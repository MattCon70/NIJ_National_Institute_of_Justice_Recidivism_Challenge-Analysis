# NIJ article: supplementary material, notebook and outputs (v03)

Anonymous repository for "Explainable AI and Racial Disparity in Recidivism Forecasting: A Race-Blind Model Audit of the NIJ Recidivism Challenge Data".

## Files

- `NIJ_Supplementary_Material_v03.docx`: complete Supplementary Material (Tables S1–S7, Figures S1–S5).
- `NIJ_recidivism_xai_analysis_v03.ipynb`: executed notebook with outputs. Its first cell lists, for every manuscript table and figure, the section that produces it.
- `nij_outputs/`: `figures/` (PNG, named by manuscript label), `tables/` (CSV), `highlights.txt`, `summary_of_findings.txt`, `run_metadata.json`. Uploaded as an unzipped folder so that the figures can be viewed directly in the repository.
- `NIJ_s_Recidivism_Challenge_Full_Dataset.csv`: the public NIJ file (SHA-256 `8868ef82337af0e382e1c8338237c490d2acdbb79747855a994e4e52f6ec2847`, 25,835 rows). Place it next to the notebook.
- Manuscript file (one PDF/DOCX): main text, References, then "Supplementary Material (not part of the main text)" with Tables S2, S5, S6 and S7. The other S items are only in the full supplement file.

## Numbering

Appendix tables of the earlier draft are now supplementary tables: A*k* → S*k* (A1→S1 … A7→S7). Main-text table numbers (1–20) are unchanged. Figures were renumbered:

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

In the manuscript file: Tables S2, S5, S6, S7 are reproduced; Tables S1, S3, S4 and Figures S1–S5 are repository only.

## Environment of the reported run

Python 3.13.18, numpy 2.5.3, pandas 3.0.5, scikit-learn 1.8.0, XGBoost 3.4.1, SHAP 0.54.1, Fairlearn 0.15.0, statsmodels, scipy. Seeds are fixed in the notebook. A full run takes about 1 hour on two CPU cores (Section 12.6 retrains models repeatedly); the text outputs of this run are identical to those of the earlier v02 run except for timings and the run timestamp. Table 20 (illustrative monitoring protocol) is not computed.
