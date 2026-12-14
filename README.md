# Heart Disease and Exercise Heart Rate (R)

**Does the peak heart rate a patient reaches on a treadmill test predict heart disease, after accounting for age and sex?**

![R](https://img.shields.io/badge/R-4.3-276DC3?logo=r&logoColor=white)
![tidyverse](https://img.shields.io/badge/tidyverse-2.0-1A162D)
![pROC](https://img.shields.io/badge/pROC-ROC%20%26%20AUC-2E86AB)
![Jupyter](https://img.shields.io/badge/Jupyter-IRkernel-F37626?logo=jupyter&logoColor=white)

Using the Cleveland Heart Disease dataset (303 patients), this project tests whether maximum exercise heart rate differs between patients with and without heart disease, then fits logistic regression models to see whether it remains a predictor once age and sex are controlled for.

📓 **[Analysis notebook](notebooks/heart_disease_analysis.ipynb)** · 🌐 **[Notebook with all outputs (HTML)](reports/heart_disease_analysis.html)**

---

## Key findings

| Question | Answer |
|---|---|
| **Do patients with heart disease reach a lower peak heart rate?** | Yes: **139 vs 158 bpm** on average, a 19 bpm gap (Welch *t*-test, 95% CI 14 to 24 bpm, *p* < 0.001). |
| **Does heart rate still matter after adjusting for age and sex?** | Yes. Each extra **10 bpm** is associated with about **33% lower odds** of heart disease (OR 0.67, 95% CI 0.58 to 0.76), almost unchanged from the unadjusted model (OR 0.65). |
| **What else predicts disease?** | Men have **4.5× the odds** of women (95% CI 2.5 to 8.3). Age adds little once heart rate is in the model (*p* = 0.05). |
| **How well do the models discriminate?** | Heart rate alone: AUC **0.75**. Adding age and sex: AUC **0.79** (DeLong test *p* = 0.02). Repeated 10-fold cross-validated AUC is 0.74 and 0.78, so the models are not overfit. |

<p align="center">
  <img src="figures/max_hr_by_disease.png" width="48%" alt="Maximum heart rate by heart disease status">
  <img src="figures/predicted_probability.png" width="48%" alt="Predicted probability of heart disease by maximum heart rate and sex">
</p>

## Data

[Cleveland Heart Disease dataset](https://archive.ics.uci.edu/dataset/45/heart+disease) from the UCI Machine Learning Repository (Cleveland Clinic Foundation, 1988). Included in [`data/Cleveland_hd.csv`](data/Cleveland_hd.csv).

| | |
|---|---|
| Patients | 303 |
| With heart disease (any severity) | 139 (45.9%) |
| Male | 206 (68.0%) |
| Disease rate, men vs women | 55% vs 26% |
| Missing values in variables used | None |

The original outcome (`class`, 0 to 4 by severity) is collapsed to a binary outcome: any disease vs none.

## Methods

- **Exploratory analysis:** distribution of maximum heart rate, its relationship with age and sex, correlations among age, resting blood pressure, cholesterol and heart rate
- **Hypothesis test:** Welch two-sample *t*-test of maximum heart rate by disease status
- **Logistic regression:** Model 1 (heart rate only) and Model 2 (heart rate + age + sex); odds ratios with profile-likelihood confidence intervals
- **Evaluation:** ROC curves and AUC, DeLong test comparing the two models, repeated 10-fold cross-validated AUC (5 repeats)

## Selected results

**Odds ratios** (logistic regression)

| Term | Model 1 | Model 2 |
|---|---|---|
| Max heart rate (per 10 bpm) | 0.65 [0.57, 0.73] | **0.67 [0.58, 0.76]** |
| Age (per year) | – | 1.03 [1.00, 1.07] |
| Male vs female | – | **4.45 [2.47, 8.27]** |

**Discrimination**

| Model | In-sample AUC | Cross-validated AUC |
|---|---|---|
| Heart rate only | 0.745 | 0.738 |
| **Heart rate + age + sex** | **0.790** | **0.778** |

<p align="center">
  <img src="figures/roc_curves.png" width="48%" alt="ROC curves for both models">
  <img src="figures/max_hr_vs_age.png" width="48%" alt="Maximum heart rate vs age by disease status">
</p>

## Repository structure

```
.
├── notebooks/
│   └── heart_disease_analysis.ipynb   # cleaning, EDA, t-test, logistic regression, ROC
├── reports/
│   └── heart_disease_analysis.html    # executed notebook with all outputs
├── figures/                           # figures exported from the notebook
├── data/
│   └── Cleveland_hd.csv               # UCI Cleveland Heart Disease data
└── README.md
```

## Reproducing the analysis

The notebook uses the R kernel for Jupyter ([IRkernel](https://irkernel.github.io/)).

```r
install.packages(c("tidyverse", "pROC", "IRkernel"))
IRkernel::installspec()
```

Then open `notebooks/heart_disease_analysis.ipynb` and run all cells. Data is read from `../data/` and figures are written to `../figures/`. Random seed 123 is used for cross-validation.

## Limitations

- 303 patients from a single clinic in 1988; results may not generalize to other populations.
- Observational data: a lower peak heart rate may reflect existing disease, medication such as beta blockers (not recorded) or lower fitness, so the association is not causal.
- The model deliberately uses only three predictors to answer one question. Clinical variables such as chest pain type, ST depression and number of major vessels would improve prediction but answer a different question.

## Author

**Kate Nikitina**
