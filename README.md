# Employee Attrition Analysis & Prediction

### A Statistical & Machine Learning Approach to Understanding Employee Turnover

This project develops a data-driven framework to **analyze and predict employee attrition** using the IBM HR Analytics Employee Attrition dataset. The analysis combines exploratory data analysis, statistical hypothesis testing, feature selection, class-imbalance handling, and comparative machine learning to identify factors associated with employee turnover and evaluate predictive performance.

---

## Executive Summary

Employee attrition can create substantial recruitment, onboarding, and productivity costs for organizations. This project explores whether employee demographics, job characteristics, compensation, and satisfaction measures can be used to identify employees at elevated risk of leaving.

The workflow progresses from **statistical analysis to predictive modeling**, with a focus on translating model outputs into actionable HR insights.

### Key Results

| Metric                               |          Result |
| ------------------------------------ | --------------: |
| Dataset Size                         | 1,470 employees |
| Attrition Rate                       |           16.1% |
| Candidate Features                   |              30 |
| Statistically Significant Predictors |              17 |
| Models Evaluated                     |               4 |
| Best Performing Model                |   Random Forest |
| Reported Test Accuracy               |       **93.4%** |
| Reported Test F1-Score               |        **0.93** |

---

## Business Problem

The objective is to move from **reactive attrition management to proactive, data-driven decision support**.

The project addresses four key questions:

1. Which employee characteristics are significantly associated with attrition?
2. Which machine learning approach provides the strongest predictive performance?
3. Which factors contribute most strongly to predicted attrition?
4. How can these findings translate into practical HR interventions?

---

## Analytical Approach

The project follows a structured analytical workflow:

```text
Raw HR Dataset
      │
      ▼
Data Preparation & Quality Checks
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Statistical Feature Selection
(Chi-Square + ANOVA)
      │
      ▼
Class Imbalance Handling
(SMOTE)
      │
      ▼
Model Development
      │
      ├── Logistic Regression
      ├── Decision Tree
      ├── Random Forest
      └── K-Nearest Neighbours
      │
      ▼
Model Evaluation & Comparison
      │
      ▼
Random Forest Hyperparameter Tuning
(GridSearchCV)
      │
      ▼
Feature Importance & HR Insights
```

---

## Methodology

### 1. Exploratory Data Analysis

Categorical and continuous variables were analyzed to identify observable patterns in employee attrition.

Key patterns observed included:

* Higher attrition among employees working overtime
* Higher attrition among single employees
* Higher attrition within Sales
* Lower attrition associated with higher income
* Lower attrition associated with longer tenure

---

### 2. Statistical Feature Selection

Statistical testing was used to identify variables significantly associated with employee attrition.

* **Chi-Square tests** were applied to categorical variables
* **One-way ANOVA** was applied to continuous variables
* Significance threshold: **p < 0.05**

The feature selection process reduced the candidate feature set from **30 variables to 17 statistically significant predictors**.

---

### 3. Class Imbalance Handling

Employee attrition represents a minority class in the dataset:

* **Attrition:** 237 employees (16.1%)
* **Non-Attrition:** 1,233 employees (83.9%)

SMOTE (Synthetic Minority Over-sampling Technique) was incorporated to address the class imbalance during model development.

> **Evaluation Note:** The project report identifies a methodological limitation in the reported workflow: applying SMOTE before the train-test split can introduce information leakage. Therefore, the reported model performance should be interpreted as a project benchmark rather than a definitive estimate of real-world performance. A production-grade implementation should apply SMOTE exclusively within training folds during cross-validation.

---

## Model Performance

Four classification algorithms were evaluated:

| Model                | Test Accuracy | Test F1-Score |
| -------------------- | ------------: | ------------: |
| Logistic Regression  |         90.4% |         0.900 |
| Decision Tree        |         85.5% |         0.856 |
| **Random Forest**    |     **93.4%** |     **0.930** |
| K-Nearest Neighbours |         89.6% |         0.889 |

**Random Forest achieved the strongest reported performance** and was subsequently selected for hyperparameter tuning.

---

## Model Tuning

Hyperparameter optimization was performed using **GridSearchCV**.

### Selected Random Forest Configuration

| Hyperparameter       | Selected Value |
| -------------------- | -------------- |
| Criterion            | Entropy        |
| Maximum Depth        | 22             |
| Number of Estimators | 100            |

The tuned model maintained Random Forest as the strongest-performing approach, with performance consistent with the baseline model.

---

## Key Insights

Feature importance analysis was broadly consistent with the statistical feature-selection results.

The strongest predictors included:

* **Overtime status**
* **Job satisfaction**
* **Environment satisfaction**
* **Income level**
* **Marital status**

These findings suggest that employee workload and workplace experience can provide important signals for understanding attrition risk.

---

## Business Implications

| Observed Association                         | Potential HR Action                                                           |
| -------------------------------------------- | ----------------------------------------------------------------------------- |
| Overtime associated with higher attrition    | Review workload, staffing levels and overtime frequency                       |
| Lower satisfaction associated with attrition | Strengthen employee engagement and manager feedback mechanisms                |
| Income associated with attrition             | Conduct compensation benchmarking and targeted retention reviews              |
| Marital status associated with attrition     | Treat strictly as a model signal rather than a basis for employment decisions |

The analysis indicates that **workload and employee experience may offer more actionable retention levers than compensation adjustments alone**.

---

## Technical Stack

**Language**

* Python

**Libraries**

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Imbalanced-learn

**Techniques**

* Exploratory Data Analysis
* Statistical Hypothesis Testing
* Chi-Square Testing
* One-Way ANOVA
* Feature Selection
* SMOTE
* Classification
* Random Forest
* GridSearchCV
* Feature Importance Analysis

---

## Repository Structure

```text
employee-attrition-analysis/
│
├── employee attrition eda.ipynb
├── employee attrition final models now with feature selection.ipynb
├── employee_attrition.csv
├── Jyotirmay_Employee_Attrition_Project_Report.pdf
├── README.md
└── .gitignore
```

### Notebooks

**`employee attrition eda.ipynb`**

Exploratory analysis of employee characteristics and attrition patterns through statistical summaries and visualizations.

**`employee attrition final models now with feature selection.ipynb`**

Statistical feature selection, class-imbalance handling, model development, model comparison, Random Forest tuning, and evaluation.

---

## Limitations

The analysis is based on a single structured HR dataset and therefore may not generalize across organizations.

Additionally:

* Statistical association does not establish causality.
* Feature importance does not imply that changing a variable will directly change attrition.
* Leakage control should be strengthened in the modeling pipeline.
* Fairness, privacy, explainability and human oversight should be considered before any real-world deployment.

---

## Future Scope

The framework can be extended through:

* **SHAP:** Individual-level prediction explainability
* **Survival Analysis:** Estimating time-to-attrition
* **HR Dashboard:** Recurring risk scores and trend monitoring
* **Cost-Sensitive Optimization:** Incorporating the relative cost of false positives and false negatives
* **Fairness Auditing:** Evaluating model performance across demographic groups
* **Richer Features:** Incorporating performance history, manager feedback, engagement surveys and exit-interview text

---

## Project Report

A detailed report covering the methodology, statistical analysis, model evaluation, HR implications, limitations and future scope is available in the repository.

**Author:** Jyotirmay
**B.Sc. (Hons.) Statistics | MBA Candidate, IIM Visakhapatnam**
