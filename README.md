<div align="center">

# Credit Card Fraud Detection: Model Comparison

### A project exploring practical engineering and software solutions.

> Comparing supervised classification and unsupervised anomaly detection under severe class imbalance.

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![Scikit--learn](https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/) [![XGBoost](https://img.shields.io/badge/XGBoost-EC6B23)](https://xgboost.readthedocs.io/)

[Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) • [Notebook](anomalyfraud.ipynb) • [Models](#models-compared) • [Methodology](#methodology)

</div>
dit Card Fraud Detection: Model Comparison

> Comparing supervised classification and unsupervised anomaly detection under severe class imbalance.

This research project compares three approaches to credit-card fraud detection on the ULB Credit Card Fraud Detection dataset:

1. Logistic Regression as a supervised linear baseline
2. XGBoost as a gradient-boosted classifier
3. An autoencoder trained on non-fraud transactions for anomaly detection

The project began with a literature review of fraud-detection approaches and developed into a common evaluation workflow to make trade-offs between label-dependent and label-independent methods easier to inspect.

## Dataset

The ULB dataset contains 284,807 European card transactions over two days. It includes 28 PCA-transformed features (`V1`–`V28`), `Time`, `Amount`, and the target `Class` (1 = fraud). There are 492 fraud cases, approximately 0.17% of all transactions.

The dataset is not bundled in this repository. Download the dataset separately and configure the notebook's expected data path. Kaggle API authentication may be required by the notebook.

## Methodology

- Use a chronological split to evaluate on later transactions.
- Apply class weighting for the supervised classifiers.
- Train the autoencoder exclusively on non-fraud transactions.
- Use reconstruction error as the anomaly signal.
- Compare precision, recall, and F1 for the fraud class.

Accuracy is not the headline metric: a classifier that predicts every transaction as legitimate would achieve high accuracy while detecting no fraud.

## Results recorded in the project

The original project README reports the following fraud-class pilot metrics:

| Model | Recall | Precision | F1 |
| --- | ---: | ---: | ---: |
| Logistic Regression | 0.89 | 0.09 | 0.17 |
| XGBoost | 0.72 | 0.93 | 0.81 |
| Autoencoder | 0.76 | 0.09 | 0.15 |

These are documented project results, not a guarantee of reproduction. Rerun the notebooks and preserve the evaluation configuration before using the numbers in a report or presentation.

## Run the notebooks

The repository contains two notebooks:

- `anomalyfraud.ipynb`
- `end_to_end.ipynb`

Open either notebook in Jupyter or Google Colab, install its dependencies, configure the dataset path, and execute the cells in order. The repository does not currently provide a standalone requirements file, so install the libraries imported by the selected notebook.

## Repository structure

```text
.
├── anomalyfraud.ipynb
├── end_to_end.ipynb
├── README.md
└── LICENSE
```

## Limitations and next steps

- Tune the autoencoder threshold using a validation-set precision-recall curve.
- Repeat the comparison across multiple chronological splits or seeds.
- Measure inference latency per transaction.
- Add calibration and operational alert-budget analysis.
- Keep unsupervised training separate from labeled evaluation.

## License

See `LICENSE` for the applicable terms.
