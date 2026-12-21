# Cardiac Diagnostics: Heart Disease Prediction

A machine learning case study (Module 27) that predicts the likelihood of heart disease from patient health data, using classification models in a Jupyter Notebook.

> **Disclaimer:** This is an educational project. It is not a medical device and must not be used for real clinical decisions.

---

## Table of Contents
1. [Objective](#objective)
2. [Dataset](#dataset)
3. [Project Structure](#project-structure)
4. [Setup](#setup)
5. [How to Run](#how-to-run)
6. [Methodology](#methodology)
7. [Evaluation Metrics](#evaluation-metrics)
8. [Results](#results)
9. [Key Findings](#key-findings)
10. [Limitations and Future Work](#limitations-and-future-work)

---

## Objective

Analyse patient medical attributes (age, cholesterol, blood pressure, etc.) and build a classifier that predicts whether a patient has heart disease (`1`) or not (`0`).

## Dataset

- **Source:** *Heart Disease UCI* dataset on [Kaggle](https://www.kaggle.com/) (search "Heart Disease UCI" or "Cardiac Diagnosis Dataset").
- **Target:** presence of heart disease. In versions with a multi-level `num` column (0 to 4), any value greater than 0 is treated as disease.

| Feature | Description |
|---|---|
| `age` | Age in years |
| `sex` | Sex of the patient |
| `cp` | Chest pain type |
| `trestbps` | Resting blood pressure (mm Hg) |
| `chol` | Serum cholesterol (mg/dl) |
| `fbs` | Fasting blood sugar > 120 mg/dl |
| `restecg` | Resting electrocardiogram result |
| `thalach` / `thalch` | Maximum heart rate achieved |
| `exang` | Exercise-induced angina |
| `oldpeak` | ST depression induced by exercise relative to rest |
| `slope` | Slope of the peak exercise ST segment |
| `ca` | Number of major vessels coloured by fluoroscopy |
| `thal` | Thalassemia test result |
| `target` / `num` | Heart disease present or not |

The notebook handles both common Kaggle versions (`heart.csv` and `heart_disease_uci.csv`).

## Project Structure

```
.
├── Module27_Cardiac_Diagnostics.ipynb   # Main notebook (analysis, model, evaluation)
├── heart.csv                            # Dataset (download from Kaggle, not included)
└── README.md
```

## Setup

**Requirements:** Python 3.9+ and the following libraries:

- numpy
- pandas
- matplotlib
- seaborn
- scikit-learn
- jupyter

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

## How to Run

1. Download the dataset from Kaggle and place the CSV in the project folder.
2. Open the notebook:
   ```bash
   jupyter notebook Module27_Cardiac_Diagnostics.ipynb
   ```
3. In the data loading cell, set `DATA_PATH` to your file name (for example `"heart.csv"` or `"heart_disease_uci.csv"`).
4. Run all cells (**Kernel → Restart & Run All**).

## Methodology

1. **Import and explore:** shape, data types, summary statistics, missing values, duplicates, class balance, and plots of age, cholesterol and feature correlations.
2. **Clean and preprocess:**
   - Build a binary target and drop identifier columns (`id`, `dataset`) if present.
   - Remove duplicate rows.
   - Impute missing values (median for numeric, most frequent for categorical).
   - One-hot encode categorical variables.
   - Standardise numeric variables.
   - All steps are inside a scikit-learn `Pipeline`, so they are fit on training data only (no data leakage).
3. **Split:** 80% training / 20% testing, stratified by the target.
4. **Model:** Logistic Regression and Random Forest, compared with 5-fold cross-validation on the training set.
5. **Evaluate:** metrics and confusion matrices on the held-out test set, plus Random Forest feature importances.

## Evaluation Metrics

| Metric | Why it matters here |
|---|---|
| **Accuracy** | Overall share of correct predictions |
| **Precision** | Of patients predicted to have disease, how many truly do |
| **Recall** | Of patients who truly have disease, how many were caught. This is especially important in screening, because a false negative is a missed case |
| **F1-score** | Balance between precision and recall |
| **Confusion matrix** | Breakdown of true/false positives and negatives |

## Results

Fill in this table after running the notebook on your dataset.

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | | | | |
| Random Forest | | | | |

**Best model:** *(name, and why)*

## Key Findings

*(Update with your own results.)*

- Dataset size and class balance: *(N patients, x% with disease)*
- Best-performing model and its test metrics: *(…)*
- Most influential features: *(for example chest pain type, maximum heart rate, ST depression, number of vessels, thalassemia)*
- Clinical interpretation: *(for example, which model gives fewer false negatives)*

## Limitations and Future Work

- Small dataset, so results may not generalise to other populations.
- Models use mostly default hyperparameters.
- No external validation set.

**Next steps:** hyperparameter tuning (`GridSearchCV`), additional models (KNN, Decision Tree, Gradient Boosting), threshold tuning to increase recall, and validation on independent data.
