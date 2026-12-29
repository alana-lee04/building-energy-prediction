# Where to Save Energy First: Forecasting with Smart Meter Data

**Forecasting hourly building energy use and finding upgrade priorities with a Databricks pipeline on 20.2 million smart-meter readings**

Team final project for ISTM 4217: Internet of Things, The George Washington University, Fall 2026.
Team: Stacey Chen, Tatenda Kagande, Alana Lee, Safi Marghub, and Nqobani Masayile.

Most building owners only see their energy use as a monthly bill, which shows how much was used but not when or why. Using hourly smart-meter data, this project asks two questions:

1. **How accurately can hourly energy use be forecast** for October–December 2016, and which features matter most?
2. **Which building types and meters should get efficiency upgrades first** to get the best return?

## Results at a glance

| | |
|---|---|
| Data | 20.2 million hourly readings from 1,449 buildings at 16 sites (ASHRAE Great Energy Predictor III, 2016) |
| Pipeline | Bronze, silver, and gold Delta tables in Databricks; 19.0 million validated readings, none lost in the joins |
| Best model | XGBoost, **RMSLE 0.896**, 15.9% lower than linear regression; average error cut from 246.5 to 184.0 kWh per hour |
| Top drivers | A building's own history (69.8% of SHAP importance) and weather (15.1%) |
| Upgrade priorities | Healthcare chilled water and public-services electricity first; up to 273.8 million kWh (about $28.6 million a year) in after-hours electricity savings, an upper bound |
| Anomalies | 3.66% of test hours flagged; about 70% pointed to bad meter data rather than waste |

![When energy is used: load index by weekday and hour](figures/load_index_heatmap.png)

## What we built

1. **Ingestion (bronze).** Loaded the three Kaggle files from a Unity Catalog volume into Spark with explicit schemas and FAILFAST mode, plus audit columns and an ingestion audit (no duplicate keys, no readings without a building).
2. **Cleaning and joining (silver).** Shifted weather from UTC to each site's local time, built a complete hourly weather grid and filled gaps, converted site 0's kBTU readings to kWh, and flagged meter outages (zero streaks) and known bad meters instead of deleting them. Joined readings to buildings with a broadcast join and to weather on site and hour.
3. **Exploratory analysis.** Compared daily, weekly, seasonal, and temperature patterns across meter types using a *load index* (each reading divided by that meter's own average), so a small office and a large campus plant sit on the same scale.
4. **Upgrade priorities (Q2).** Ranked building types and meters by a priority score combining energy intensity (kWh per square foot), after-hours use, and temperature sensitivity, then estimated after-hours savings against a peer benchmark.
5. **Forecasting (Q1).** Built 32 features (building history, building and meter, weather, and schedule), trained on January–September and tested on October–December. Compared four models in **MLflow**, scored all 4.9 million test readings with Spark, and explained the model with **SHAP**. Checked accuracy against **ASHRAE Guideline 14**.
6. **Anomaly detection.** Turned forecast errors into modified z-scores per meter, sorted flagged hours into four types (meter dropout, unexpected drop, after-hours excess, spike), and cross-checked with **Isolation Forest**.
7. **Dashboard.** A Databricks SQL dashboard built from the gold tables for a 15-minute weekly facility review.

## Forecast results

| Model | RMSLE | MAE (kWh) | R² (log) | Train time |
|---|---|---|---|---|
| Historical average | 1.076 | 255.1 | 0.691 | 0 s |
| Linear regression (Ridge) | 1.065 | 246.5 | 0.697 | 10.0 s |
| Random forest | 0.884 | 190.3 | 0.791 | 113.2 s |
| **XGBoost (selected)** | 0.896 | **184.0** | 0.786 | 23.8 s |

XGBoost was selected over random forest because it had lower error in kWh, trained about five times faster, and supports fast SHAP explanations.

![Model comparison](figures/model_comparison.png)

![SHAP feature importance](figures/shap_importance.png)

Electricity was the easiest meter to forecast: 46.5% of electricity meters meet ASHRAE Guideline 14, compared with only 4.3% to 11.5% of heating and cooling meters. Electricity forecasts are good enough for budgeting; heating and cooling forecasts are best used as rough ranges.

![Accuracy by meter](figures/accuracy_by_meter.png)

## Recommendations

- **Facility managers:** use the weekly anomaly list as a to-do list, fix after-hours schedules first, and send meter dropouts to the metering team.
- **Owners:** fund controls and scheduling first. Nine of the top ten confirmed upgrade targets need them rather than new equipment.
- **Finance teams:** budget electricity from the forecasts, and use ranges for heating and cooling.

## Repository contents

```
notebooks/
  energy_databricks_pipeline.ipynb   full Databricks notebook with outputs (ingestion to dashboard)
report/
  Final_Report.pdf                   full written report
  Presentation.pdf                   final presentation slides
figures/                             key charts used in this README
```

## How to run

The notebook runs in Databricks (final run on Spark 4.2.0).

1. Download `train.csv`, `building_metadata.csv`, and `weather_train.csv` from the [ASHRAE Great Energy Predictor III](https://www.kaggle.com/competitions/ashrae-energy-prediction) competition on Kaggle. The data is not included here.
2. Upload them to a Unity Catalog volume named `iot`.
3. Import the notebook and choose **Run all**. It writes 17 Delta tables, logs all models to MLflow, exports CSV tables and charts, and builds the dashboard.

## Limitations

- One year of data (2016), so the model never saw a full winter during training.
- Most buildings are anonymized university campus facilities.
- Dollar savings use a flat 2016 U.S. average commercial electricity price ($0.1043 per kWh) and leave out upgrade costs.

## Tools

Databricks, PySpark, Spark SQL, Delta Lake, Unity Catalog, MLflow, XGBoost, scikit-learn, SHAP, pandas, matplotlib, Databricks SQL dashboards.

## Data source

ASHRAE. (2019). *ASHRAE – Great Energy Predictor III* [Data set]. Kaggle. https://www.kaggle.com/competitions/ashrae-energy-prediction
