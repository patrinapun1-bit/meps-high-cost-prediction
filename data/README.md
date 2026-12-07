# Data

This project uses the **Medical Expenditure Panel Survey (MEPS) 2024 Full-Year Consolidated Data File (HC-256)**, maintained by the Agency for Healthcare Research and Quality (AHRQ).

## Download

1. Go to: https://meps.ahrq.gov/mepsweb/data_stats/download_data_files_detail.jsp?cboPufNumber=HC-256
2. Download the HC-256 Full-Year Consolidated data file (available in several formats; a flat ASCII file or SAS transport file both work, loaded into pandas as needed).
3. Place the downloaded file in this `data/` folder (this folder is gitignored so the raw file itself is never committed).

## Variables used

**Demographic and socioeconomic (9):**
`AGE24X`, `SEX`, `RACETHX`, `REGION24`, `POVCAT24`, `INSCOV24`, `MARRY24X`, `EDUCYR`, `FAMSZE24`

**Chronic condition indicators (7), used to build `NUM_CONDITIONS`:**
`DIABDX_M18`, `HIBPDX`, `ASTHDX`, `CHDDX`, `CHOLDX`, `CANCERDX`, `STRKDX`

**Structural / target-construction variables (3), not used as model inputs:**
`DUPERSID` (person identifier), `PERWT24F` (survey weight), `TOTEXP24` (total annual expenditure — used to build the `HIGH_COST` target)

## Preprocessing summary

1. Filtered to adults aged 18+.
2. Recoded MEPS's negative missing-value codes (-1, -7, -8, -9) to `NaN`.
3. Constructed the binary target `HIGH_COST` using the survey-weighted 95th-percentile threshold of `TOTEXP24` (weighted by `PERWT24F`).
4. Converted the seven chronic-condition variables to standard 1/0 indicators and summed them into `NUM_CONDITIONS`.
5. Imputed remaining missing values and one-hot encoded categorical variables (dropping one reference category per variable).

See the notebook (`notebooks/IS_428_Project_1.ipynb`) for full detail.
