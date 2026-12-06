# Customer Segmentation and Recommendation Model

## Project Overview

This project focuses on customer segmentation and churn-risk analysis using Python and Data Analytics techniques.

The objective is to group customers based on their behaviour and account characteristics, develop a transparent rule-based churn-risk scoring system, and generate actionable business recommendations to support customer retention.

## Objectives

- Analyze customer data and understand customer behaviour.
- Identify meaningful customer segments based on tenure.
- Develop an explainable rule-based churn-risk scoring model.
- Classify customers into Low, Medium, and High Risk categories.
- Generate customer-specific business recommendations.
- Visualize customer segments and churn distribution.

## Dataset Description

The project uses a customer churn dataset containing 15 customer records and 11 original attributes.

The dataset includes:

- CustomerID
- Gender
- Age
- TenureMonths
- SubscriptionType
- MonthlyCharges
- TotalCharges
- ContractType
- SupportTickets
- PaymentMethod
- Churn

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Implementation

### 1. Data Exploration

- Loaded and inspected the customer dataset.
- Examined numerical and categorical attributes.
- Checked missing values and duplicate records.
- Analyzed churn and subscription distributions.

### 2. Customer Segmentation

Customers were classified into three groups based on tenure:

| Segment | Tenure |
|---|---|
| New Customer | Below 12 months |
| Regular Customer | 12–23 months |
| Loyal Customer | 24 months or more |

### 3. Churn Risk Scoring

A transparent rule-based scoring system was implemented.

| Risk Factor | Points |
|---|---:|
| Month-to-Month Contract | 40 |
| Support Tickets ≥ 3 | 30 |
| Tenure Below 12 Months | 30 |

Risk classification:

- Low Risk: 0–30
- Medium Risk: 31–60
- High Risk: 61–100

### 4. Customer Recommendations

Recommendations were generated based on customer risk and segment:

- High Risk: Discounts and priority support.
- New Customers: Onboarding assistance and welcome offers.
- Regular Customers: Engagement offers and satisfaction monitoring.
- Loyal Customers: Loyalty rewards and exclusive benefits.

### 5. Data Visualization

Three visualizations were created:

1. Customer Segmentation Analysis
2. Customer Churn Risk Distribution
3. Actual Customer Churn Distribution

## Key Results

| Analysis | Result |
|---|---:|
| Total Customers | 15 |
| New Customers | 5 |
| Regular Customers | 5 |
| Loyal Customers | 5 |
| High-Risk Customers | 7 |
| Low-Risk Customers | 8 |
| Churned Customers | 7 |
| Non-Churned Customers | 8 |

## Project Deliverables

This repository contains:

1. `Customer_Segmentation_Recommendation.ipynb` – Python analysis notebook.
2. `customer_segments.csv` – Customer segmentation, risk scores and recommendations.
3. `recommendation_memo.pdf` – Business findings and recommendations.
4. `README.md` – Project documentation.

## Conclusion

The project successfully segments customers into meaningful groups and implements an explainable rule-based churn-risk scoring system.

The analysis provides useful insights into customer behaviour and supports targeted customer retention strategies.

**Note:** This project uses a small sample dataset of 15 customers. The rule-based risk scores are illustrative indicators and are not validated predictions of future customer churn.
