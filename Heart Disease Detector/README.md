#  Heart Disease Detection using Machine Learning

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange)
![License](https://img.shields.io/badge/License-MIT-green)

##  Overview

This project predicts whether a patient is likely to have heart disease using Machine Learning.

The project demonstrates an end-to-end ML workflow including:

- Data Cleaning
- Missing Value Handling
- Feature Engineering
- Data Preprocessing
- Model Training
- Model Evaluation

---

##  Dataset

Dataset contains medical attributes such as:

- Age
- Sex
- Chest Pain Type
- Blood Pressure
- Cholesterol
- Fasting Blood Sugar
- ECG Results
- Maximum Heart Rate

Target:

```
0 → No Heart Disease
1 → Heart Disease
```

---

##  Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib

---

##  Machine Learning Workflow

```
Dataset
    │
    ▼
Missing Value Imputation
    │
    ▼
One Hot Encoding
    │
    ▼
Feature Scaling
    │
    ▼
Train/Test Split
    │
    ▼
Logistic Regression
    │
    ▼
Prediction
    │
    ▼
Evaluation
```

---

##  Results

| Model | Accuracy |
|---------|----------|
| Logistic Regression | **78.26%** |
| Random Forest | *76.63%* |

---

##  Evaluation

- Accuracy Score
- Confusion Matrix
- Classification Report

---

## Future Improvements

- Random Forest
- XGBoost
- Hyperparameter Tuning
- ROC Curve
- Feature Importance

---

##  How to Run

```bash
git clone https://github.com/AbhikKumawat/Heart-Disease-Detector.git
```

Install dependencies

```bash
pip install -r requirements.txt
```
