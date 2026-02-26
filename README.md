🩺 Diabetes Prediction using Machine Learning
📌 Project Overview

This project aims to predict diabetes status using the BRFSS 2015 Health Indicators Dataset. Multiple supervised machine learning algorithms were implemented and compared to identify the best-performing model for diabetes classification.

The goal is to build a reliable predictive model using health-related features.

📊 Dataset

Source: BRFSS 2015 Health Indicators

Target Variable: Diabetes_012

0 → No Diabetes

1 → Prediabetes

2 → Diabetes

Contains health-related features such as BMI, Age, HighBP, HighChol, etc.

⚙️ Technologies Used

Python

Pandas

NumPy

Scikit-learn

Matplotlib (optional for visualization)

🔎 Project Workflow
1️⃣ Data Preprocessing

Loaded dataset using Pandas

Checked for missing values

Separated features (X) and target (y)

Applied Stratified Train-Test Split

Used StandardScaler for feature scaling (required for SVM & KNN)

2️⃣ Models Implemented

Logistic Regression

K-Nearest Neighbors (KNN)

Support Vector Machine (SVM)

Random Forest (Best performing)

3️⃣ Model Evaluation

Models were evaluated using:

Accuracy Score

Precision

Recall

F1-Score

Confusion Matrix

Random Forest achieved the best overall performance.

📈 Results

Random Forest outperformed other models in terms of balanced accuracy and stability.

Feature scaling significantly improved performance for distance-based models (KNN, SVM).

🚀 How to Run the Project
# Clone repository
git clone https://github.com/your-username/diabetes-prediction.git

# Install dependencies
pip install -r requirements.txt

# Run notebook or script
python diabetes_model.py
📌 Key Learnings

Importance of feature scaling in distance-based algorithms

Handling class imbalance using stratified sampling

Comparing multiple models before selecting the best one

Understanding bias-variance tradeoff

📎 Future Improvements

Hyperparameter tuning

Cross-validation

Handling class imbalance using SMOTE

Deploying model using Flask or Streamlit
