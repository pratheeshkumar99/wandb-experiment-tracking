# Experiment Tracking with W&B

**Lab picked:** W&B Experiment Tracking

## What I changed

- Swapped dataset from UCI Dermatology to sklearn's Wine dataset
- Trained an XGBoost model on it and logged the metrics
- Added 5 additional metrics logged to W&B: Accuracy, F1 (macro), F1 (weighted), Precision (macro), Recall (macro)

## Setup

```bash
pip install wandb xgboost scikit-learn numpy
```

## Run

1. Open `Lab1.ipynb`
2. Run cell 1 to import dependencies
3. Run cell 2 and paste your W&B API key when prompted (get it from wandb.ai)
4. Run cell 3 – training starts and metrics are logged automatically
5. View results at https://wandb.ai → Projects → `Lab5-Assignment`
