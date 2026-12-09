# Game Sales Prediction AI (Iteration 1)

A data cleaning, exploration and baseline modelling project that looks at video game sales and tests how well a Random Forest can predict global sales. This is the first iteration: the focus is on preparing the data and understanding what drives sales, and the baseline model leaves clear room for improvement.

## Datasets

| Dataset | Description |
|---|---|
| Main sales dataset | 16,598 games, cleaned to 16,327 |
| Reviews dataset | 5,000 games with critic and user scores |
| Platform dataset | 18 platforms with release years |

*Add the source link for each dataset here (for example the Kaggle page), so others can find them.*

## Data cleaning

- Removed 271 rows with a missing release year
- Filled 58 missing publisher values with `"Unknown"`
- Removed duplicate entries
- Engineered a **platform lifespan** feature
- Merged the three datasets into `all_data_merged.csv`

## Visualisations

1. `platform_sales.png` - top 10 platforms by total sales
2. `genre_sales.png` - average sales by genre
3. `yearly_trends.png` - global sales trends over time

## Baseline model

| Item | Value |
|---|---|
| Algorithm | Random Forest Regressor |
| R² | -0.0382 |
| RMSE | 2.7359 |

**Interpretation:** a negative R² means the model predicts slightly worse than always guessing the average sales figure. The baseline did not find a useful pattern in the features used, so the model is not yet fit for prediction.

## Issues and lessons

- Missing release years meant dropping rows, which shrinks the dataset
- Missing publishers were filled with `"Unknown"`, which may hide useful information
- Initial model performance was poor and needs feature engineering

## Planned improvements

- Predict the log of global sales, since sales are heavily skewed towards a few big hits
- Add the critic and user review scores to the model features
- Use cross-validation and compare against a simple baseline and other models

## Files

- `vgsales_cleaned.csv`, `reviews_cleaned.csv`, `platforms_cleaned.csv`, `all_data_merged.csv` - cleaned data
- `platform_sales.png`, `genre_sales.png`, `yearly_trends.png` - charts

## Tech stack

Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Jupyter Notebook

## Author

Jorah Adewuyi - BSc Computing with AI and Machine Learning, TU Dublin
