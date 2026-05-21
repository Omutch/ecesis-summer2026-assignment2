# Ecesis Investments Summer 2026 Assignment 2

## Assignment
Bus-level Load Prediction Pipeline

## Overview
This project was completed for the Ecesis Investments 2026 Summer Power Systems Modeling Internship recruiting process.

The goal of the assignment was to build an end-to-end forecasting pipeline that predicts hourly bus-level load for two tasks:

- Next-day forecast
- Next-month forecast

The final approach forecasts load at the zone level, then distributes zone-level forecasts to buses using historical bus-level zone shares.

## Data
The provided data included hourly bus-level load files and hourly zone-level load files for 2022 through 2025.

The bus-level files were very large, so they were used primarily to calculate historical bus shares. The zone-level files were used directly for forecasting, model training, and evaluation.

## Method Summary
The pipeline includes:

- Data inspection and validation
- Date and time feature creation
- Train/test split using 2022-2024 for training and 2025 for testing
- Historical bus share calculation using training data only
- Baseline forecasting models
- Random Forest machine learning models
- Zone-level evaluation
- Bus-level forecast output generation
- File size checks and sample forecast outputs for GitHub submission

## Models
Two baseline methods were tested:

- Next-day baseline: same zone, same hour-ending, previous week
- Next-month baseline: same zone, same date and hour-ending, previous year

Two Random Forest models were also trained:

- Next-day Random Forest zone model
- Next-month Random Forest zone model

The Random Forest zone forecasts were then converted to bus-level forecasts using filtered historical bus shares.

## Results
Zone-level model comparison:

| Task | Model | WMAPE |
|---|---|---|
| Next-day | Previous-week baseline | 10.50% |
| Next-day | Random Forest | 10.29% |
| Next-month | Previous-year baseline | 11.74% |
| Next-month | Random Forest | 11.22% |

The Random Forest models improved performance for both forecasting tasks.

## Final Forecast Output
The final full machine learning forecast files were generated locally by the notebook and saved by zone.

The required forecast schema is:

- `model_name`
- `forecast_created_at`
- `target_date`
- `he`
- `bus_id`
- `zone_id`
- `predict_pd`

Because some full forecast parquet files exceed normal GitHub file size limits, the GitHub submission includes:

- forecast file summaries
- model comparison metrics
- sample forecast CSVs
- file size check
- the notebook code needed to regenerate the full forecast files locally

## Files Included

### Notebook
- `notebooks/assignment2_load_prediction_pipeline.ipynb`

### Report
- `report/assignment2_summary_report.pdf`

### Output Summaries
- `output/zone_model_comparison_metrics.csv`
- `output/zone_level_metrics_summary.csv`
- `output/next_day_ml_bus_forecast_file_summary.csv`
- `output/next_month_ml_bus_forecast_file_summary.csv`
- `output/final_ml_forecast_file_size_check.csv`

### Sample Forecast Outputs
- `output/sample_forecast_outputs/sample_next_day_ml_bus_forecast.csv`
- `output/sample_forecast_outputs/sample_next_month_ml_bus_forecast.csv`

## Tools Used
- Python
- Jupyter Notebook
- pandas
- NumPy
- pyarrow
- scikit-learn
- Random Forest Regressor