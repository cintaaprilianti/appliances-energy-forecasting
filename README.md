# Appliances Energy Forecasting: Linear Regularized Models vs CatBoost

Code for the article "Linear Regularized Models and CatBoost for 10-Minute Appliance Energy Forecasting".

Compares OLS, Elastic Net, L0L2 (L0Learn), and CatBoost for forecasting household appliance energy use 10 minutes ahead, on the UCI Appliances Energy Prediction dataset (id 374), using a chronological 80/20 split and a block bootstrap for model comparison.

## Contents
- `notebooks/` : analysis notebook (`Eksperimen_Appliances_Linear_vs_CatBoost`)
- `results/`   : exported CSV files (predictions, coefficients, metrics, bootstrap results)
- `figures/`   : figures used in the article
- `requirements.txt`

## Data
Download the dataset from https://archive.ics.uci.edu/dataset/374/appliancesenergyprediction and place `energydata_complete.csv` in `data/` (not included in this repository).

## Environment
- Python 3.10 for L0Learn; numpy must be below version 2 (a newer numpy caused a segmentation fault in our setup).
- Install: `pip install -r requirements.txt`

## Reproducing the results
1. Open `notebooks/Eksperimen_Appliances_Linear_vs_CatBoost.ipynb` and run all cells top to bottom.
2. Random seed 42 is set for NumPy, Python's `random`, ElasticNetCV, CatBoost, the bootstrap, and the random split. L0Learn has no explicit seed.

## Citation
See `CITATION.cff`.

## License
MIT (see `LICENSE`).
