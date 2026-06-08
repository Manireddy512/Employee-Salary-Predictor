# Employee Salary Prediction Using Machine Learning

## Overview

This project predicts employee salaries based on demographic, educational, and professional attributes using Machine Learning techniques. The objective is to analyze the factors influencing salaries and build a predictive model capable of estimating employee compensation accurately.

The project includes data preprocessing, exploratory data analysis, feature engineering, model training, and performance evaluation.

## Problem Statement

Employee salaries are influenced by multiple factors such as age, education, job role, and years of experience. Understanding these relationships can help organizations make informed compensation decisions and support workforce planning.

This project aims to:

* Analyze factors affecting employee salaries.
* Identify relationships between employee attributes and compensation.
* Build a predictive salary estimation model.
* Evaluate model performance using regression metrics.

## Dataset Features

| Feature          | Description                            |
| ---------------- | -------------------------------------- |
| Age              | Employee age                           |
| Gender           | Employee gender                        |
| Degree           | Educational qualification              |
| Job_Title        | Employee job designation               |
| Experience_years | Total years of professional experience |
| Salary           | Employee salary (Target Variable)      |

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-Learn

## Methodology

### Data Preprocessing

* Handling missing values
* Removing duplicate records
* Data cleaning and validation
* Feature encoding
* Feature scaling

### Exploratory Data Analysis

* Statistical analysis
* Correlation analysis
* Distribution visualization
* Feature relationship analysis

### Model Development

The project uses a Linear Regression model to learn the relationship between employee attributes and salary.

### Model Evaluation

The model is evaluated using:

* R² Score
* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)

## Results

The trained model successfully predicts employee salaries based on key employee characteristics.

The analysis highlights the impact of:

* Experience
* Education
* Job Title
* Age

on salary variations across employees.

## Key Learning Outcomes

* Data Cleaning and Preprocessing
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Regression Modeling
* Model Evaluation Techniques
* Salary Prediction Using Machine Learning

## Future Enhancements

* Compare multiple regression algorithms.
* Implement Random Forest Regressor and XGBoost Regressor.
* Perform hyperparameter tuning.
* Build an interactive salary prediction web application.
* Deploy the model using Streamlit or Flask.
* Incorporate additional employee and organizational factors for improved accuracy.
