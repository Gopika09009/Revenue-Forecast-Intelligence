# Revenue Forecast Intelligence

**Internship Task 3 — Predictive Analytics Using Historical Data**

An end-to-end Python forecasting project that extends the Sales & Revenue Analysis Dashboard (Task 1). The objective is to estimate weekly net retail revenue, evaluate competing methods on unseen historical observations and present a 12-week forecast for planning.

![Revenue forecasting dashboard](Revenue_Forecast_Dashboard.png)

## Quick access

- [Complete reproducible project ZIP](Revenue-Forecast-Intelligence.zip) — extract to preserve all source files and folders.
- [Interactive dashboard HTML](Revenue_Forecast_Dashboard.html) — download and open in a browser.
- [Raw historical data](historical_sales_raw.csv) · [Cleaned data](historical_sales_cleaned.csv) · [Weekly history](weekly_revenue_history.csv)
- [Future 12-week forecast](future_12_week_forecast.csv) · [Model evaluation](model_evaluation.csv) · [Holdout predictions](holdout_predictions.csv)
- [Analysis notebook](Revenue_Forecast_Analysis.ipynb) — run from the extracted project directory.

## Dataset and cleaning

The source is the simulated retail order dataset from Task 1 (not real company data). Dates cover January 2024 through December 2025. The raw data includes duplicated identifiers, invalid orders, inconsistent text and missing discounts.

| Quality metric | Result |
|---|---:|
| Raw order rows | 20,135 |
| Duplicate order IDs removed | 120 |
| Invalid rows rejected | 15 |
| Valid cleaned orders | 20,000 |
| Missing discounts filled with zero | 100 |
| Remaining null cells | 0 |
| Complete weekly observations | 104 |
| Orders excluded from incomplete final week | 113 |

Cleaning strips whitespace, normalizes selected categories, validates numeric values and dates, removes duplicate order IDs, quarantines invalid records and calculates net revenue = quantity × unit price − discount. Zero discounts for missing values are an explicit assumption. Revenue across the 104 complete Monday–Sunday weeks is ₹35.28 crore.

## Forecasting methodology

- Target: weekly net revenue in INR. No future transaction features are used.
- Models: 12-week historical mean, 52-week seasonal naive, calendar Ridge regression (time trend and annual Fourier terms).
- Validation: three expanding-origin folds beginning after weeks 56, 68 and 80; each forecasts 12 weeks. Choose lowest pooled validation MAE.
- Holdout: final 12 complete weeks, trained on the first 92 weeks. Holdout was not used to select the model.
- Refit the selected method using all 104 complete weeks and project the following 12 weeks.

| Model | Validation MAE | Holdout MAE | Holdout MAPE |
|---|---:|---:|---:|
| Recent 12-week mean (selected) | ₹3.62 L | ₹10.25 L | 19.59% |
| Ridge calendar regression | ₹4.14 L | ₹7.75 L | 14.68% |
| Seasonal naive | ₹8.23 L | ₹12.12 L | 24.42% |

The simple time-series mean wins pre-holdout selection, although Ridge does better on the final holdout. This difference indicates sensitivity to the changing revenue pattern; avoid claiming that either method is universally better.

## Forecast findings

- Forecast period: **29 December 2025 – 22 March 2026** (a historical-origin demonstration, not a forecast from today's date).
- Forecast total: **₹5.72 crore**, approximately ₹47.68 lakh per week.
- Selected-model holdout RMSE: **₹12.61 lakh**; WAPE: **21.50%**.
- Because the selected mean model yields a flat forecast, it implicitly assumes the recent average continues and does not predict growth.
- Error band is based on the 90th percentile absolute holdout error; it is illustrative, not a calibrated prediction interval.
- The dataset is simulated, and no actual observed revenue for the forecast period is provided.

## How to run (extract the ZIP first)

1. Extract the project ZIP, retaining the directory structure.
2. Run `python -m pip install -r requirements.txt`.
3. Run `python forecast.py` to clean data, fit models and write metrics and forecasts.
4. Run `python render_dashboard.py` to refresh the dashboard PNG.
5. Run `python build_html.py` to refresh the self-contained interactive dashboard. Open the resulting HTML file in a browser; no server or external dependencies are needed.
6. Alternatively open the IPython notebook in Jupyter or VS Code and run its cells from the project folder.

## Complete ZIP contents

- `data/` — raw, cleaned and rejected orders plus weekly historical dataset.
- `outputs/` — evaluation, predictions, 12-week forecast, metrics, and visual dashboard.
- `models/` — fitted forecast artifact with history and selected model information.
- `forecast.py` — reproducible cleaning and model evaluation.
- `render_dashboard.py`, `build_html.py` — visual reporting.
- `Revenue_Forecast_Dashboard.html` — interactive report with embedded data.
- `Revenue_Forecast_Analysis.ipynb` — notebook walkthrough.

## Tools

Python, Pandas, NumPy, scikit-learn, Matplotlib, Joblib, HTML, CSS and JavaScript.

## Business application

Use the forecast as a historical exercise for weekly sales targets, staffing and inventory planning. In a real deployment, collect newer observations, validate promotional and seasonal effects, compare additional models on rolling future test windows and regularly monitor forecast errors.
