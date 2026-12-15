# Crime Incident Rate Forecasting

A data-analysis and machine-learning project exploring crime incidents over time and forecasting monthly incident counts. The notebook also examines temporal and neighborhood patterns to support data-informed public-safety planning.

## Project workflow

- Explore and clean crime incident data.
- Analyze temporal and geographic patterns and test selected hypotheses.
- Engineer monthly time-series features, including lagged counts and rolling averages.
- Train and compare regression models, using time-aware validation and metrics such as MAE, RMSE, and R².

## Notebook

[`crime-incident-rate-forecasting.ipynb`](crime-incident-rate-forecasting.ipynb) contains the analysis and modeling workflow.

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AmarSwarnkar/crime-incident-rate-forecasting/blob/main/crime-incident-rate-forecasting.ipynb)

## Dataset

The notebook downloads its training and test datasets from Google Drive. An internet connection is required. The notebook uses crime attributes such as incident type, location/neighborhood, and date/time.

## Run the project

### Google Colab

Open the notebook using the Colab badge above and choose **Runtime → Run all**. Some analysis and model-training cells are memory-intensive; a runtime with sufficient memory is recommended.

### Locally

```bash
git clone https://github.com/AmarSwarnkar/crime-incident-rate-forecasting.git
cd crime-incident-rate-forecasting
python -m pip install pandas numpy matplotlib seaborn plotly scipy scikit-learn gdown openpyxl xgboost lightgbm imbalanced-learn nltk contractions shap
jupyter notebook crime-incident-rate-forecasting.ipynb
```

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, SciPy, scikit-learn, XGBoost, LightGBM, and Google Colab.

## Author

[Amar Swarnkar](https://github.com/AmarSwarnkar)
