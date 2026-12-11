# Restaurant Turnover Prediction with Linear Regression

Developed for an AI/ML hackathon in the Post Graduate Program in Artificial Intelligence and Machine Learning (PGP-AIML). The project predicts annual restaurant turnover from restaurant characteristics, customer ratings, social media popularity, and service offerings.

## Approach

- Split the labeled data into 80% training and 20% validation using a fixed random seed.
- Derived restaurant age from opening dates and learned numeric imputation and category encodings from the training split. Added service availability indicators for missing ratings that represent services the restaurant does not offer.
- Compared three linear regression models using Hygiene Rating alone, selected features, and all prepared features.
- Inspected the largest validation errors and checked for patterns by city and restaurant type.

## Validation results

RMSE and MAE are shown in millions of turnover units. MAPE is shown as a percentage.

| Model | RMSE | MAE | MAPE |
| --- | ---: | ---: | ---: |
| Hygiene Rating only | 20.78 | 11.40 | 52.80% |
| Selected features | 20.11 | 11.06 | 51.11% |
| All prepared features | **19.26** | **9.91** | **44.98%** |

The all-feature model had the lowest validation RMSE, about 7.3% below the Hygiene Rating model. It generated turnover predictions for 500 restaurants in the unlabeled test dataset.

## Notebooks

| Notebook | Contents |
| --- | --- |
| [Data exploration](notebooks/restaurant_turnover.ipynb) | Data inspection, exploratory plots, and feature preparation |
| [Modeling and evaluation](models/restaurant_turnover_models.ipynb) | Model fitting, training and validation metrics, error analysis, and test predictions |

## Run locally

1. Install dependencies with `python -m pip install -r requirements.txt`.
2. Put the original hackathon training and test CSVs in `data/raw/`, keeping their filenames as supplied. To run the exploration notebook, also add the data dictionary and sample submission CSV. The repository's ignore rules exclude these datasets from local Git commits.
3. Open the modeling notebook in Jupyter and run all cells. It reads the raw CSVs directly and writes the predictions to `reports/test_predictions.csv`.
