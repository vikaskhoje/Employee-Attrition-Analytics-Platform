# Employee Attrition Analytics Platform

An end-to-end Employee Attrition Analytics project using Machine Learning, data preprocessing, model evaluation, employee risk analysis, and an interactive analytics dashboard.

## 1. Project Overview

Employee attrition occurs when employees leave an organization. High employee turnover can increase recruitment costs, reduce productivity, and affect business performance.

This project analyses employee data to identify attrition patterns, evaluate machine learning models, and estimate employee attrition risk. It helps HR teams understand workforce trends and make data-informed retention decisions.

## 2. Project Objectives

- Analyse employee data and identify attrition patterns.
- Perform data cleaning and preprocessing.
- Handle class imbalance using SMOTE.
- Train and compare machine learning models.
- Evaluate models using standard classification metrics.
- Estimate employee attrition probabilities and risk categories.
- Present insights through an interactive analytics dashboard.
- Explore model explainability using SHAP where implemented.

## 3. Dataset Information

**Dataset:** IBM HR Analytics Employee Attrition and Performance

The dataset contains employee-related information, including:

- Age
- Department
- Business Travel
- Education
- Job Satisfaction
- Monthly Income
- OverTime
- Years at Company
- Work-Life Balance
- Attrition

**Dataset dimensions:** 1,470 rows × 35 columns

**Attrition distribution:**

| Category | Employees |
|---|---:|
| No | 1,233 |
| Yes | 237 |

## 4. Technologies Used

- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)
- SHAP (where implemented)
- IPyWidgets

## 5. Project Workflow

1. Data collection and loading
2. Exploratory Data Analysis (EDA)
3. Data cleaning and preprocessing
4. Numerical and categorical feature transformation
5. Training and testing data splitting
6. Class balancing using SMOTE
7. Machine learning model training
8. Model comparison and evaluation
9. Employee attrition probability estimation
10. Risk categorization
11. Interactive dashboard development

## 6. Machine Learning Models

The model comparison results displayed in the notebook include:

- Linear Discriminant Analysis (LDA)
- Neural Network
- Quadratic Discriminant Analysis (QDA)
- Gaussian Naive Bayes

## 7. Model Evaluation Results

The following results are from the model comparison table displayed in the notebook.

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| LDA | 0.7619 | 0.3580 | 0.6170 | 0.4531 | 0.7922 |
| Neural Network | 0.8401 | 0.5000 | 0.5319 | 0.5155 | 0.7165 |
| QDA | 0.6803 | 0.2762 | 0.6170 | 0.3816 | 0.6889 |
| Gaussian Naive Bayes | 0.5646 | 0.2168 | 0.6596 | 0.3263 | 0.6666 |

The LDA model achieved the highest ROC-AUC among these four displayed models. The Neural Network achieved the highest accuracy and F1 score.

## 8. Employee Attrition Analytics Dashboard

The notebook includes an interactive dashboard with department filtering and employee risk analysis.

Dashboard figures shown in the notebook:

- Employees in test sample: 294
- Actual attrition rate: 15.99%
- Actual retention rate: 84.01%
- Predicted high-risk employees: 60

Employees are grouped into risk categories:

- Low Risk
- Medium Risk
- High Risk

The dashboard also displays department information, actual attrition, and predicted attrition probabilities.

## 9. Repository Structure

```text
Employee-Attrition-Analytics-Platform/
│
├── Employee_Attrition_Analytics_Platform_5441.ipynb
├── IBM-HR-Analytics-Employee-Attrition-and-Performance.csv
├── Assignment_5441_Outputs.zip
└── README.md
```

## 10. How to Run the Project

1. Clone or download this GitHub repository.
2. Open Google Colab: https://colab.research.google.com/
3. Upload `Employee_Attrition_Analytics_Platform_5441.ipynb`.
4. Upload the IBM HR Analytics CSV dataset when prompted by the notebook.
5. Run the notebook cells in sequence.
6. Review the model evaluation results and dashboard outputs.

## 11. Expected Outcomes

- Understanding of employee attrition patterns.
- Comparison of different machine learning models.
- Employee-level attrition probability estimates.
- Identification of high-risk employee groups.
- Interactive workforce analytics and visualization.

## 12. Limitations

This project uses the IBM HR Analytics sample dataset. Its results should be treated as analytical estimates rather than definitive predictions about real employees. Model performance may vary with different datasets and organizational conditions.

## 13. Conclusion

The Employee Attrition Analytics Platform demonstrates how machine learning and data analytics can support employee retention analysis. By analysing employee information, comparing predictive models, and presenting results through an interactive dashboard, the project provides a practical foundation for data-driven HR decision-making.

## Author

**Vikas Khoje**  
Artificial Intelligence and Data
