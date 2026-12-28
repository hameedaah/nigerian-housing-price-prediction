# Nigerian Housing Price Prediction

**Exploratory data analysis and regression on Nigerian property records**

This project explores 14,000 Nigerian property records to identify patterns in recorded housing prices and develop a predictive regression model based on location, property type and physical characteristics.

## Results

Four models were compared using three-fold group-aware cross-validation on training data, with model selection based on mean validation RMSE.

| Model | Mean CV RMSE (NGN) | Mean CV MAE (NGN) | Mean CV R² |
|---|---:|---:|---:|
| Linear Regression | **577,183** | 297,250 | **0.725** |
| Histogram Gradient Boosting | 608,612 | **289,806** | 0.694 |
| Random Forest | 624,748 | 367,282 | 0.678 |
| Dummy mean baseline | 1,100,874 | 786,628 | -0.001 |

Linear Regression was selected by validation RMSE. On 4,259 held-out records:

| Metric | Value |
|---|---:|
| RMSE | NGN 520,356.45 |
| MAE | NGN 299,056.38 |
| R² | 0.7498 |

Results are specific to the supplied dataset and evaluation protocol, not a claim of current real estate valuation accuracy.

## Methodology

1. Standardise column names and check missing values, repeated IDs and duplicate rows.
2. Split records by raw ID to avoid ID overlap between training and test data.
3. Explore training-set distributions, price differences by property type and state, and feature correlations.
4. Use a preprocessing pipeline with numerical imputation and one-hot encoding fitted within each training fold.
5. Compare the baseline and three regression models using the same group-aware folds.
6. Refit the selected model on the training set and evaluate on unmodified held-out prices.

Price is the target variable, and the raw property identifier is used only for grouping. Numerical and categorical transformations are fitted within each training fold, and prices remain in their original currency units.

## Technology stack

Python, Pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Jupyter.

## Reproduce the experiments

1. Place the original `housing_dataset.csv` file beside `Nigerian_Housing_Price_Prediction.ipynb`. Its redistribution terms have not been verified; obtain the dataset through an authorised source.
2. Create and activate a Python 3.12 virtual environment.
3. Install the dependencies (`requirements.txt`) and JupyterLab if not already installed:

```bash
python -m pip install -r requirements.txt
python -m pip install jupyterlab
jupyter lab
```

4. Open the notebook and use **Restart Kernel and Run All Cells**.

## Limitations

The dataset provides only a limited set of property characteristics and an uncertain time and sampling context. Duplicate or related properties could exist under different IDs. Errors on the held-out set do not guarantee future performance.
