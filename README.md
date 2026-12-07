# Predicting High-Cost Healthcare Utilization

Predicting whether a person will fall in the top 5% of annual healthcare spending, using demographic, socioeconomic, and chronic-condition data from the Medical Expenditure Panel Survey (MEPS).

## Overview

Healthcare spending in the United States is concentrated in a small share of the population. Identifying who is likely to become high-cost before that cost is incurred, using only information available early (demographics, socioeconomic status, chronic conditions), could support earlier and better-targeted preventive outreach.

This project builds and compares six models (three algorithms × two feature sets) to predict whether an individual's annual healthcare expenditure falls in the top 5% of the survey-weighted distribution, and uses the best model's coefficients to test whether income and insurance status remain associated with high spending after accounting for chronic conditions.

## Data

- **Source:** [Medical Expenditure Panel Survey (MEPS) 2024 Full-Year Consolidated Data File, HC-256](https://meps.ahrq.gov/mepsweb/data_stats/download_data_files_detail.jsp?cboPufNumber=HC-256), maintained by the Agency for Healthcare Research and Quality (AHRQ).
- **Population:** A nationally representative sample of the U.S. civilian, noninstitutionalized population, filtered to adults aged 18+ (final sample: 15,329 adults).
- **Target:** `HIGH_COST`, a binary variable equal to 1 when an individual's total annual healthcare expenditure (`TOTEXP24`) falls within the top 5% of the survey-weighted distribution (860 individuals, 5.61% of the sample).
- **Features:** 19 variables selected from the full file — nine demographic and socioeconomic features, seven chronic-condition indicators (plus a derived comorbidity count, `NUM_CONDITIONS`), and three structural variables (`DUPERSID`, `PERWT24F`, `TOTEXP24`) used to build the target and identify individuals rather than as model inputs.

The raw MEPS data file is **not included in this repository**. It's a public use file, but it's large and AHRQ asks that users download it directly rather than have it redistributed. See `data/README.md` for exact download instructions and the full variable list.

## Approach

Two parallel feature sets were built to isolate the predictive and explanatory value of chronic-condition information:

- **Feature Set 1 (demographics + socioeconomic only):** age, sex, race/ethnicity, region, poverty category, insurance type, marital status, education, family size.
- **Feature Set 2 (Feature Set 1 + chronic conditions):** Feature Set 1 plus seven chronic-condition indicators (diabetes, hypertension, asthma, CHD, high cholesterol, cancer, stroke) and the derived comorbidity count.

Three algorithms were trained on each feature set: logistic regression, a decision tree, and a random forest, all using `class_weight='balanced'` to address the 5.61% positive-class rate. Both feature sets use an identical stratified 70/30 train/test split (10,730 train / 4,599 test). Hyperparameter tuning (decision tree max depth; random forest minimum leaf size and max features) was kept deliberately light: a small grid searched with 5-fold cross-validation, scored by PR-AUC rather than accuracy.

Because only 5.61% of the data is high-cost, models are evaluated primarily with PR-AUC and recall rather than accuracy or ROC-AUC alone. An operating threshold (the top 10% of predicted risk) was chosen using only 5-fold cross-validated predictions on the training set, never the test set, then applied unchanged to the test set.

## Results

| Feature Set | Algorithm | ROC-AUC | PR-AUC | Precision @ top-10% | Recall @ top-10% |
|---|---|---|---|---|---|
| Demographics only | Logistic Regression | 0.687 | 0.096 | 0.117 | 0.205 |
| Demographics only | Decision Tree | 0.669 | 0.087 | 0.107 | 0.244 |
| Demographics only | Random Forest | 0.679 | 0.096 | 0.090 | 0.174 |
| Demographics + Conditions | Logistic Regression | 0.761 | 0.174 | 0.179 | 0.310 |
| Demographics + Conditions | Decision Tree | 0.730 | 0.139 | 0.193 | 0.283 |
| Demographics + Conditions | Random Forest | 0.752 | 0.153 | 0.174 | 0.326 |

Full metrics, including CV PR-AUC and selected hyperparameters, are in `results/model_metrics.csv`.

**Key findings:**

- Adding chronic-condition indicators improved PR-AUC by 59% to 81% across all three algorithms. The best model (logistic regression, demographics + conditions) reached a PR-AUC of 0.174 against a 0.0561 chance baseline, about 3.1 times better than chance.
- Comparing odds ratios from the logistic regression model across both feature sets: age's odds ratio shrank substantially (1.72 → 1.35) once chronic conditions were added, consistent with age partly acting as a proxy for illness burden. The uninsured odds ratio, by contrast, barely moved (0.125 → 0.141), and income-category odds ratios stayed in a stable 0.6–0.9 range across both models — suggesting these disparities are not primarily explained by the seven chronic conditions measured here.
- For the decision tree and random forest models, age and comorbidity count were consistently the two most influential features.

## Limitations

No formal significance testing was performed (scikit-learn's `LogisticRegression` doesn't report p-values or confidence intervals). MEPS survey weights were used to construct the target but not passed into any model's `.fit()` call, so models themselves fit on the unweighted sample. The uninsured odds ratio should be read as an association, not a causal claim. No fairness audit across race or ethnicity was performed. The analysis is cross-sectional, using a single MEPS panel year.

## Repository structure

```
meps-high-cost-prediction/
├── README.md
├── requirements.txt
├── data/
│   └── README.md            # how to download the MEPS HC-256 file
├── notebooks/
│   └── IS_428_Project_1.ipynb
├── figures/
│   ├── class_distribution.png
│   ├── poverty_category.png
│   └── pr_curve.png
└── results/
    └── model_metrics.csv
```

## Reproducing this analysis

1. Download the MEPS HC-256 file following the instructions in `data/README.md`.
2. `pip install -r requirements.txt`
3. Open `notebooks/IS_428_Project_1.ipynb` and run all cells (update the file path to point to your downloaded data).

The notebook was built in Google Colab. If you run it locally, skip the `google.colab` download lines in the cell that saves `meps_adults_cleaned.csv`; the rest runs as-is.
