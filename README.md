# Predicting player churn from Steam reviews

Predicts whether reviewers of four Rockstar games (GTA IV, GTA V Legacy, GTA V Enhanced, RDR2) stop playing within 30 days of their review, using Steam review data, RoBERTa sentiment and XGBoost.

Live write up: see the Vercel deployment linked in the repo description.

## Notebooks
1. `notebooks/data_collector.ipynb`: collects about 10k reviews per game from the Steam reviews API
2. `notebooks/sentiment_scoring.ipynb`: scores English reviews with `siebert/sentiment-roberta-large-english`
3. `notebooks/churn_classification.ipynb`: builds the churn label, features, time based split, logistic regression baseline and XGBoost

## Results
| Model | ROC AUC | PR AUC |
|---|---|---|
| Logistic regression | 0.638 | 0.758 |
| XGBoost | 0.619 | 0.752 |
