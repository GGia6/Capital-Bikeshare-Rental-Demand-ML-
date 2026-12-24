# Capital-Bikeshare-Rental-Demand-ML-
# Predicting Capital Bikeshare Rentals Using Machine Learning

## Project Overview

This project focuses on predicting hourly Capital Bikeshare rental counts using historical bike-sharing data and machine learning techniques. The primary objective was to develop models that improve upon an initial linear regression baseline while exploring the relationships between weather conditions, time-related variables, and bike rental demand.

The project was completed as part of STAT 4630: Machine Learning at the University of Virginia.

## Dataset

The dataset contains hourly Capital Bikeshare rental observations and includes the following variables:

- `date`: Date of observation
- `season`: Season of the year
- `year_index`: Year indicator
- `month`: Month of observation
- `hour`: Hour of the day
- `holiday`: Holiday indicator
- `weekday`: Day of the week
- `working_day`: Working day indicator
- `weather`: Weather conditions
- `temperature`: Temperature
- `feels_like`: Perceived temperature
- `humidity`: Relative humidity
- `wind_speed`: Wind speed
- `rental_count`: Total hourly bike rentals (response variable)

## Exploratory Data Analysis

Exploratory data analysis (EDA) was conducted to examine the relationships between hourly rental demand and the available predictors. Particular attention was given to temporal patterns, weather conditions, and potential nonlinear relationships that could influence rental activity.

The findings helped inform model selection and provided insight into opportunities to improve upon the initial linear regression approach.

## Modeling Approach

Several statistical and machine learning methods were explored and compared throughout the project.

**Models evaluated included:**

- **Linear Regression:** Established an initial baseline for predicting hourly rental demand.
- **Lasso Regression:** Applied regularization to examine predictor contributions and improve model performance.
- **Ridge Regression:** Used regularization to address model complexity and improve predictive performance.
- **Spline Regression:** Captured nonlinear relationships between predictors and rental demand.
- **Regression Trees:** Explored tree-based modeling and nonlinear predictor relationships.
- **Gradient Boosting:** Evaluated boosted regression trees using different learning rates, tree depths, and numbers of trees.
- **Neural Networks:** Explored nonlinear modeling through neural network architectures.
- **Ensemble Modeling:** Combined Ridge and Spline predictions to evaluate whether integrating different modeling approaches could improve predictive performance.

## Model Evaluation

Model performance was evaluated using Root Mean Squared Error (RMSE), with predictions assessed on the original rental count scale.

Model development involved comparing validation performance, exploring hyperparameter configurations, and evaluating combinations of model predictions.

The final modeling approach was selected based on predictive performance rather than model complexity alone.

## Tools & Technologies

- **R:** Statistical computing and machine learning
- **RStudio:** Development environment
- **R Markdown:** Reproducible analysis and project reporting
- **ggplot2:** Data visualization
- **dplyr:** Data manipulation
- **Machine Learning Techniques:** Regularization, splines, random forests, gradient boosting, neural networks, and ensemble modeling

## Key Takeaways

This project provided an opportunity to explore how different machine learning techniques capture patterns in real-world data. It emphasized the importance of exploratory data analysis, model comparison, hyperparameter tuning, and validation when developing predictive models.

One of the central findings was that combining different modeling approaches through ensemble methods offered an opportunity to improve predictive performance beyond relying on a single model.
