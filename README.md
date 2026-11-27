# Customer Churn Prediction & Retention Analytics

## Project Overview

This project analyzes customer churn using exploratory data analysis and multiple machine learning classification techniques.

The goal is not only to predict which customers are at risk of leaving, but also to translate predictive results into actionable customer-retention and revenue-protection strategies.

The project combines statistical modeling, machine learning, model evaluation, customer segmentation, and business decision-making.

## Business Problem

Customer churn can directly affect recurring revenue and long-term customer value.

This project investigates:

- Which customer characteristics are associated with churn?
- Which customers have the highest risk of leaving?
- Which predictive model performs best?
- What factors are most useful for identifying churn risk?
- How can high-risk customers be targeted with retention strategies?
- What financial impact could customer retention efforts have?

## Tools & Technologies

- R
- R Markdown
- tidyverse
- dplyr
- ggplot2
- pROC
- e1071
- MASS
- Machine Learning
- Statistical Modeling
- Data Visualization

## Analytical Approach

### 1. Exploratory Data Analysis

Customer characteristics and service-related variables are explored to understand patterns associated with churn.

### 2. Data Preparation

The data is prepared for predictive modeling and divided into training and testing datasets.

### 3. Predictive Modeling

Multiple classification approaches are evaluated, including:

- Logistic Regression
- Naive Bayes
- Linear Discriminant Analysis (LDA)
- Quadratic Discriminant Analysis (QDA)
- Decision Tree
- Boosting

### 4. Model Evaluation

Models are compared using measures including:

- ROC curves
- Area Under the Curve (AUC)
- Classification accuracy
- Classification thresholds

## Model Results

Among the models evaluated, Logistic Regression produced the strongest overall performance.

- **Logistic Regression AUC:** 0.8588
- **Test Accuracy:** 81.12%

Naive Bayes also achieved 81.12% accuracy using its selected classification threshold.

## Business Insights

The analysis identifies several customer characteristics associated with churn behavior.

Examples highlighted in the analysis include:

- Customers with shorter tenure show greater churn risk.
- Month-to-month customers show substantially higher churn.
- Fiber optic customers exhibit higher churn.
- Customer service and billing characteristics contribute to churn patterns.

These results can help businesses prioritize customers for retention initiatives rather than applying the same strategy to the entire customer base.

## Customer Retention Strategy

The predictive analysis is extended into a business retention strategy.

High-risk customers can be targeted with approaches such as:

- Contract upgrade incentives
- Customer loyalty rewards
- Service-related offers
- Targeted customer support
- Retention programs based on customer characteristics

This connects predictive analytics with practical business decision-making.

## Skills Demonstrated

**R | Machine Learning | Predictive Analytics | Customer Analytics | Marketing Analytics | Statistical Modeling | Data Visualization | Model Evaluation | Business Analytics | Customer Retention**

## Repository Files

- `BAN614__Final-Project_Srinivas_Jashwanth.Rmd` - R Markdown source containing the analysis and modeling workflow.
- `BAN614__Final-Project_Srinivas_Jashwanth.html` - Rendered version of the completed analysis.
- `README.md` - Portfolio overview of the project.

## Portfolio Relevance

This project demonstrates the ability to move from exploratory analysis to predictive modeling and then translate model results into business recommendations.

It is particularly relevant to **Data Analyst, Marketing Analyst, and Business Analyst** roles because it combines technical analysis with customer behavior, retention strategy, and business decision-making.