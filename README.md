<div align="center">

# Credit Card Fraud Detection: Model Comparison

### Comparing supervised classification and unsupervised anomaly detection under severe class imbalance.

A reproducible notebook-based study comparing Logistic Regression, XGBoost, and an autoencoder on the ULB credit card fraud dataset.

[Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) · [Notebook](anomalyfraud.ipynb) · [End-to-end notebook](end_to_end.ipynb)

</div>

---

## Research Question

How do supervised and unsupervised approaches trade off fraud detection precision and recall when fraud examples are extremely rare?

This project began with a review of fraud-detection research and became an implementation comparing three approaches under a shared evaluation setup.

## Dataset

The project uses the **Credit Card Fraud Detection** dataset from ULB:

- 284,807 transactions
- 492 fraud cases
- 28 anonymized PCA features (V1–V28)
- Additional `Time` and `Amount` fields
- Target column: `Class` (1 = fraud)

Fraud represents approximately 0.17% of the dataset, so accuracy alone is not a useful measure of model quality.

## Models Compared

| Model | Learning approach | Role |
|---|---|---|
| Logistic Regression | Supervised | Linear baseline |
| XGBoost | Supervised | Gradient-boosted classifier |
| Autoencoder | Unsupervised / anomaly detection | Learns normal transaction patterns and flags high reconstruction error |

The autoencoder is trained on non-fraud transactions only. Its anomaly score is based on reconstruction error.

## Reported Results

The repository's current README reports the following fraud-class metrics:

| Model | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Logistic Regression | 0.09 | 0.89 | 0.17 |
| XGBoost | 0.93 | 0.72 | **0.81** |
| Autoencoder | 0.09 | 0.76 | 0.15 |

These are the results documented for the current experiment. They should not be interpreted as universal performance guarantees; results depend on the data split, preprocessing, and decision threshold.

## Methodology

- **Imbalanced learning:** class weighting is used for the supervised models.
- **Anomaly detection:** the autoencoder is trained on normal transactions, then evaluated using reconstruction-error thresholding.
- **Evaluation:** precision, recall, and F1-score are reported for the fraud class.
- **Metric selection:** accuracy is de-emphasized because a model predicting every transaction as legitimate would still achieve about 99.83% accuracy while detecting no fraud.

## Getting Started

### Requirements

Python 3.9+ and the following packages:

```bash
pip install pandas scikit-learn xgboost tensorflow kaggle
```

### Run the Notebook

1. Open [anomalyfraud.ipynb](anomalyfraud.ipynb) in Google Colab or Jupyter.
2. Download the dataset from the Kaggle dataset page.
3. Configure Kaggle credentials using the current Kaggle CLI instructions.
4. Run the notebook cells in order.

The notebook expects the dataset file `creditcard.csv` in its working directory after download and extraction.

## Limitations

- The dataset covers a limited time period and may not represent current fraud behaviour.
- Anonymized PCA features constrain direct interpretation.
- A fixed reconstruction-error threshold may not be optimal.
- The reported comparison is an experiment, not a production-ready fraud detection service.
- Threshold selection and deployment latency require further evaluation.

## Future Work

- Tune the autoencoder threshold using a validation-set precision-recall curve.
- Add explainability methods such as SHAP.
- Measure inference latency.
- Evaluate robustness under changing fraud patterns and different alert budgets.

## License

See the repository's [LICENSE](LICENSE) file.
