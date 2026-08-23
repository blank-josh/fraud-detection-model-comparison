Credit Card Fraud Detection — Model Comparison
A controlled comparison of three machine learning approaches to credit card fraud detection: two supervised classifiers and one unsupervised anomaly detector, evaluated on the same dataset with a consistent, imbalance-aware protocol.

This started as a literature review (surveying boosting ensembles, deep sequential models, autoencoder-based anomaly detection, and graph-based methods across 15 recent papers) and became a hands-on implementation testing the research gap identified in that review: most fraud detection studies optimize for one property — accuracy, label-independence, or interpretability — rather than evaluating trade-offs across methods on a single, consistent benchmark.
Key Finding
XGBoost delivered the strongest overall result (F1 = 0.81), with high precision (93%) alongside solid recall (72%) — the most deployable of the three. Notably, the autoencoder caught 76% of fraud cases without ever seeing a single labeled fraud example during training, relying purely on reconstruction error to flag anomalies. This confirms that anomaly-detection approaches remain viable in scenarios where fraud labels are scarce, delayed, or fraud patterns evolve faster than labels can be collected — a real constraint in production fraud systems.
Results
Model
Recall (fraud)
Precision (fraud)
F1 (fraud)
Logistic Regression
0.89
0.09
0.17
XGBoost
0.72
0.93
0.81
Autoencoder
0.76
0.09
0.15


Metrics reported for the fraud class only. Accuracy is not reported as a meaningful metric here — see "Why not accuracy?" below.
Why not accuracy?
The dataset is extremely imbalanced: 492 fraud cases out of 284,807 transactions (0.17%). A model that predicts "not fraud" for every transaction achieves 99.83% accuracy while catching zero fraud. Precision, recall, and F1 on the fraud class are the metrics that actually reflect model usefulness here.
Dataset
Credit Card Fraud Detection (ULB) — 284,807 European cardholder transactions over two days, with 28 PCA-anonymized features (V1–V28), plus Time and Amount. Target: Class (1 = fraud).
Methodology
Split: time-based (not random) — the model trains on earlier transactions and is evaluated on later ones, simulating real deployment and avoiding the temporal leakage that inflates results in several reviewed papers.
Imbalance handling:
Logistic Regression / XGBoost — class weighting (class_weight='balanced', scale_pos_weight)
Autoencoder — trained exclusively on non-fraud transactions; fraud is flagged via reconstruction-error thresholding
Evaluation: precision, recall, and F1-score on the fraud class, consistent across all three models.
Models
Logistic Regression — linear baseline, high recall but very low precision (over-flags legitimate transactions).
XGBoost — gradient-boosted ensemble; each tree corrects the errors of the previous one. Best overall performance.
Autoencoder — a compressive neural network (30 → 16 → 8 → 16 → 30) trained only on normal transactions. Fraud is detected as unusually high reconstruction error — the model can't accurately rebuild what it's never seen.
Requirements
pandas

scikit-learn

xgboost

tensorflow

kaggle

Requires a Kaggle API token saved at ~/.kaggle/access_token to download the dataset.
Running
Open anomalyfraud.ipynb in Google Colab or Jupyter and run all cells top to bottom.
Future Work
Tune the autoencoder's reconstruction-error threshold (currently fixed at 2.0) using a validation-set precision-recall curve rather than a percentile heuristic.
Add a lightweight interpretable model (e.g. SHAP on logistic regression or a shallow decision tree) to complete the three-way comparison proposed in the original literature review: boosting ensemble vs. autoencoder vs. interpretable model.
Evaluate inference latency per transaction across all three models to assess real-time deployment feasibility.
