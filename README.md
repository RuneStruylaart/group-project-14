# HDL Cholesterol, Sex and Glycaemic Control in U.S. Adults: An Analysis of NHANES 2021-2023

**LSABD group project · Group 14 · academic year 2026–2027**
Maxence Declerck, Janne Ducatteeuw, Rune Struylaart, Xena Wauters

This repository contains the annotated Jupyter notebook for our group project on the
National Health and Nutrition Examination Survey (NHANES) 2021–2023. We study how
high-density lipoprotein cholesterol (HDL-C) relates to long-term blood sugar (HbA1c),
which clinical and biochemical features differ in adults with diabetes-range HbA1c,
and whether diabetes-range status can be predicted from other measurements.

The results and their interpretation are described in the written report; this
repository holds the code that produces them.

---

## Table of contents

1. [Research questions](#research-questions)
2. [Repository structure](#repository-structure)
3. [Data](#data)
4. [Requirements and installation](#requirements-and-installation)
5. [Notebook structure](#notebook-structure)
6. [Outputs](#outputs)
7. [Main results](#main-results)
8. [Known limitations](#known-limitations)
9. [References](#references)

---

## Research questions

| Part | Question | Hypothesis | Method |
|---|---|---|---|
| **1** | Is the dataset suitable for analysis, and does it cluster by biology or by technical factors? | – | Missingness analysis, preprocessing, PCA, t-SNE, UMAP |
| **2** | Is HDL-C associated with HbA1c after adjustment for age, and does this association differ between men and women? | Lower HDL-C is associated with higher HbA1c, and the slope differs by sex | Nested multiple linear regression (OLS) with an HDL × sex interaction |
| **3** | Which features differ between adults with diabetes-range HbA1c (≥ 6.5%) and the rest? | Multiple features differ after correction for multiple testing | One regression per feature (106 features), Benjamini–Hochberg and Bonferroni correction |
| **4** | Can diabetes-range status be predicted without HbA1c and glucose? | Clinical and demographic variables give meaningful predictive performance | Logistic regression (L2) and random forest, tuned with cross-validation |

---

## Repository structure

```
.
├── README.md                                   ← this file
├── NHANES_project_v2.ipynb                     ← annotated notebook (all four parts)
├── requirements.txt                            ← Python packages and versions
└── data/                                       ← not included, see "Data"
    ├── NHANES_20212023_merged_filtered 1.csv   ← raw merged dataset (input)
    └── NHANES_20212023_codebook_filtered 1.csv ← codebook (input)
```

Files created when the notebook is run:

```
├── nhanes_clean.csv            ← complete cases (n = 2,801), used only for quality control
├── nhanes_clean_na.csv         ← preprocessed dataset with missing values (11,933 × 159), used in Parts 2–4
├── diabetes_model.joblib       ← final prediction model (Part 4)
└── fig1_qc.png … fig4_prediction.png   ← report figures (300 dpi)
```

---

## Data

**Source:** Centers for Disease Control and Prevention (CDC), National Center for Health
Statistics. *National Health and Nutrition Examination Survey, August 2021 – August 2023.*

**Study design:** NHANES is a cross-sectional survey of the U.S. population that combines
interviews (demographics, questionnaires), physical examinations (blood pressure, body
measurements) and laboratory tests (blood and urine). Some modules are only collected in
subgroups (for example adults only, or a fasting subsample), which explains the
block-wise pattern of missing values.

**Input files** (provided for the course):

| File | Content |
|---|---|
| `NHANES_20212023_merged_filtered 1.csv` | Merged dataset: 11,933 participants × 485 variables, one row per participant (`SEQN` = participant ID) |
| `NHANES_20212023_codebook_filtered 1.csv` | Variable names, labels and units; must be read with `encoding="cp1252"` |

**Key variables:**

| Variable | Meaning | Type |
|---|---|---|
| `LBXGH` | Glycated haemoglobin, HbA1c (%) | Continuous, log1p-transformed |
| `LBDHDD` | Direct HDL cholesterol (mg/dL) | Continuous, log1p-transformed |
| `RIDAGEYR` | Age at screening (years) | Continuous |
| `RIAGENDR` | Sex (1 = male, 2 = female) | Binary |
| `diab` | HbA1c ≥ 6.5% (diabetes range), derived | Binary (Parts 3–4) |

---

## Requirements and installation

**Software used:**

| Package | Version | Used for |
|---|---|---|
| Python | 3.13.9 | – |
| JupyterLab | 4.4.7 | Running the notebook |
| pandas | 3.0.2 | Data handling |
| NumPy | 2.3.5 | Numerical operations |
| matplotlib | 3.10.8 | Figures |
| seaborn | 0.13.2 | Figures |
| statsmodels | 0.15.0 | OLS regression, F-tests, Breusch–Pagan, VIF, multiple-testing correction |
| scikit-learn | 1.7.2 | PCA, t-SNE, pipelines, logistic regression, random forest, cross-validation, metrics |
| umap-learn | 0.6.0 | UMAP (Part 1) |
| joblib | (installed with scikit-learn) | Saving the final model (Part 4) |


## How to run

1. Clone or download this repository.
2. Put the two input CSV files in the same folder as `NHANES_project_v2.ipynb`.
3. Install the packages (see above).
4. Open the notebook in JupyterLab: `jupyter lab NHANES_project_v2.ipynb`.
5. Run all cells **from top to bottom** (*Kernel → Restart Kernel and Run All Cells*).

**Order matters:** Part 1 creates `nhanes_clean.csv` and `nhanes_clean_na.csv`, which
Parts 2–4 read. Each later part reloads its data from these files, so Parts 2, 3 and 4
can also be run on their own **after Part 1 has been run once**.

**Run time:** a few minutes on a standard laptop. The slowest steps are t-SNE/UMAP
(Part 1) and the random-forest grid search (Part 4).

---

## Notebook structure

Every step consists of a code cell followed by a markdown cell with:
**What** (what the code does) · **Why** (the reason for the choice) ·
**Result** (the actual numbers) · **Interpretation** (what it means for the question).

### Part 1 – Data exploration, preprocessing and quality control

| Step | What happens | Why |
|---|---|---|
| Loading | Raw data and codebook are loaded; variable types are inspected | Know what each variable is before choosing methods |
| Missingness | % missing per variable is plotted; variables with > 60% missing are removed | The plot shows blocks with a clear gap between 50% and 65% (survey modules collected in subgroups); the threshold lies in that gap |
| Detection limits | LOD flags are used, then removed; 9 measurements with > 50% of values below the detection limit are removed | Such variables carry little information |
| Duplicates | Measurements stored in two units (SI duplicates) and derived duplicates are removed; fasting time is combined into `fast_hours` | Avoid redundant and perfectly correlated features |
| Special codes | Codes such as 7/9 and 77/99 ("refused", "don't know") are recoded as missing | These are not real values and would distort the analyses |
| Transformation | `log1p` is applied to 79 skewed, non-negative variables (absolute skewness > 1) | Reduce skewness; `log1p` also works with zeros |
| Outliers | Values > 5 SD from the mean are flagged and inspected, but kept | They were biologically plausible (e.g. high HbA1c in diabetes) |
| Variable types | Hepatitis results, cuff size and session are set as categorical | Codes, not quantities |
| Two datasets | `nhanes_clean.csv`: complete cases (2,801) · `nhanes_clean_na.csv`: same preprocessing, missing values kept (11,933 × 159) | PCA/t-SNE/UMAP need complete data; later parts should not lose participants unnecessarily |
| QC | Standardisation, PCA, t-SNE and UMAP, coloured by sex, age and examination session | Check whether structure reflects biology or technical (batch) effects |

### Part 2 – Multivariable hypothesis test

| Step | What happens |
|---|---|
| Sample | Adults ≥ 20 years with HbA1c, HDL, age and sex available (n = 5,495) |
| Models | M0: HbA1c ~ age + sex · M1: + HDL · M2: + HDL × sex |
| Tests | F-tests comparing nested models (M0 vs M1, M1 vs M2); simple slopes for men and women |
| Assumptions | Residual plots, Q-Q plot, Breusch–Pagan test, VIF, Cook's distance |
| Sensitivity | HC3 robust standard errors, quadratic HDL term with joint F-test, excluding HbA1c ≥ 6.5%, adding age × sex |
| Validation | Cross-validated R² of M0–M2 and a Ridge model (scikit-learn) |

### Part 3 – Multiple testing study

| Step | What happens |
|---|---|
| Contrast | Adults with HbA1c ≥ 6.5% (n = 721) vs < 6.5% (n = 5,046) |
| Filtering (label-independent) | HbA1c, glucose and age excluded as outcomes; near-constant features (one value > 50%) removed; one feature of each pair with \|r\| > 0.90 removed → **106 features** |
| Model per feature | Standardised feature ~ diabetes range + age + sex, HC3 robust standard errors, complete cases per feature |
| Correction | Benjamini–Hochberg (FDR 5%) and Bonferroni (α = 0.05) |
| Visualisation | Volcano plot and forest plot of the 15 strongest effects |

### Part 4 – Machine learning application

| Step | What happens |
|---|---|
| Outcome | HbA1c ≥ 6.5% (binary classification) |
| Predictors | All numeric features + sex, **excluding** HbA1c, glucose and (in run 2) osmolality; complete cases → n = 2,881, 128 features |
| Split | Stratified 60 / 20 / 20 (train / validation / test), `random_state = 42` |
| Preprocessing | `StandardScaler` inside the pipeline, so it is fitted on training data only |
| Models | Dummy classifier, small model (age + BMI + sex), logistic regression (C = 1), L2 logistic regression (tuned C), random forest (tuned `max_depth`) |
| Tuning | `GridSearchCV`, 5-fold cross-validation on the training set, scoring = ROC-AUC |
| Threshold | Chosen by maximising F1 on the validation set |
| Evaluation | Test set: ROC-AUC (with bootstrap 95% CI), PR-AUC, confusion matrix, accuracy, sensitivity, specificity, precision |
| Inspection | Odds ratios per SD and permutation importance |
| Run 1 vs run 2 | Run 1 revealed leakage via serum osmolality (calculated from glucose); run 2 removes it and is the reported analysis |

### Figures

The last section of the notebook produces the four publication figures of the report
(Fig. 1 QC, Fig. 2 Part 2, Fig. 3 Part 3, Fig. 4 Part 4) with a consistent style and
saves them as PNG files (300 dpi).

---

## Outputs

| Output | Created in | Description |
|---|---|---|
| `nhanes_clean.csv` | Part 1 | Complete cases, 2,801 × 159 (QC only) |
| `nhanes_clean_na.csv` | Part 1 | Preprocessed data with missing values, 11,933 × 159 (Parts 2–4) |
| `fig1_qc.png`, `fig2_hypothesis.png`, `fig3_multiple_testing.png`, `fig4_prediction.png` | Figures section | Report figures, 300 dpi |
| `diabetes_model.joblib` | Part 4 | Final logistic-regression pipeline, saved with `joblib` |

---

## Main results

| Part | Result |
|---|---|
| **1** | 159 variables after preprocessing (130 numeric, 29 categorical). UMAP separated participants by sex and age, not by examination session: no batch effect. |
| **2** | Higher HDL-C was associated with lower HbA1c (≈ 0.08 percentage points lower per 10% higher HDL; R² 0.083 → 0.140). The linear HDL-C × sex interaction was not significant (p = 0.087), while the joint test in the quadratic model was significant (p = 0.004): the evidence for a sex difference is weak and model-dependent. |
| **3** | 71 of 106 features differed after Benjamini–Hochberg correction (54 after Bonferroni), forming a metabolic profile: higher urine albumin, BMI and triglycerides; lower HDL, magnesium and SHBG. |
| **4** | L2 logistic regression reached test ROC-AUC 0.89 (95% CI 0.85–0.93) and PR-AUC 0.47, outperforming the random forest (0.84) and the small model (0.77), but missed 23 of 58 cases (sensitivity 0.60). |

See the report for the full interpretation and limitations.

---

## Known limitations

- Cross-sectional data: all results are associations, not causal effects.
- No survey weights were used, so results are not representative of the U.S. population.
- Part 2 adjusts only for age and sex; BMI, physical activity, smoking and medication
  were not included.
- Part 4 uses complete cases for all numeric features (2,881 adults); multiple imputation
  could retain more participants.
- Some preprocessing decisions were made on the complete cases before the train/test split,
  and the same test set was used in both runs of Part 4.

---

## References

- Centers for Disease Control and Prevention, National Center for Health Statistics. (2024).
  *National Health and Nutrition Examination Survey 2021–2023* [Data set].
  https://wwwn.cdc.gov/nchs/nhanes/
- Harris, C. R., Millman, K. J., van der Walt, S. J., et al. (2020). Array programming with
  NumPy. *Nature, 585*(7825), 357–362. https://doi.org/10.1038/s41586-020-2649-2
- Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science &
  Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55
- McInnes, L., Healy, J., & Melville, J. (2018). UMAP: Uniform manifold approximation and
  projection for dimension reduction. *arXiv:1802.03426*.
- McKinney, W. (2010). Data structures for statistical computing in Python. *Proceedings of
  the 9th Python in Science Conference*, 56–61. https://doi.org/10.25080/Majora-92bf1922-00a
- Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python.
  *Journal of Machine Learning Research, 12*, 2825–2830.
- Seabold, S., & Perktold, J. (2010). Statsmodels: Econometric and statistical modeling
  with Python. *Proceedings of the 9th Python in Science Conference*, 92–96.
  https://doi.org/10.25080/Majora-92bf1922-011
- Waskom, M. L. (2021). seaborn: Statistical data visualization. *Journal of Open Source
  Software, 6*(60), Article 3021. https://doi.org/10.21105/joss.03021
