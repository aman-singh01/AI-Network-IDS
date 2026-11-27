# AI-Based Network Intrusion Detection System

![Python](https://img.shields.io/badge/python-3-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E)
![TensorFlow](https://img.shields.io/badge/TensorFlow%20%2F%20Keras-FF6F00)

Machine learning and deep learning models that classify network traffic as normal or malicious, trained on the NSL-KDD dataset. The project covers binary detection (normal vs attack) and multiclass classification of attack types.

## Contents

- [Dataset](#dataset)
- [Approach](#approach)
- [Results](#results)
- [Project structure](#project-structure)
- [Running the project](#running-the-project)
- [Limitations and next steps](#limitations-and-next-steps)

## Dataset

[NSL-KDD](https://www.unb.ca/cic/datasets/nsl.html) is a cleaned version of KDD'99 with duplicate records removed, which gives a fairer evaluation. The files are in [`nsl-kdd/`](nsl-kdd/):

| File | Use |
| --- | --- |
| `KDDTrain+.txt` | Training data |
| `KDDTrain+_20Percent.txt` | 20% training subset |
| `KDDTest+.txt` | Test data |
| `KDDTest-21.txt` | Harder test subset |

Each record has 41 features (connection, content and traffic statistics) and a label. Attacks fall into four groups: DoS, Probe, R2L and U2R.

## Approach

**Preprocessing**
- One-hot encode the categorical columns (`protocol_type`, `service`, `flag`)
- Scale numeric features (`StandardScaler` / `RobustScaler`)
- PCA for dimensionality reduction where used
- Train/test split with `train_test_split`

**Models**

| Type | Models |
| --- | --- |
| Machine learning | Logistic Regression, Gaussian Naive Bayes, Linear SVC, Decision Tree, Random Forest, KNN |
| Deep learning | Dense network and 1D CNN (Keras) |

## Results

### Binary classification (normal vs attack)

Held-out split of `KDDTrain+`:

| Model | Accuracy | Precision | Recall | F1 |
| --- | --- | --- | --- | --- |
| Logistic Regression | 87.37% | 83.06% | 91.81% | 87.22% |
| Gaussian Naive Bayes | 91.91% | 92.95% | 89.56% | 91.22% |
| Linear SVC | 96.86% | 97.77% | 95.48% | 96.62% |
| Decision Tree | 99.81% | 99.79% | 99.81% | 99.80% |
| Random Forest | **99.85%** | **99.92%** | 99.76% | **99.84%** |
| CNN | 99.39% | 99.24% | 99.47% | 99.3% |

### Multiclass classification

The CNN reaches **74.4% accuracy** on `KDDTest+`. The drop compared with the binary task comes from the separate test set, which contains attack types not seen in training, and from the very small number of R2L and U2R samples.

## Project structure

```
AI-Network-IDS/
├── BinaryPrediction.ipynb      # Normal vs attack: preprocessing, ML models, CNN
├── MulticlassPrediction.ipynb  # Attack category classification
├── script.py                   # Preprocessing + Random Forest / Decision Tree pipeline
└── nsl-kdd/                    # Dataset files
```

## Running the project

```bash
pip install pandas numpy scikit-learn tensorflow joblib rich matplotlib seaborn jupyter
jupyter notebook BinaryPrediction.ipynb
```

Or run the script version:

```bash
python script.py
```

## Limitations and next steps

- Binary scores come from a split of the training file, so they are higher than what you'd expect on unseen traffic. `KDDTest+` is the more realistic benchmark.
- Class imbalance hurts the rare attack types (R2L, U2R). Next step: class weights or oversampling.
- Planned: LSTM/RNN models, evaluation on the UNSW-NB15 dataset, and a small service for scoring live traffic.
