# Network Intrusion Detection (NSL-KDD)

A binary classifier that distinguishes normal network traffic from malicious
attack traffic, using the NSL-KDD dataset. Built as a hands-on exploration of
applying machine learning to network security.

## Overview

This project takes raw NSL-KDD network connection records (41 features per
connection) and trains models to classify each one as **Normal** or
**Attack**. Two models are compared: Logistic Regression and Random Forest.

## Dataset

- **Source:** [NSL-KDD](https://www.unb.ca/cic/datasets/nsl.html), an
  improved version of the original KDD Cup 1999 dataset with duplicate
  records removed.
- **Training set:** 125,973 records (`KDDTrain+.txt`)
- **Test set:** 22,544 records (`KDDTest+.txt`)
- 41 features covering connection duration, protocol, bytes transferred,
  error rates, and host-based statistics, plus a multi-class attack label
  collapsed here into binary (`0 = Normal`, `1 = Attack`).

## Approach

1. **EDA** — examined class balance, protocol type vs. attack rate, byte
   transfer patterns, and feature correlations with the attack label.
2. **Preprocessing:**
   - Label-encoded categorical features (`protocol_type`, `service`, `flag`) using encoders fitted on the training set.
   - Implemented a safeguard for unseen categorical values in the test set by mapping them to the most common training category; no unseen values were encountered in the current dataset.
   - Standardized features using `StandardScaler`, fitted on the training set only.
3. **Modeling** — trained Logistic Regression and Random Forest classifiers.
4. **Evaluation** — ROC-AUC, precision/recall, confusion matrices, and
   5-fold cross-validation.

## Results

| Model | ROC-AUC (test) | Precision (Attack) | Recall (Attack) | F1 (Attack) | Accuracy |
|---|---|---|---|---|---|
| Logistic Regression | 0.871 | 0.93 | 0.62 | 0.74 | 0.75 |
| **Random Forest** | **0.962** | **0.97** | **0.62** | **0.75** | **0.77** |

5-fold cross-validation on the training set gave a mean ROC-AUC of **1.0000**
for Random Forest — near-perfect on training-distribution data.

**Most important features (Random Forest):** `src_bytes`, `dst_bytes`, `same_srv_rate`, `dst_host_same_srv_rate`, and `flag`. These features capture aspects of data-transfer volume, service consistency, and connection status that help the model distinguish normal from attack traffic. Feature importance reflects the model's predictive use of these features; it does not, by itself, establish causation or prove that a feature uniquely identifies a particular attack.

### A key limitation, honestly reported

Random Forest achieved a ROC-AUC of **0.962** on the held-out test set, compared with a mean five-fold cross-validation ROC-AUC of **1.0000** on the training set. The test-set attack recall was only **0.62**, meaning that the model failed to identify approximately 38% of the attack records in this test set at the default classification threshold.

The difference between cross-validation and test performance suggests a potential generalization gap, although the current evaluation does not establish its exact cause. The official NSL-KDD test set includes attack types absent from the training set, making it useful for examining how a detector performs under differences in attack distributions. However, the overall attack recall reported here does not measure recall on previously unseen attack types separately.

For an intrusion detection system, this limitation matters because missed attacks can have serious consequences. Further evaluation should isolate performance on unseen attack types and use a preprocessing pipeline fitted independently within each cross-validation fold.

## What this project demonstrates

- End-to-end machine learning workflow: exploratory data analysis, preprocessing, model training, and evaluation.
- Train-only fitting of categorical encoders and the feature scaler for the main train/test evaluation.
- A safeguard for detecting and handling unseen categorical values, although no such values were encountered in the current test set.
- Comparative evaluation using ROC-AUC, precision, recall, F1-score, accuracy, confusion matrices, and cross-validation.
- Critical interpretation of evaluation metrics, including the distinction between strong ROC-AUC and lower attack recall.

## Limitations & Future Work

- NSL-KDD is a static, decades-old dataset; a production system would need
  retraining on current traffic.
- Binary classification only flags attack vs. normal — it doesn't identify
  *which* attack type occurred (multi-class classification is a natural
  extension).
- Attack recall (0.62) leaves room for improvement via hyperparameter
  tuning, class-weighting, or threshold adjustment tuned for higher recall
  at an acceptable false-positive cost.
- Testing on a more modern dataset (e.g. CICIDS2017) would better reflect
  current attack patterns.

## Project Structure

```
network-intrusion-detection/
├── data/               # KDDTrain+.txt, KDDTest+.txt
├── notebooks/          # Main analysis notebook
├── images/             # Saved plots (EDA, confusion matrices, ROC curve, etc.)
├── models/             # Saved trained model, scaler, and label encoders
├── requirements.txt
└── README.md
```

## Setup & Usage

```bash
git clone https://github.com/sasanAkbari80/network-intrusion-detection.git
cd network-intrusion-detection
pip install -r requirements.txt
jupyter notebook notebooks/
```

The trained Random Forest model, scaler, and label encoders are saved under
`models/` via `joblib` and can be loaded directly for inference:

```python
import joblib

rf = joblib.load('models/random_forest_nids.pkl')
scaler = joblib.load('models/scaler.pkl')
encoders = joblib.load('models/label_encoders.pkl')
```

## Tech Stack

Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Jupyter

## Dataset Citation

Tavallaee, M., Bagheri, E., Lu, W., & Ghorbani, A. A. (2009). A Detailed
Analysis of the KDD CUP 99 Data Set. Submitted to Second IEEE Symposium on
Computational Intelligence for Security and Defense Applications (CISDA).
=======
# Network Intrusion Detection with Machine Learning

A machine learning project that classifies network traffic as 
normal or malicious using the NSL-KDD dataset.


## Project Overview
- **Domain:** Network Security / Cybersecurity
- **Dataset:** NSL-KDD (Kaggle)
- **Goal:** Binary classification — normal traffic vs attack traffic
- **Models:** Logistic Regression, Random Forest

## Tools and Libraries
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter

## Author
Sasan Akbari Zenuzy
