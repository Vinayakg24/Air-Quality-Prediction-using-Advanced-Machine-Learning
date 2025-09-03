# Air Quality Prediction using Advanced Machine Learning
## Project Overview
This project tackles the critical issue of air pollution in the Indo-Gangetic Plain (IGP) by predicting PM2.5 concentrations. Accurate forecasting is essential for public health warnings and effective environmental policymaking.

This repository contains a Jupyter Notebook that walks through the entire data science pipeline, from data cleaning and feature engineering to training advanced machine learning models and analyzing their performance.

## Key Objectives
1. Data Preprocessing: Handled missing values and prepared structured datasets from multiple monitoring stations.
2. Feature Engineering: Created time-based and meteorological features to capture pollution variability.
3. Predictive Modeling: Trained and compared the performance of Decision Tree, Random Forest, and XGBoost models to predict PM2.5 levels.
4. Feature Importance Analysis: Identified the most influential predictors driving PM2.5 concentrations.

## Key Insights
- Random Forest and XGBoost provided the best balance between training and testing performance, with several stations achieving a Test R² score greater than 0.6.
- The primary drivers of PM2.5 vary by location, but NO₂, barometric pressure, temperature, and historical PM2.5 values were consistently identified as top predictors.
- Decision Trees were prone to significant overfitting, highlighting the need for more robust ensemble methods.

## Technologies Used
- Python
- Pandas for data manipulation
- Scikit-learn for machine learning models (Decision Tree, Random Forest)
- XGBoost for gradient boosting
- Jupyter Notebook for analysis and documentation
