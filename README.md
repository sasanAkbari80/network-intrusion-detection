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
   - Label-encoded categorical features (`protocol_type`, `service`, `flag`)
   - Implemented a safeguard to detect unseen categorical values in the test set and map them to the most common training category; no unseen values were encountered in the current dataset
   - Standardized features with `StandardScaler` (fit on train only)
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

**Most important features (Random Forest):** `src_bytes`, `dst_bytes`,
`same_srv_rate`, `dst_host_same_srv_rate`, `flag` — consistent with known
attack signatures such as SYN floods (high error rates) and DoS bursts
(abnormal byte volumes).

### A key limitation, honestly reported

Random Forest's near-perfect **1.0000 cross-validation score** on the
training set vs. its **0.962 ROC-AUC** on the held-out test set — and more
importantly, an **attack recall of only 0.62** on the test set — reveals a
real gap. NSL-KDD's test set intentionally includes attack patterns and
distributions not seen during training, so the model generalizes far less
perfectly than the training-set cross-validation suggests. In practice, this
means the model as currently trained would **miss roughly 38% of real
attacks** it hasn't been shaped on — a critical shortcoming for an actual
intrusion detection system, where missed attacks (false negatives) are far
costlier than false alarms.

## What this project demonstrates

- End-to-end ML workflow: EDA → preprocessing → modeling → evaluation
- Correct handling of train/test leakage (scaler and encoders fit on train
  only, unseen category handling)
- Cross-validation to sanity-check results beyond a single train/test split
- Critical interpretation of results rather than reporting metrics at face
  value — recognizing where a strong-looking AUC hides a weaker recall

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
