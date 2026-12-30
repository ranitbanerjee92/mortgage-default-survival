# Mortgage Default Timing: Survival Analysis on Freddie Mac Loan-Level Data

## 📓 Open in Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ranitbanerjee92/mortgage-default-survival/blob/main/notebooks/mortgage_default_survival.ipynb)


**Question:** Not just *whether* a mortgage defaults, but **when**, and which borrower and loan characteristics speed it up.

Most credit-risk portfolio projects train a yes/no default classifier on a ready-made file. This project starts from raw **loan-level origination and monthly performance files** (Freddie Mac, 2007 vintage, 50,000 loans, about 3 million loan-months), builds the default definition from scratch, and models the *timing* of default with survival analysis. It then tests whether a gradient-boosted model and a neural network can beat the classical Cox model, and reports the answer honestly.

---

## Headline results

| | |
|---|---|
| Loans modelled | 49,959 (2007 vintage), followed up to ~19 years |
| Outcomes | 8,130 defaults (16.3%), 40,800 prepaid or matured (81.7%), 1,029 censored (2.1%) |
| Cox model ranking power (test loans) | concordance **0.768** (std 0.0023 over 5 random splits; train 0.770) |
| Cox vs neural network vs boosting | 0.7678 vs **0.7692** vs 0.764 (boosting: one split only). Differences are within noise |
| Why competing risks matter | 1 − Kaplan-Meier says **36.2%** default by month 180; the competing-risks estimate is **16.2%**, matching the observed share |
| Risk effects fade with loan age | interest-rate hazard ratio 2.45 (months 0-24) → 1.70 (24-60) → 1.46 (60+) |
| Calibration at 60 months | predicted vs observed default risk within about 4 points in every risk decile |

### Selected charts

| Default risk by credit score band | Default vs prepayment (competing risks) |
|---|---|
| ![Kaplan-Meier by credit score](images/km_by_credit_score.png) | ![Cumulative incidence](images/cumulative_incidence.png) |

| Effect of the COVID-relief adjustment | Calibration of the Cox model (60 months) |
|---|---|
| ![Original vs adjusted definition](images/km_original_vs_adjusted.png) | ![Calibration](images/calibration.png) |

---

## What this project does, step by step

### 1. Data and audit
- Freddie Mac Single-Family Loan-Level Dataset, 2007 sample: origination file (one row per loan) and performance file (one row per loan per month).
- Column names assigned from the official layout and cross-checked against the data. A full **data dictionary** (meaning, type, valid range, "not available" code) drives the cleaning code.
- **Key audit finding:** zero nulls did not mean clean. "Not available" is stored as numeric codes (9999, 999, 99), which `info()` counts as valid values.

### 2. Cleaning (validated against the vendor's own rules)
- Placeholders replaced by true missing values; every numeric column checked against the documented range (0 violations); CLTV ≥ LTV rule verified on 49,998 loans.
- **DTI = 999 hides two cases** (not recorded vs above 65%), so a `dti_unavailable` flag was kept instead of imputing.
- 8 columns with no information in this vintage dropped (2 empty, 6 constant); dates, ZIP prefixes and MSA codes converted to proper types.

### 3. Exploratory data analysis (seaborn / matplotlib)
- **DTI is cut off at 65%** by the disclosure rule, so the visible distribution is truncated.
- **LTV spikes at round values**, with 25.7% of loans exactly at 80%. Mortgage insurance follows the 80% line: 98.8% of loans above 80% have it, almost none at or below.
- **16.2% of loans have a second loan**, so LTV alone understates leverage; CLTV adds information.
- **Loan amounts pile up at $417,000** (1,207 loans, the most common amount), consistent with the 2007 conforming loan limit.
- **Interest rates track borrower quality**: from the lowest to the highest rate band, average credit score falls from about 740 to 661.
- The share of loans with unavailable DTI varies from 0.3% to 6.7% by seller.

