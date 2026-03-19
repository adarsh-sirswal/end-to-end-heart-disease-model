🫀 Heart Disease Prediction - Machine Learning Project
📌 Overview

This project focuses on building a Machine Learning model to predict the presence of heart disease using patient health data.
The goal wasn’t just to train a model, but to understand:
How features impact predictions.
How different models perform.
How tuning can push performance.

🚀 Key Highlights

Performed Exploratory Data Analysis (EDA) using correlation heatmaps
Compared multiple models:

Logistic Regression
Random Forest
K-Nearest Neighbors (KNN)

Achieved ~0.93 ROC-AUC score after optimization
Used RandomizedSearchCV + GridSearchCV for hyperparameter tuning
Analyzed feature importance to interpret model behavior

📊 Visualizations
🔹 Correlation Heatmap

Helped identify relationships between features
Highlighted important predictors like cp, thalach, and slope

🔹 Model Comparison Plot

Compared baseline performance of different models
Logistic Regression surprisingly performed the best

🔹 ROC Curve

Evaluated model performance beyond accuracy
Achieved strong class separation with AUC ≈ 0.93

🔹 Feature Importance

Identified key drivers of prediction
Helped understand why the model makes decisions

⚙️ Tech Stack

Python
Pandas, NumPy
Matplotlib, Seaborn
Scikit-learn

🧠 Workflow

Data Preprocessing
Handling missing values
Feature scaling
Train-test split

EDA
Correlation matrix
Feature distribution analysis
Model Training
Logistic Regression
Random Forest
KNN
Hyperparameter Tuning
RandomizedSearchCV → broad search
GridSearchCV → fine tuning
Evaluation
Accuracy
ROC-AUC Score

ROC Curve visualization

Feature Importance Analysis
