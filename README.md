# Fraud Detection Alert: Can We Beat the Original Rule?

Can a machine learning model catch more fraud than an existing alert, without raising too many false alarms? We analyzed 6,362,620 transactions to find out.

[Open the notebook](https://github.com/paolazgold/hackaton/blob/main/Hackaton_Paola_Goldkorn.ipynb) | [Open it in Google Colab](https://colab.research.google.com/github/paolazgold/hackaton/blob/main/Hackaton_Paola_Goldkorn.ipynb)

## Problem statement

The dataset includes an existing fraud alert (`isFlaggedFraud`). It catches only 16 of 8,213 frauds. We test and improve it, and ask:

1. How well does the original alert perform?
2. Can a model detect more fraud with an acceptable number of false alarms?
3. Do transaction amounts differ between fraud and non-fraud transactions?

## Main findings

| Question | Answer | Key numbers |
|---|---|---|
| Does the original alert work? | No | Full data: 16 of 8,213 frauds caught, 0 false alarms |
| Can a model do better? | Yes | Test set: 70.8% recall, 89.3% precision (original alert: 0% recall) |
| Does the spread of amounts differ? (F test on log amount) | Yes, moderately | F = 1.148, p = 1.18e-19; variance about 15% higher for fraud |
| Does the average amount differ? (Welch t-test on log amount) | Yes, higher for fraud | Mean 12.89 vs 10.84, t = 95.76, p < 0.001 |

The groups still overlap, so the amount alone is not enough to detect fraud.

## Model comparison

| Model | Data | Threshold | Recall | Precision | False alarms |
|---|---|---|---|---|---|
| Logistic Regression | Test | 0.5 | 95% | 2% | 51,207 |
| Random Forest, all balances | Test | 0.9 | 77.3% | 93.2% | 69 |
| Random Forest, before-transaction balances only (chosen) | Test | 0.9 | 70.8% | 89.3% | 105 |

We chose the third model because it uses only information available before the transaction. It scores lower than the second, which also uses balances known only afterwards.

## Data source

[Fraud Detection Dataset](https://www.kaggle.com/datasets/amanalisiddiqui/fraud-detection-dataset) on Kaggle (`AIML Dataset.csv`): 6,362,620 transactions and 11 columns. The data is synthetic and matches PaySim, a mobile money simulator. The notebook downloads it with `kagglehub`, so it is not stored in this repository.

## How to run the project

1. Open the notebook in [Google Colab](https://colab.research.google.com/).
2. Click **Runtime > Run all**. The data is downloaded automatically.

## What is in the notebook

- **Part 1: Data exploration and visualization.** Original alert performance, transaction types, fraud by type, transaction amounts.
- **Part 2: Machine learning.** Logistic Regression and Random Forest, threshold selection on a validation set, final check on the test set.
- **Part 3: Statistics.** F test, Welch t-test, recall and precision by threshold.
- **Limitations.**

## Limitations

- The data is synthetic, so the results may not repeat with real transactions.
- The PaySim description advises against using the balance columns, because fraudulent transactions are cancelled. The chosen model still uses the balances before the transaction, so its results may be optimistic.
- At threshold 0.9, about 29% of frauds in the test set are missed (360 of 1,232).
- The F test assumes roughly normal data, and log(amount) only approximates this.
- With millions of rows, very small p-values are expected, so the size of the difference matters too.

## Tech stack

Python, pandas, NumPy, SciPy, scikit-learn, Matplotlib, Seaborn, kagglehub, Google Colab.