### 4. Performance file and the survival target
- 3,015,985 loan-months. Default = first month **90+ days delinquent (or REO)**, or a credit-event exit (short sale / charge-off, third-party sale, REO). Prepaid, sold, defect-removed and still-active loans are **censored**.
- **Data-quality discovery:** the reported loan age is unreliable. 3,080 loans have an age counter that resets to 0 mid-history, and 15.8% of loans enter the file after origination. The survival clock was rebuilt from the origination date, and late entry is handled with **delayed entry (left truncation)**.
- **COVID-relief adjustment:** a cluster of "defaults" in May-July 2020 was almost entirely loans under disaster or forbearance flags. Those delinquencies are no longer counted as defaults (135 loans reclassified), which removes a spurious step in the survival curve.

### 5. Survival analysis
- **Kaplan-Meier** curves by credit score, LTV band and DTI availability; **log-rank tests**.
- **Simpson's paradox:** loans at 80% LTV looked safer than 70-79% only because of loan-purpose mix; within each purpose, risk rises with LTV.
- **Competing risks** (Aalen-Johansen): default vs prepayment as competing exits. Prepayment is the dominant exit, and ignoring it overstates default risk by about 20 points at 180 months.

### 6. Cox proportional hazards model
- 19 features, readable units (per 10 credit-score points, per $100k, etc.), delayed entry via `entry_col`.
- Strongest associations (hazard ratios, adjusted): interest rate 1.88 per point, loan amount 1.43 per $100k, LTV 1.28 per 10 points, DTI 1.19 per 10 points; protective: credit score 0.92 per 10 points, purchase vs cash-out 0.54, two borrowers vs one 0.61.
- **Diagnostics:** proportional hazards test (seven features fail), windowed refits showing effects **fade with loan age**, sensitivity to the default threshold (60 / 90 / 180 days), random-split validation, and calibration at 24, 60 and 120 months.

### 7. Machine-learning comparison
| Model | Test concordance | Notes |
|---|---|---|
| Cox PH (baseline) | 0.7678 (5 splits) | interpretable hazard ratios |
| Neural network (PyTorch, 19-32-16-1, Cox loss, early stopping) | 0.7692 (5 splits) | hand-written partial-likelihood loss, verified first with a no-hidden-layer network that reproduced Cox |
| Gradient boosting (scikit-survival) | 0.764 (1 split) | about 62 minutes to fit, so not repeated |

**Conclusion:** flexible models add no meaningful ranking power over Cox on this data (mean difference +0.0014, smaller than the split-to-split spread). Cox is kept as the main model because its coefficients can be read and defended.

---

## Limitations (stated up front)
- **One vintage (2007).** Loan age and calendar time move together, so the age pattern of default risk cannot be separated from the 2008-2011 crisis. A second vintage is the natural next step.
- Validation uses random splits within one vintage; it does not test other years or economic conditions.
- The Cox model treats prepayment as censoring, so its predictions describe default risk in a world without prepayment. Calibration errors grow with the horizon (up to about 7-8 points at 120 months).
- Boosting was evaluated on one split with untuned settings; the neural network and boosting score within noise of Cox.
- Hazard ratios are associations, not causal effects. Interest rate overlaps with credit score and LTV.

## Repository layout
```
mortgage-default-survival/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── mortgage_default_survival.ipynb   # the full analysis, with notes on every step
├── images/                               # charts used in this README
└── data/
    └── README.md                         # how to download the data (data itself is NOT included)
```

## How to reproduce
1. Download the 2007 sample files from Freddie Mac (free registration): <https://freddiemac.com/research/datasets/sf-loanlevel-dataset>. See `data/README.md`.
2. Put `sample_orig_2007.txt` and `sample_perf_2007.txt` in `data/raw/`.
3. Open the notebook in Google Colab (badge above) or locally, and update the two path variables (`base`, `out_dir`) near the top.
4. `pip install -r requirements.txt`, then run the cells in order. The gradient-boosting cell takes about an hour; skip it if you only need the Cox and neural-network results.

*Tested on Google Colab (Python 3.13, scikit-survival 0.28.0, scikit-learn 1.9.1, PyTorch 2.14.1 CPU).*

## Data and licence note
Freddie Mac's data is **not redistributed here**; it is available from Freddie Mac under its own terms. This repository contains code, charts and aggregate results only.

## Author
**Ranit Banerjee** · [LinkedIn](https://www.linkedin.com/in/ranit-banerjee92/) · [GitHub](https://github.com/ranitbanerjee92)
