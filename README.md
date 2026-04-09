# Suicide Rate Analysis & Prediction

## Overview
Analysis of global suicide rates from 1985 to 2016 using R. The project explores key factors contributing to suicide and builds predictive models to estimate suicide rates based on demographics and economic indicators.

## Dataset
Kaggle - Suicide Rates Overview (1985–2016): ~28,000 records across 101 countries with demographic, economic, and suicide data.

## Key Findings
- Males have significantly higher suicide rates than females
- The 75+ age group has the highest suicide rate
- Suicide rates peaked globally in 1995 and have been declining since
- Sex and age are the strongest predictors of suicide rates

## Approach
1. **Data Cleaning** — removed columns with 70%+ missing values, log-transformed skewed variables, removed outliers using Cook's Distance
2. **EDA** — visualized suicide trends by year, country, sex, age, and GDP per capita
3. **Modeling** — trained and compared Multiple Linear Regression, Decision Tree, and Random Forest
4. **Evaluation** — compared models using R², RMSE, MAE, and 10-fold cross-validation

## Model Performance
- Random Forest selected as best model with the highest R² and lowest error across both holdout and cross-validation

## Tools
R, ggplot2, dplyr, randomForest, rpart, caret

## Links
- [Kaggle Notebook](https://www.kaggle.com/code/souadm/suicide-rate-analysis-prediction/)
