# Appliances Energy Forecasting: Linear Regularized Models vs CatBoost

Code for the article "Linear Regularized Models and CatBoost for 10-Minute Appliance Energy Forecasting".

Compares OLS, Elastic Net, L0L2 (L0Learn), and CatBoost for forecasting household appliance energy use 10 minutes ahead, on the UCI Appliances Energy Prediction dataset (id 374), using a chronological 80/20 split and a block bootstrap for model comparison.

## Contents
- `Eksperimen_Appliances_Linear_v2.ipynb` : analysis notebook (run on Google Colab)
- `results/` : CSV files exported by the notebook (metrics, coefficients, predictions, bootstrap results, CatBoost tuning)
- `requirements.txt` : Python packages

## Data
The notebook downloads the dataset automatically from the UCI repository using `ucimlrepo` (id 374). If you prefer a local copy, place `energydata_complete.csv` next to the notebook. The original source is https://archive.ics.uci.edu/dataset/374/appliancesenergyprediction

## Reproducing the results
1. Open `Eksperimen_Appliances_Linear_v2.ipynb` in Google Colab (or run it locally with Jupyter).
2. Run all cells from top to bottom. The L0L2 section needs a separate Python 3.10 environment, which the notebook creates automatically on Colab.
3. Random seed 42 is set for NumPy, Python's `random`, ElasticNetCV, CatBoost, the bootstrap, and the random split. L0Learn has no explicit seed.
4. The exported CSV files appear in the `outputs/` folder on Colab. The files in `results/` in this repository are copies of those outputs.

## Environment
- Python 3.10 for L0Learn, with numpy below version 2 (a newer numpy caused a segmentation fault in our setup).
- Other packages: see `requirements.txt`.

## Citation
See `CITATION.cff`.

## License
MIT (see `LICENSE`).
