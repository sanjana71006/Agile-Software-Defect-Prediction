# Agile Software Defect Prediction for Sprint Testing Prioritization

Machine learning framework for predicting defect-prone software modules and prioritizing Agile sprint testing using ensemble learning techniques, SMOTE-based imbalance handling, and risk-aware module ranking.

---

## Overview

Agile software development follows short sprint cycles, making exhaustive testing difficult under limited time and resources. This project focuses on predicting high-risk software modules before testing begins, enabling teams to prioritize testing efforts effectively during sprint execution.

The system uses multiple machine learning models and a stacking ensemble approach to estimate defect probabilities for software modules using the JM1 software defect dataset.

---

## Problem Statement

Traditional sprint testing often relies on manual judgment and fixed heuristics, which may fail to identify high-risk modules efficiently.

This project aims to:
- Predict defect-prone software modules
- Handle severe class imbalance in defect datasets
- Improve sprint-level testing prioritization
- Reduce defect leakage into production

---

## Dataset

- Dataset: **JM1 Software Defect Dataset**
- Total Instances: **13,204**
- Features: **22 software metrics**
- Type: Binary Classification
  - `0` → Non-defective module
  - `1` → Defective module

Dataset used for training and evaluating software defect prediction models.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
- Imbalanced-learn (SMOTE)

---

## Machine Learning Models

The following models were implemented and evaluated:

- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest
- Gradient Boosting
- XGBoost
- Stacking Ensemble

---

## Project Workflow

```text
Dataset Collection
        ↓
Data Preprocessing
        ↓
Feature Scaling
        ↓
Train-Test Split
        ↓
SMOTE Oversampling
        ↓
Model Training
        ↓
Performance Evaluation
        ↓
Defect Probability Prediction
        ↓
Sprint Testing Prioritization
```

---

## Key Features

- Ensemble-based software defect prediction
- SMOTE-based class imbalance handling
- ROC-AUC evaluation and confusion matrix analysis
- Sprint testing priority ranking system
- Risk-aware Agile testing support

---

## Performance Results

| Model | Accuracy | AUC Score |
|------|------|------|
| Logistic Regression | 0.72 | 0.72 |
| SVM | 0.84 | 0.72 |
| Random Forest | 0.84 | 0.79 |
| Gradient Boosting | 0.84 | 0.75 |
| XGBoost | 0.84 | 0.77 |
| Stacking Ensemble | **0.85** | **0.79** |

The stacking ensemble achieved the best overall performance and provided balanced defect prediction capability for Agile sprint testing prioritization.

---

## Sprint Testing Prioritization

The system generates defect probability scores for each software module.

Modules with higher predicted probabilities are assigned higher testing priority, enabling:
- efficient resource allocation
- focused testing effort
- reduced post-release defects
- improved Agile sprint quality assurance

---

## Repository Structure

```text
Agile-Software-Defect-Prediction/
│
├── SE_Research.ipynb
├── jm1.csv
├── Software Defect Prediction for Sprint Testing Prioritization.pdf
├── README.md
│
├── results/
│   ├── roc_curve.png
│   ├── confusion_matrix.png
│   └── performance_metrics.png
│
└── paper/
    └── research_paper.pdf
```

---

## How to Run

### Clone Repository

```bash
git clone https://github.com/sanjana71006/Agile-Software-Defect-Prediction.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Notebook

Open:

```text
SE_Research.ipynb
```

and execute all cells.

---

## Research Contribution

This project demonstrates how ensemble learning and defect probability ranking can support practical sprint-level testing decisions in Agile environments.

The proposed framework bridges the gap between machine learning-based software defect prediction and real-world Agile testing prioritization.

---

## Future Improvements

- Cost-sensitive learning
- Deep learning-based defect prediction
- Cross-project defect prediction
- CI/CD pipeline integration
- Real-time sprint risk monitoring

---

## Author

**Kattamuri Sanjana Priya Darshini**  
B.Tech Computer Science Engineering  
Vignan’s Foundation for Science, Technology and Research

---

## Research Paper

The complete research paper is included in this repository.

```text
paper/research_paper.pdf
```
