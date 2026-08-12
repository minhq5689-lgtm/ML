# ML
ML-HKH
# Practice 1 — Email Spam Classification

## Objective

Build a binary classifier that labels a new email as **SPAM** or **HAM**.

This submission is organized as a complete Practice 1 report and modular Python project. The notebook, scripts, data notes, and model notes describe the same implementation from different viewpoints.

## Project tree

```text
PRACTICE1_EMAIL_SPAM_CLASSIFICATION/
│
├── practice1.ipynb
├── main.py
├── main.md
├── preprocessing.py
├── preprocessing.md
├── README.md
├── START_HERE.md
├── PRACTICE1_CHECKLIST.md
├── TEST_REPORT.md
├── requirements.txt
│
├── data/
│   ├── completeSpamAssassin.csv
│   └── DATA_DESCRIPTION.md
│
├── models/
│   ├── __init__.py
│   ├── logistic_regression.py
│   ├── logistic_regression.md
│   ├── naive_bayes.py
│   ├── naive_bayes.md
│   ├── svm.py
│   ├── svm.md
│   ├── voting_ensemble.py
│   └── voting_ensemble.md
│
├── utils/
│   ├── __init__.py
│   ├── metrics.py
│   └── metrics.md
│
└── outputs/
```

## Practice 1 core flow

```text
Data Preprocessing
    ↓
Text -> Numeric Features (manual TF-IDF)
    ↓
Train/Test Split logic with Train-only feature fitting
    ↓
Model Training
    ↓
Accuracy / Precision / Recall / F1
    ↓
New unseen email prediction
```

## No scikit-learn

The project does not import `sklearn`. TF-IDF, Train/Test splitting, scaling, Logistic Regression, SVM, Multinomial Naive Bayes, confusion-matrix counts, and the four required metrics are implemented with Python/NumPy/Pandas/Matplotlib.

## Dataset at a glance

- Raw rows: **6046**
- Raw HAM: **4150**
- Raw SPAM: **1896**
- Final usable unique rows after audit: **5291**

See `data/DATA_DESCRIPTION.md` for details.

## Notebook structure

The notebook is organized into the following report sections:

1. Dataset Description and Problem Context
2. Project Workflow
3. Exploratory Data Analysis
4. Preprocessing
5. Feature Engineering
6. Train/Test Split
7. Feature Extraction with TF-IDF
8. Model Training
9. New Email Prediction
10. Results Summary
11. Deployment

The actual theory and implementation are different and match this project's custom code.
