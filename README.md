# Credit Card Default Analysis and Risk Scoring

This project analyzes credit card customer data to understand why borrowers default on their payments and builds a risk scoring model to predict future defaults.

The analysis is based on 30,000 credit card accounts from the UCI Credit Card dataset. All code and charts are in `notebook.ipynb`.

---

## Overview

When a bank issues credit cards to customers, some fail to repay their balances. This project addresses two practical business needs:
1. Identify warning signs: Determine which customer behaviors indicate that a borrower is about to miss payments.
2. Predict default risk: Score each customer with a probability of default so the bank can reduce credit lines or initiate early collections outreach.

---

## Dataset Summary

The dataset covers 30,000 credit card accounts:
- Total credit lines granted: NT$ 5.02 billion (average limit is around NT$ 167,000)
- Total active unpaid balance: NT$ 1.54 billion
- Default rate: 22.1% (6,636 accounts defaulted, 23,364 remained current)

Key attributes collected per borrower:
- Demographics: Age, gender, education level, and marital status.
- Credit limit: Total approved spending limit for the account.
- Repayment history: Monthly payment delay status across 6 billing cycles (on-time, 1 month late, 2 months late, etc.).
- Billed amounts and repayments: Statement balances and payments made each month.

---

## Key Exploratory Findings

### 1. The 60-Day Delinquency Cliff
Recent repayment status is the single strongest warning sign in the dataset:
- On-time payments: 12.8% default rate.
- 1 month late (30 days past due): 33.9% default rate.
- 2 months late (60 days past due): 69.1% default rate.

Once an account reaches 60 days past due, default risk more than doubles. Credit risk teams must trigger line reductions or payment restructuring during the 30-day window rather than waiting for 60 days.

### 2. Credit Limits and Default Likelihood
Customers with lower approved credit limits default at substantially higher rates:
- Credit limit under NT$ 50,000: 31.8% default rate.
- Credit limit between NT$ 100,000 and NT$ 200,000: 19.9% default rate.
- Credit limit above NT$ 500,000: 11.2% default rate.

Higher-limit accounts are roughly three times safer than entry-level cardholders.

### 3. Payment Habits
- Full-balance payers (paying 100% or more of the statement bill): 9.4% default rate.
- Minimum or non-payers (paying less than 5% of the statement bill): 26.9% default rate (2.86 times higher).

### 4. Demographics
- Education: Cardholders with graduate degrees default less (19.2%) than university graduates (23.7%) and high school graduates (25.2%).
- Age: Cardholders under 25 default at 27.2%, borrowers aged 25 to 34 have the lowest default rate at 20.3%, and risk increases again for borrowers aged 55 and older (26.7%).
- Gender: In this dataset, male cardholders default at 24.2% compared to 20.8% for female cardholders.

---

## How the Risk Model Works

### 1. Feature Engineering
Using raw monthly records, we created practical behavioral indicators:
- Credit card utilization: Ratio of current balance to approved credit limit (`UTIL_1` to `UTIL_6`).
- Delinquency frequency: Number of months out of the last 6 where payment was late (`NUM_DELINQ_MONTHS`).
- Delinquency severity: Maximum repayment delay status across the 6-month history (`MAX_DELINQ_6M`).
- Payment-to-bill ratio: Percentage of the monthly bill that the customer paid off (`AVG_PAY_TO_BILL`).
- Spending trend: Whether the customer's balance is growing or shrinking over time (`BILL_TREND`).

### 2. Model Selection
We trained a Logistic Regression model with L2 regularization to estimate default probabilities:
- It produces clear, understandable coefficients for credit underwriting committees.
- It outputs true posterior probabilities between 0% and 100%.
- It maintains steady predictions even when consecutive monthly billing amounts are correlated.

---

## Model Results and Key Risk Drivers

### Performance Metrics
- Discrimination (ROC-AUC): 0.7427 on the test set.
- Gini Coefficient: 48.54% (`Gini = 2 * AUC - 1`).
- Kolmogorov-Smirnov (KS) Statistic: 38.99% separation.

### Decision Cutoff Optimization
- Standard 50% cutoff: Catches only 30.1% of defaulters (fails to capture 70% of bad accounts due to class imbalance).
- Optimal 27.8% cutoff (Max KS): Detects 54.8% of all defaulters while maintaining an 84.2% specificity rate on good accounts.

### Main Risk Drivers
- Number of late payment months (`NUM_DELINQ_MONTHS`): Each additional late month increases default probability by an average of 6.8 percentage points.
- Delinquency severity (`MAX_DELINQ_6M`): Each tier jump in late payment severity adds roughly 2.9 percentage points to default risk.
- Granted credit limit (`LIMIT_BAL`): Higher credit limits act as a protective factor, reducing default probability by roughly 3.2 percentage points per standard deviation increase.

---

## Customer Risk Tiers and Loss Estimation

Customers were divided into 10 risk rating grades (Grade 1 being the safest, Grade 10 being the riskiest):
- Grade 1 (Safest): 6.5% default rate.
- Grade 5 (Average): 13.8% default rate.
- Grade 10 (Highest Risk): 64.6% default rate.

### Portfolio Expected Loss
Using standard banking loss estimation (`Expected Loss = Default Probability * Unpaid Balance * 45% Loss Given Default`):
- Total estimated active expected loss: NT$ 144.3 million across the portfolio.
- Tail Risk Concentration: The top 20% riskiest customers (Grades 9 and 10) account for 47.2% of all portfolio losses, despite holding less than 18% of the drawn credit balance.
- Business Recommendation: Applying tighter credit limit controls and early intervention on this top 20% group mitigates nearly half of all credit losses without disturbing the core 80% safe customer base.

---

