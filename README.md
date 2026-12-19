<div align="center">

# 🩺 Diabetes Prediction using K-Nearest Neighbors

**A machine learning case study that predicts whether a patient has diabetes from diagnostic measurements.**

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-success)

[📓 View Notebook](KNN_Diabetes.ipynb) · [🚀 Open in Colab](#) · [🐛 Report an Issue](../../issues)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Workflow](#-workflow)
- [Key Techniques](#-key-techniques)
- [Results](#-results)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)
- [Key Learnings](#-key-learnings)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 🎯 Overview

Early detection of diabetes helps patients start treatment sooner. This project builds a **K-Nearest Neighbors (KNN)** classifier that predicts diabetes from eight medical measurements such as glucose level, BMI and age.

KNN classifies a new patient by finding the **k most similar patients** in the training data and taking a majority vote of their outcomes. The project covers the full workflow: exploring the data, cleaning hidden missing values, scaling features, choosing the best `k` with cross-validation, and evaluating the model with several metrics.

---

## 📊 Dataset

**Source:** Pima Indians Diabetes Database (Kaggle) · 768 patients · 8 features · 1 target

| Feature | Description |
|---|---|
| `Pregnancies` | Number of times pregnant |
| `Glucose` | Plasma glucose concentration |
| `BloodPressure` | Diastolic blood pressure (mm Hg) |
| `SkinThickness` | Triceps skin fold thickness (mm) |
| `Insulin` | 2-hour serum insulin (mu U/ml) |
| `BMI` | Body mass index |
| `DiabetesPedigreeFunction` | Diabetes family-history score |
| `Age` | Age in years |
| `Outcome` | **Target:** 1 = diabetic, 0 = not diabetic |

> ⚠️ **Hidden missing values:** the file has no empty cells, but `Glucose`, `BloodPressure`, `SkinThickness`, `Insulin` and `BMI` contain zeros that are impossible for a living person. These zeros mean "not recorded" and are handled during preprocessing.

---

## 🔄 Workflow

```
Load data  →  Explore  →  Clean  →  Split  →  Scale  →  Tune k  →  Train  →  Evaluate  →  Analyse
```

1. **Import and explore:** shape, data types, summary statistics, missing values, class balance and correlation heatmap.
2. **Preprocess:** convert impossible zeros to missing values and fill them with the **median** of each column.
3. **Split:** 80/20 train/test split, stratified to keep the same class balance in both sets.
4. **Scale:** standardise features with `StandardScaler`, because KNN depends on distances.
5. **Tune k:** test k = 1 to 25 with 5-fold cross-validation on the training data only.
6. **Train and predict:** fit the final KNN model with the best `k`.
7. **Evaluate:** accuracy, confusion matrix, precision, recall, F1-score, ROC-AUC and a baseline comparison.

---

## 🛠 Key Techniques

| Technique | Why it matters |
|---|---|
| **Median imputation** | Fills missing values without being distorted by outliers |
| **Feature scaling** | Stops large-valued features like `Insulin` from dominating the distance calculation |
| **No data leakage** | Median and scaling values are learned from the training set only, then applied to the test set |
| **Stratified split** | Keeps the diabetic / non-diabetic ratio the same in train and test |
| **Cross-validation for k** | Picks `k` without touching the test set, balancing overfitting and underfitting |
| **Multiple metrics** | Accuracy alone can mislead on imbalanced data, so recall, precision, F1 and AUC are reported |

---

## 📈 Results

> 📝 *Fill in this section with the numbers from your own run of the notebook.*

| Metric | Score |
|---|---|
| Best `k` | |
| Cross-validation accuracy | |
| Test accuracy | |
| Precision | |
| Recall | |
| F1-score | |
| ROC-AUC | |
| Baseline accuracy (always predict majority class) | |

**Confusion matrix and charts:** add your screenshots here.

```markdown
![Confusion Matrix](images/confusion_matrix.png)
![Choosing k](images/choosing_k.png)
```

**Takeaways:**
- *(How the model compares with the baseline)*
- *(Whether recall or precision is higher, and what that means in a medical setting)*

---

## 📁 Project Structure

```
.
├── KNN_Diabetes.ipynb      # full analysis and model
├── diabetes.csv            # dataset (download from Kaggle)
├── images/                 # chart screenshots used in this README
└── README.md
```

---

## ▶️ How to Run

**Option 1: Google Colab**
1. Open the notebook in Colab.
2. Run the first cells. If the dataset isn't found, an upload box appears. Upload `diabetes.csv`.
3. Choose **Runtime → Run all**.

**Option 2: Run locally**

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook KNN_Diabetes.ipynb
```

Download `diabetes.csv` from Kaggle (search for "Pima Indians Diabetes Database") and place it in the project folder.

---

## 💡 Key Learnings

- KNN is **distance-based**, so unscaled features give misleading results.
- A dataset can hide missing values as zeros, so checking `isnull()` alone isn't enough.
- Choosing `k` with cross-validation is more reliable than guessing, and avoids using the test set for tuning.
- In a medical setting, **recall** matters: missing a diabetic patient is costlier than a false alarm.
- A model should always be compared with a simple baseline.

---

## 🔭 Future Improvements

- Compare KNN with Logistic Regression, Random Forest and Gradient Boosting.
- Try different distance metrics and weighted voting (`weights='distance'`).
- Handle class imbalance with class weights or resampling.
- Tune the decision threshold to favour recall.
- Deploy the model as a small web app with Streamlit.

---

## 👤 Author

**Kabeer**

[![GitHub](https://img.shields.io/badge/GitHub-kabeer7284-181717?logo=github)](https://github.com/kabeer7284)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-kabeer7284-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kabeer7284)

---

<div align="center">

⭐ If you found this project useful, consider giving it a star.

</div>
