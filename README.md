
# Customer Churn Prediction Using Machine Learning

This project focuses on predicting customer churn using Machine Learning techniques. It uses the IBM Telco Customer Churn dataset to identify customers who are likely to discontinue a company's services.

The project includes data cleaning, exploratory data analysis (EDA), feature engineering, categorical encoding, numerical feature scaling, and model training. Three machine learning algorithms were evaluated: Logistic Regression, Decision Tree, and Random Forest.

GridSearchCV was also applied to optimize the Logistic Regression model. The tuned model achieved an **F1-score of 61.29%** and a **recall of 77.69%** on the test dataset.

### Key Features
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Handling missing values and duplicate records
- Categorical feature encoding
- Numerical feature scaling
- Training and evaluating three machine learning models
- Model comparison using Accuracy, Precision, Recall, and F1-score
- Hyperparameter tuning using GridSearchCV
- Confusion matrix visualization
- Saving and loading the trained machine learning pipeline

### Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

### Best Model
**Tuned Logistic Regression**

- Accuracy: 74.02%
- Precision: 50.61%
- Recall: 77.69%
- F1-score: 61.29%

### Project Goal
The main goal is to help businesses identify customers who are likely to leave their services so they can take proactive steps to improve customer retention.

**Project developed as part of Task 02 of the Devixo Solutions AI/ML Internship Program.**
