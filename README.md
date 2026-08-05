# Churn Prediction Analysis

## Overview

This project focuses on predicting customer churn for a retail bank using a dataset of customer attributes. The analysis includes data exploration, preprocessing, feature engineering, scaling, and a reproducible split into training and test sets to support model development and evaluation.

## Tools and Methodology

Tools used: Python, Pandas, Matplotlib, Seaborn, and scikit-learn.

Procedure:
- Compute descriptive statistics for the dataset
- Perform data preprocessing and feature engineering
- Standardize numerical predictors
- Split the data into training and test sets (including stratified sampling)
- Explore distributions and relationships among features
- Store the processed datasets for subsequent modeling

## Descriptive Statistics

The dataset initially contained 10,000 observations and 11 variables after removal of irrelevant columns. Descriptive statistics were computed to summarize central tendency, dispersion, and the presence of outliers for numerical variables.

## Data Preprocessing

Missing values
- No missing values were present in the dataset.

Feature engineering
- The gender variable was converted to a binary indicator.
- The geographic variable (country) was transformed into dummy variables.
- A new binary feature, ZeroBalance, was created to indicate customers with a zero account balance.

Scaling
- StandardScaler was applied to standardize numerical predictor variables prior to modeling.

## Data Splitting

Random sampling
- An initial random split into training and test sets produced uneven distributions of the target variable across the sets.

Stratified sampling
- StratifiedShuffleSplit was employed to ensure that the training and test sets have representative distributions of the churn outcome.

## Data Exploration

Churn distribution
- Approximately 20% of customers in the dataset experienced churn.

Geographic and demographic insights
- The largest proportion of customers are located in France.
- Customers from Germany exhibited a higher propensity to churn in the exploratory analysis.
- Gender distribution is approximately balanced, with a marginally higher churn rate observed among female customers.
- The majority of customers possess a credit card.
- The dataset contains a near-even split between active and inactive members; active members demonstrated a lower likelihood of churn.

Visualizations
- Bar charts were used to illustrate churn distribution by geography, gender, and credit card ownership.
- Histograms and distribution plots were used to examine numerical features.

## Data Storage

The preprocessed datasets were saved as CSV files for reproducibility and future modeling steps:
- Xtrain.csv
- Xtest.csv
- ytrain.csv
- ytest.csv

## Conclusion

The exploratory data analysis and preprocessing steps provide a robust foundation for developing predictive models to identify customers at risk of attrition. The data has been prepared, standardized, and partitioned to support model training, validation, and evaluation in subsequent tasks.
