# Heart Disease Prediction from Exercise Heart Rate

**Can peak heart rate during an exercise test flag heart disease? Evidence from 303 Cleveland Clinic patients**

![R](https://img.shields.io/badge/R-4.4-276DC3?logo=r&logoColor=white)
![tidyverse](https://img.shields.io/badge/tidyverse-2.0-1A162D)
![ggplot2](https://img.shields.io/badge/ggplot2-3.5-1f77b4)
![Jupyter](https://img.shields.io/badge/Jupyter-IRkernel-F37626?logo=jupyter&logoColor=white)

An exercise stress test records the highest heart rate a patient reaches. This project asks whether that single number separates patients with and without heart disease, and whether it still matters once age and sex are taken into account.

📓 **[Analysis notebook](notebooks/heart_disease_analysis.ipynb)** · 🌐 **[Notebook with all outputs (HTML)](reports/heart_disease_analysis.html)**

---

## Key findings

| Question | Answer |
|---|---|
| **Do patients with heart disease reach lower peak heart rates?** | Yes. Mean peak heart rate is **139 bpm** with disease vs **158 bpm** without, a gap of 19 bpm (95% CI [14.3, 23.9], Welch *t* = 7.86, *p* < 0.001). |
| **Does heart rate still predict disease after adjusting for age and sex?** | Yes. Each additional **10 bpm** of peak heart rate is associated with **33% lower odds** of heart disease (OR 0.67, *p* < 0.001). |
| **What else matters?** | Male patients have about **4.4×** the odds of disease of female patients (*p* < 0.001). Age adds little once heart rate is in the model (*p* = 0.052). |
| **How well does the model classify?** | Peak heart rate + age + sex reaches an **AUC of 0.79**, up from 0.75 with heart rate alone. |

<p align="center">
  <img src="figures/max_hr_by_disease.png" width="48%" alt="Maximum heart rate by heart disease status">
  <img src="figures/predicted_probability.png" width="48%" alt="Predicted probability of heart disease vs maximum heart rate">
</p>

## Data

[Cleveland Heart Disease dataset](https://archive.ics.uci.edu/dataset/45/heart+disease) (UCI Machine Learning Repository), included in [`data/Cleveland_hd.csv`](data/Cleveland_hd.csv).

| | Count |
|---|---|
| Patients | 303 |
| With heart disease | 139 (45.9%) |
| Without heart disease | 164 (54.1%) |
| Missing values | None |

Main variables: `thalach` (maximum heart rate achieved), `age`, `sex`, plus resting blood pressure and cholesterol for the correlation analysis.

## Methods

- **Exploratory analysis:** distributions of peak heart rate, heart rate vs age and sex, correlation heatmap of numeric indicators
- **Hypothesis test:** Welch two-sample *t*-test of peak heart rate by disease status
- **Logistic regression:** an unadjusted model (heart rate only) and an adjusted model (heart rate + age + sex), compared by AIC (364.9 → 340.9) and AUC (0.75 → 0.79)
- **Evaluation:** ROC curve and AUC; predicted-probability curve across the heart-rate range

## Selected results

**Adjusted logistic regression** (disease ~ peak heart rate + age + sex)

| Term | Coefficient | Odds ratio | *p* |
|---|---|---|---|
| Peak heart rate (per bpm) | −0.041 | 0.960 | <0.001 |
| Age (per year) | 0.032 | 1.032 | 0.052 |
| Male sex | 1.492 | 4.45 | <0.001 |

<p align="center">
  <img src="figures/roc_curve.png" width="48%" alt="ROC curve, AUC 0.79">
  <img src="figures/max_hr_by_sex_and_disease.png" width="48%" alt="Maximum heart rate by sex and disease status">
</p>

## Repository structure

```
.
├── notebooks/
│   └── heart_disease_analysis.ipynb   # EDA, t-test, logistic regression, ROC
├── reports/
│   └── heart_disease_analysis.html    # executed notebook with all outputs
├── figures/                           # key figures exported from the notebook
├── data/
│   └── Cleveland_hd.csv               # 303 patients, 14 variables
├── LICENSE
└── README.md
```

## Reproducing the analysis

The notebook uses the R kernel for Jupyter ([IRkernel](https://irkernel.github.io/)).

```r
install.packages(c("tidyverse", "ggcorrplot", "pROC", "caret", "IRkernel"))
IRkernel::installspec()
```

Then open `notebooks/heart_disease_analysis.ipynb` and run all cells. The data is read from `../data/Cleveland_hd.csv`.

## Limitations

- The AUC is measured on the same 303 patients used to fit the model, so it is likely optimistic; a held-out split or cross-validation would give a fairer estimate.
- Observational data: lower peak heart rate is associated with disease, not shown to cause it.
- A small sample from a single clinic in the 1980s; results may not transfer to other populations.

## Author

**Kate Nikitina**

## License

Code is released under the [MIT License](LICENSE). The Cleveland dataset is provided by the UCI Machine Learning Repository under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (Janosi, Steinbrunn, Pfisterer & Detrano, 1988).
