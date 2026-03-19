# 🏥 Medical Insurance Cost Prediction
📌 Project Overview

This project aims to predict medical insurance charges based on personal and health-related attributes using machine learning techniques. Insurance companies use such models to estimate the expected cost of coverage for individuals.

The model analyzes features like age, BMI, smoking status, and region to predict the insurance premium (charges).

This is a regression problem.

📊 Dataset

The dataset contains demographic and health-related information.

Features

age – Age of the individual

sex – Gender (male/female)

bmi – Body Mass Index

children – Number of dependents

smoker – Smoking status (yes/no)

region – Residential region

charges – Medical insurance cost (target variable)

🎯 Objective

Analyze factors affecting insurance charges

Perform data cleaning and preprocessing

Train machine learning regression models

Predict insurance costs accurately

🔍 Exploratory Data Analysis (EDA)

EDA steps performed:

Checked dataset structure (.info(), .describe())

Identified missing values and outliers

Analyzed feature distributions

Used heatmaps to study correlations

Visualized relationships (e.g., BMI vs charges)

⚙️ Data Preprocessing

Handled missing values (if any)

Encoded categorical variables using One-Hot Encoding

Scaled numerical features using StandardScaler

Split dataset into training and testing sets

🤖 Machine Learning Models

Models that can be used:

Linear Regression

Ridge Regression

Lasso Regression

Decision Tree Regressor

Random Forest Regressor

📈 Model Evaluation

The model performance is evaluated using:

Mean Absolute Error (MAE)

Mean Squared Error (MSE)

Root Mean Squared Error (RMSE)

R² Score

🛠️ Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn
