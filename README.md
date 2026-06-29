# Autism Prediction in Adults

This project focuses on predicting Autism Spectrum Disorder (ASD) in adults using Machine Learning techniques. It utilizes data from the UCI Machine Learning Repository and aims to develop an efficient and accurate early screening tool for adult autism detection.

Live Demo: https://asd-in-adults-prediction.onrender.com/


---

## Overview

Autism Spectrum Disorder (ASD) affects how individuals communicate, behave, and interact socially. While autism is commonly diagnosed in childhood, many adults remain undiagnosed due to subtle symptoms or lack of awareness.  
This project applies multiple machine learning algorithms to predict ASD using questionnaire responses and demographic data.

---

## Objectives

- Build a machine learning model to classify adults as ASD or Non-ASD.  
- Compare multiple algorithms and determine the most effective one.  
- Preprocess and analyze the dataset to derive meaningful insights.  
- Develop a Flask-based web application for real-time predictions.

---

## Dataset

- **Source:** UCI Machine Learning Repository  
- **Name:** Autism Screening for Adults Dataset  
- **Rows:** 704  
- **Columns:** 21  
- **Target Variable:** Class/ASD (Yes/No)

**Key Features:**
- A1_Score to A10_Score – screening test scores  
- Age, Gender, Ethnicity, Jaundice, Autism (family history), Country of Residence, Relation, etc.

---

## Data Preprocessing

- Handled missing values and inconsistent entries.  
- Encoded categorical features using Label Encoding.  
- Removed irrelevant columns such as `age_desc` and `result`.  
- Balanced classes using SMOTE.  
- Applied StandardScaler for feature normalization.

---

## Models Implemented

1. Logistic Regression  
2. Decision Tree Classifier  
3. Support Vector Machine (SVM)  
4. Random Forest Classifier  
5. Gaussian Naive Bayes  

After hyperparameter tuning and performance evaluation, the **Random Forest Classifier** achieved the best results.

---

## Best Model: Random Forest Classifier

| Metric | Score |
|--------|--------|
| Accuracy | 95% |
| AUC Score | 0.9972 |
| Precision (ASD) | 0.84 |
| Recall (ASD) | 1.00 |
| F1-Score (ASD) | 0.91 |

---

## Feature Importance

Top predictive features identified:
- A9_Score  
- A5_Score  
- A6_Score  
- A3_Score  
- Age  
- Country of Residence  

These features contribute most significantly to the prediction of ASD likelihood.

---

## Insights

- Screening questions A5, A6, and A9 are the most indicative of ASD.  
- Demographic factors like age and country of residence moderately influence predictions.  
- The Random Forest model demonstrated strong generalization with minimal overfitting.

---

## Technologies Used

- Python  
- Pandas, NumPy, Matplotlib, Seaborn  
- Scikit-learn  
- Flask (for deployment)  
- HTML, CSS (for web interface)

---

## Deployment

A Flask web application was developed for end-user interaction.  
Users can input their responses and demographic information to receive an ASD prediction result in real-time.  
The trained model is saved as a `.pkl` file and integrated with the Flask backend.

---

## Future Scope

- Incorporate real-world clinical data for validation.  
- Develop a mobile version for easier accessibility.  
- Use explainable AI techniques (e.g., SHAP, LIME) for transparency.  
- Collaborate with mental health professionals for improved feature selection and accuracy.

---

## References

- UCI Machine Learning Repository  
- Research papers on ML-based Autism Spectrum Disorder prediction  
- Scikit-learn documentation

---

## Author

**Surya Teja Annam**  
B.Tech in Computer Science and Engineering  
SRM University - AP  
Under the supervision of **Mr. B. L. V. Siva Rama Krishna**, Assistant Professor  
