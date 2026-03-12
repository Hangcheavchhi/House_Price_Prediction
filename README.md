# House Price Prediction
Project Overview

This project aims to predict residential house prices using machine learning techniques. The workflow includes data preprocessing, feature transformation, model training, hyperparameter tuning, and evaluation using cross-validation.

Several regression models were tested to identify the best-performing model for predicting house prices.

# Dataset Information

The dataset contains information about residential homes and their characteristics. These features are used to predict the SalePrice of each property.

Target Variable

SalePrice – The final selling price of the house.

Example Features

LotArea – Lot size in square feet

OverallQual – Overall material and finish quality

YearBuilt – Original construction year

TotalBsmtSF – Total basement area

GrLivArea – Above ground living area

GarageCars – Garage capacity

To improve model performance, the SalePrice variable was log-transformed to reduce skewness.

# Methodology

The following steps were performed in this project:

Data Preprocessing

Handling missing values

Feature encoding for categorical variables

Feature Transformation

Log transformation applied to the target variable (SalePrice)

Model Training

Linear Regression

Lasso Regression

Random Forest

XGBoost

Model Evaluation

Cross-validation

Root Mean Squared Error (RMSE)

# Model Performance

Model	RMSE

Linear Regression	0.1333


Random Forest	0.1427

XGBoost	0.1194

Lasso Regression achieved the lowest RMSE, indicating the best predictive performance among the tested models.

# Final Results

The final Lasso Regression model achieved a test RMSE of $20,057, demonstrating strong predictive performance while maintaining model simplicity and interpretability.

# Tools & Libraries

Python

Pandas

NumPy

Matplotlib / Seaborn

Scikit-learn

XGBoost