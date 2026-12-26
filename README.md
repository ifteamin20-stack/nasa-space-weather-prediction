# Forecasting IMF Bz 30 Minutes Ahead Using NASA OMNI Data

A time-series machine learning project using NASA OMNI 5-minute solar-wind data to predict the interplanetary magnetic field (IMF) **Bz component 30 minutes ahead**.

> **Scientific scope:** The target variable in this project is IMF Bz. This is not a direct prediction of a geomagnetic index (such as Kp or Dst), and it is not an operational space-weather warning system.

## Project overview

This project explores whether recent solar-wind and magnetic-field measurements can help predict the future IMF Bz value.

- **Data source:** NASA OMNIWeb, High Resolution OMNI data (5-minute resolution)
- **Study period:** 1 January 2020 – 31 December 2024
- **Raw observations:** 526,176
- **Forecast horizon:** 30 minutes
- **Target:** IMF Bz (nT)
- **Problem type:** Supervised time-series regression

NASA data portal: https://omniweb.gsfc.nasa.gov/form/omni_min.html

## Methods

The notebook includes:

1. Data loading and validation
2. Missing-value and OMNI sentinel-code handling
3. Timestamp construction and data-quality assessment
4. Exploratory data analysis and correlation analysis
5. Lag-feature engineering
6. Chronological training/testing split with a 30-minute purge gap
7. Training and comparison of five regression models
8. Comparison against a persistence baseline
9. Prediction plots, residual analysis, and feature importance
10. Export of model metrics, predictions, and cleaned data

## Models evaluated

- Linear Regression
- Lasso Regression
- Ridge Regression
- Decision Tree Regressor
- Random Forest Regressor
- Persistence baseline (benchmark)

## Results

The following values are from the notebook's saved test-set results. RMSE and MAE are measured in nT.

| Model | MAE (nT) | RMSE (nT) | R² |
|---|---:|---:|---:|
| Random Forest | 1.8528 | 2.8010 | 0.6023 |
| Linear Regression | 1.8623 | 2.8026 | 0.6019 |
| Ridge Regression | 1.8623 | 2.8026 | 0.6019 |
| Lasso Regression | 1.8625 | 2.8030 | 0.6018 |
| Persistence baseline | 1.8720 | 2.9961 | 0.5450 |
| Decision Tree | 1.9557 | 3.0572 | 0.5263 |

Random Forest achieved the lowest RMSE among the tested machine-learning models. Its RMSE was lower than the persistence baseline on this test split. The improvement is modest, so further validation and model development are needed before drawing strong conclusions.

## Repository contents

```text
nasa-space-weather-prediction/
├── README.md
├── nasa_space_weather_prediction.ipynb
├── requirements.txt
└── .gitignore
```

## How to run the notebook

### 1. Download the NASA OMNI data

Visit the NASA OMNIWeb high-resolution data portal:

https://omniweb.gsfc.nasa.gov/form/omni_min.html

Download the 5-minute OMNI data file used for the 2020–2024 study period. The notebook searches for a file matching `omni_5min_*.lst*` in the notebook's current folder or its parent folders. If available, keep the matching `.fmt` format file in the same folder too.

**The raw data files are not included in this repository.** Download them from NASA and place the `.lst` file beside the notebook before running it.

### 2. Install dependencies

Use Python 3.10 or newer. In a terminal, run:

```bash
python -m pip install -r requirements.txt
```

### 3. Open the notebook

```bash
jupyter notebook nasa_space_weather_prediction.ipynb
```

Run the notebook cells from top to bottom.

## Outputs

When the final cells run, the notebook creates an `omni_analysis_outputs/` folder containing:

- Cleaned primary OMNI data
- Model performance metrics
- Random Forest feature importance
- Test-set predictions

These generated files are excluded from Git by default. You can regenerate them by running the notebook.

## Limitations and future work

- Evaluate performance across additional chronological splits or walk-forward validation.
- Tune hyperparameters using time-series-aware validation.
- Investigate performance during strong solar-wind and geomagnetic conditions.
- Compare additional models and forecasting approaches.
- Consider predicting geomagnetic indices such as Kp or Dst as a separate, clearly defined research task.
- Assess uncertainty and robustness before considering any operational application.

## Tools

Python, Jupyter Notebook, pandas, NumPy, Matplotlib, Seaborn, and scikit-learn.

## Author

Iftekharul Amin  
MSc Data Science student | Data Science and AI research interests

- GitHub: https://github.com/ifteamin20-stack
- LinkedIn: https://www.linkedin.com/in/iftekharul-amin-642911b2/

## Data acknowledgement

The solar-wind and magnetic-field data used in this project are provided through NASA OMNIWeb. Please consult NASA's data portal and applicable data-use guidance when reusing the data.
