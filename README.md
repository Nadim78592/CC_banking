# Credit Card Fraud Analysis Using Python

## Project Overview

Credit card fraud is a major challenge for banks and financial institutions. Identifying suspicious transaction patterns helps financial institutions understand fraud exposure and improve transaction monitoring strategies.

In this project, I analysed over **1.29 million credit card transactions** using Python to identify fraudulent transaction patterns, examine financial losses and understand how fraud varies across transaction categories, customer age groups, merchants, locations and time periods.

The project focuses on Exploratory Data Analysis (EDA), data cleaning, fraud pattern identification and data validation.

## Project Objectives

- Analyse credit card transactions and identify fraudulent activities.
- Measure the financial impact of fraudulent transactions.
- Identify transaction categories and merchants with higher fraud rates.
- Examine fraud patterns across customer age groups, states, days and hours.
- Validate aggregated results against the original transaction data.

## Dataset Overview

| Description | Value |
|---|---:|
| Total Transactions | 1,296,675 |
| Total Columns | 23 |
| Unique Card Numbers | 983 |
| Fraudulent Transactions | 7,506 |
| Legitimate Transactions | 1,289,169 |
| Total Transaction Amount | $91,222,428.90 |
| Total Fraud Amount | $3,988,088.61 |

**Target Variable:**
- `is_fraud = 0`: Legitimate transaction
- `is_fraud = 1`: Fraudulent transaction

## Tools & Technologies

- **Python:** Main programming language
- **Pandas:** Data cleaning, transformation and aggregation
- **NumPy:** Numerical operations
- **Matplotlib:** Data visualisation
- **Jupyter Notebook:** Analysis and documentation

## Data Cleaning & Preparation

The following data preparation steps were performed:

- Removed the unnecessary `Unnamed: 0` column.
- Converted transaction date and date of birth columns into datetime format.
- Converted card numbers and merchant ZIP codes into string data types.
- Identified missing values in `merch_zipcode` (195,973 records, approximately 15.11%).
- Retained records with missing merchant ZIP codes to avoid losing other useful transaction information.
- Checked for duplicate records and duplicate transaction IDs. No duplicates were found.
- Examined categorical values and fraud labels for consistency.
- Created additional variables such as customer age, age group, transaction hour, day and month.

## Exploratory Data Analysis

The analysis covered the following areas:

1. **Overall Fraud Analysis:** Compared fraudulent and legitimate transactions and measured the total financial impact.

2. **Category Analysis:** Examined fraud count, total fraud amount and fraud rate across transaction categories.

3. **Merchant Analysis:** Identified merchants with higher fraud counts, amounts and observed fraud rates.

4. **Age Group Analysis:** Examined fraud distribution and fraud rates across customer age groups.

5. **Time-Based Analysis:** Analysed fraud patterns by transaction hour, day of the week and month.

6. **State Analysis:** Compared fraud counts and rates across different states.

7. **Card-Level Analysis:** Examined transaction-level fraud distribution across card identifiers.

## Key Findings & Business Insights

### 1. Overall Fraud Distribution

- Out of 1,296,675 transactions, 7,506 were fraudulent.
- Fraud represented only **0.58%** of total transactions.
- The total value of fraudulent transactions was approximately **$3.99 million**.
- The average fraudulent transaction amount was $531.32, compared with $67.67 for legitimate transactions.

### 2. Category-Wise Analysis

- `grocery_pos` recorded the highest fraud count with 1,743 transactions.
- `shopping_net` recorded the highest total fraud amount of approximately **$1.71 million**.
- `shopping_net` also had the highest observed fraud rate of **1.76%**.

### 3. Age Group Analysis

- The 46–60 age group recorded the highest fraud count with 2,175 transactions.
- The 60+ age group recorded the highest observed fraud rate of 0.74%.
- The highest fraud count and highest fraud rate occurred in different age groups.

### 4. Time-Based Analysis

- 10 PM recorded the highest hourly fraud count and fraud rate, with a fraud rate of 2.88%.
- Friday recorded the highest daily fraud rate at 0.71%.
- Saturday recorded the highest fraud count with 1,227 transactions.
- February recorded the highest monthly fraud rate at 0.87%.
- March recorded the highest monthly fraud count with 938 transactions.

### 5. Merchant Analysis

- Rau and Sons recorded the highest fraud count with 49 transactions.
- Kozey-Boehm recorded the highest fraud amount among the top merchants analysed, at $48,189.98.
- Kozey-Boehm also recorded the highest observed merchant fraud rate of 2.57%.

## Data Validation

To check the consistency of the analysis, I compared the aggregated monthly results with the original transaction-level data.

**Fraud transaction count validation:**

- Total fraud transactions in the original dataset: 7,506
- Sum of monthly fraud transactions: 7,506

**Fraud amount validation:**

- Total fraud amount in the original dataset: $3,988,088.61
- Sum of monthly fraud amounts: $3,988,088.61

Both comparisons matched successfully, confirming that the monthly aggregations reconciled with the overall fraud totals.

## Business Recommendations

Based on the observed patterns:

- Strengthen transaction monitoring for categories showing higher observed fraud rates.
- Review unusual transaction activity during higher-risk hours.
- Monitor merchants with consistently elevated fraud rates.
- Use transaction amount, frequency and spending behaviour together when identifying potentially suspicious activity.
- Avoid relying on a single factor, such as customer age, merchant or transaction time, to classify a transaction as fraudulent.

## Conclusion

This project helped me understand how Python can be used to analyse large-scale credit card transaction data and identify patterns associated with fraudulent activities.

The analysis highlighted differences between fraud counts, fraud rates and financial exposure across categories, merchants, customer age groups and transaction periods.

It also reinforced the importance of data validation when preparing analytical reports for banking and financial-services decision-making.

**Note:** This project is based on historical transaction analysis and exploratory data analysis. It does not include a machine learning model for real-time fraud prediction. Observed patterns indicate associations in the dataset and do not establish causation.

## Skills Demonstrated

Python | Pandas | NumPy | Matplotlib | Data Cleaning | Exploratory Data Analysis | Data Aggregation | Fraud Analysis | Risk Analysis | Data Validation
