# Retail Wireless Data Science Lab

**Himanshu Jadaun · Applied Data Science and Machine Learning · Real public data**

A progressive portfolio of empirical studies: define a product question, audit the observations, compare justified methods, quantify uncertainty and explain the decision the evidence supports. Each project includes runnable Python, an executed notebook, saved evaluation results, reproducible scientific figures and a detailed builder's guide.

**Project 05 · Response is not uplift.** On 210,123 held-out Criteo benchmark rows at a hypothetical 20% capacity, uplift beat expected random allocation but did not establish an advantage over response ranking: paired difference −0.16 visit contrast per 1,000 eligible users (conditional 95% interval −1.36 to 1.37). Estimator sensitivity materially changes the random-comparison magnitude. [Study and Mac instructions](projects/05_uplift_policy/README.md) · [Findings](projects/05_uplift_policy/RESULTS_REPORT.md) · [Executed notebook](projects/05_uplift_policy/analysis.ipynb) · [Builder's guide](projects/05_uplift_policy/BUILDERS_GUIDE.md). These advertising benchmark contrasts are not original campaign effects or telecom retention outcomes.

**Project 04 · Forecast interval reliability.** At four weeks, rolling and adaptive calibration both covered 42 of 54 evaluation weeks. The adaptive intervals averaged 602 more reports in width. [Study and run instructions](projects/04_interval_reliability/README.md) · [Findings](projects/04_interval_reliability/RESULTS_REPORT.md) · [Executed notebook](projects/04_interval_reliability/analysis.ipynb)

[Projects](#projects) · [Run Project 1](#run-project-1) · [Roadmap](docs/ROADMAP.md) · [Scientific standard](docs/SCIENTIFIC_STANDARD.md) · [Sources](sources/CATALOG.md)

## Projects

| Project | Question and technique | Status |
|---|---|---|
| [01 · Churn risk](projects/01_churn_risk/README.md) | Can we trust churn-risk probabilities? Nested group-aware tuning and calibration; ranking, probability error and capacity analysis. | Built and evaluated · October 26, 2026 |
| [02 · Complaint-volume forecasting](projects/02_complaint_forecasting/README.md) | Can ML improve weekly complaint forecasts? Direct multi-horizon count forecasting, rolling-origin residual intervals, temporal evaluation and block-bootstrap uncertainty. | Built and evaluated · November 2, 2026 |
| [03 · Network profiles](projects/03_network_profiles/README.md) | Do observed county network profiles survive resampling, weighting changes and a later quarter? Unsupervised clustering, conditional bootstrap stability and frozen temporal transfer. | Built and evaluated · November 9, 2026 |
| [03 · Geographic network profiles](https://github.com/Himalytics/wireless-data-science/pull/2) | Network-experience profiles, stability and geographic replication. | Evaluated November 9 · separate review pending; not merged |
| [04 · Forecast interval reliability](projects/04_interval_reliability/README.md) | Rolling/adaptive calibration, coverage, width and horizon sensitivity. | Built and evaluated November 16 · main |
| [05 · Campaign uplift policy](projects/05_uplift_policy/README.md) | Grouped model selection, held-out IPW/DR evaluation and profile-cluster uncertainty. | Built and evaluated November 23 |

The [twelve-project roadmap](docs/ROADMAP.md) progresses through forecasting, geographic analysis, uplift, experimentation, customer value, recommendation and NLP. Planned work is not presented as an evaluated result.

## Project 3: measured findings

Observed Ookla mobile tiles identify two profiles among **51 eligible Colorado counties**. Conditional tile-bootstrap membership is below 80% for **12 counties**, and equal-tile weighting changes **7 assignments**. The frozen model retains **36/43** next-quarter labels, but only **6/12** in the smaller profile. These descriptive profiles support further measurement, with uncertainty flags; they do not establish subscriber coverage or carrier quality. Data: Ookla **CC BY-NC-SA 4.0**, Census public-domain 2024 context.

[Run Project 3](projects/03_network_profiles/README.md#run-on-a-mac-or-linux) · [Executed notebook](projects/03_network_profiles/analysis.ipynb) · [Findings](projects/03_network_profiles/RESULTS_REPORT.md) · [Builder's guide](projects/03_network_profiles/BUILDERS_GUIDE.md)

## Project 2: measured findings

On **1,259,229 public FCC wireless phone reports across 460 weeks**, the recent four-week mean beat the development-selected Poisson boosting challenger in the final 52-week evaluation: MAE **783.6 versus 1,062.5 complaints/week**. Nominal 80% intervals covered only **69.2% versus 55.8%** of outcomes. The approximate conditional block-bootstrap interval for the error difference crosses zero; the study does not establish universal model superiority. Source revisions, unusual low-reporting weeks and missing subscriber denominators limit interpretation.

[Run Project 2](projects/02_complaint_forecasting/README.md#run-on-a-mac-or-linux) · [Executed notebook](projects/02_complaint_forecasting/analysis.ipynb) · [Findings](projects/02_complaint_forecasting/RESULTS_REPORT.md) · [Builder's guide](projects/02_complaint_forecasting/BUILDERS_GUIDE.md)

## Project 1: measured findings

All primary results use **639 held-out records, including 103 churn labels**, from the observed UCI Iranian Churn dataset. Model choice used development-only out-of-fold Brier score. Identical conservative predictor profiles remain grouped across every evaluation boundary.

| Model | Average precision ↑ | Brier error ↓ | ROC-AUC ↑ |
|---|---:|---:|---:|
| Constant development prior | 0.161 | 0.1352 | 0.500 |
| Logistic regression · 11 predictors | 0.772 | 0.0727 | 0.931 |
| Gradient boosting · 11 predictors | **0.930** | **0.0372** | **0.982** |

The selected model's top 64 predictions contained 63 of the 103 churn labels. Sigmoid calibration slightly worsened Brier error relative to its matched raw ensemble: 0.0361 to 0.0372. Both findings are retained.

![Held-out average precision with conditional profile-bootstrap intervals](projects/01_churn_risk/figures/02_average_precision.png)

This historical Iranian source-sample result is not a chronological backtest, a current U.S. carrier estimate or a measured retention effect. Read the [complete findings and limitations](projects/01_churn_risk/RESULTS_REPORT.md), [dataset card](projects/01_churn_risk/DATA_CARD.md) and [model card](projects/01_churn_risk/MODEL_CARD.md).

## Run Project 1

Use Python **3.12** on macOS or Linux. From a terminal:

```bash
git clone https://github.com/Himalytics/wireless-data-science.git
cd wireless-data-science/projects/01_churn_risk
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python run_study.py
python -m unittest discover -s tests -v
python build_figures.py
```

The study downloads and verifies the publisher input automatically. No API keys or paid services are required. The recorded full study ran on Linux/Python 3.12.14; the [integrity workflow](https://github.com/Himalytics/wireless-data-science/actions/workflows/scientific-integrity.yml) checks the project on Linux and macOS. Runtime and installation speed vary by machine.

For the explanatory notebook:

```bash
python -m pip install -r requirements-notebook.txt
python execute_notebook.py
```

The [executed notebook](projects/01_churn_risk/analysis.ipynb) is also viewable on GitHub. Start with the [two-hour builder's walkthrough](projects/01_churn_risk/BUILDERS_GUIDE.md) to understand and defend the study.

## Repository structure

| Directory | Contents |
|---|---|
| `projects/` | Self-contained studies: code, requirements, notebooks, tests, reports, cards, predictions and scientific figures |
| `docs/` | Project standard, scientific release criteria, roadmap and current series state |
| `sources/` | Public dataset catalogue with appropriate uses and limits |
| `templates/` | Reusable experiment, model-card, findings and builder-guide structures |
| `.github/workflows/` | Automated scientific integrity checks |

## Scientific principles

- Use observed public data, with source attribution, licence and reproducible input identity.
- Keep fitting, preprocessing, tuning and calibration within their proper training boundaries.
- Compare against useful baselines and report uncertainty, sensitivity and supported error analysis.
- Separate ranking quality, probability quality and causal business impact.
- Preserve negative findings and state what additional evidence a decision requires.

These are independent personal studies. They use no employer data, internal systems or proprietary designs. See the [project standard](docs/PROJECT_STANDARD.md) and [scientific standard](docs/SCIENTIFIC_STANDARD.md) for the complete requirements. Dataset-specific licences and attribution appear in each study's data card.
