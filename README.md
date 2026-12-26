Customer Churn Prediction

End-to-end machine learning project to predict whether a bank customer will churn (leave the bank).

Project Overview
This project builds a complete classification pipeline to identify customers who are likely to leave. It includes data exploration, preprocessing, model training, evaluation, and feature importance analysis.

Dataset
- Bank Customer Churn dataset
- Features: Credit Score, Geography, Gender, Age, Tenure, Balance, Number of Products, etc.
- Target: Exited (1 = Churned, 0 = Stayed)

Steps Covered
1. Exploratory Data Analysis (EDA)
2. Data Cleaning & Preprocessing
3. Feature Encoding & Scaling
4. Model Training
   - Logistic Regression (baseline)
   - Random Forest Classifier
5. Model Evaluation (Accuracy, Classification Report, Confusion Matrix)


 Technologies Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

 How to Run
1. Open the notebook in Google Colab or Jupyter
2. Run all cells sequentially
3. The dataset is loaded automatically from a public source

 Results
- Random Forest generally performs better than Logistic Regression
- Important features: Age, Balance, Number of Products

