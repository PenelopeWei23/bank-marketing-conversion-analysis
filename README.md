#Customer Conversion Analysis for Bank Marketing Campaign

## 1. Project Overview
This project analyzes bank customer data to identify key drivers of conversion in a term deposit marketing campaign.

The objective is to:
- Understand which customer segments are more likely to convert
- Identify key features that influence conversion
- Provide actionable recommendations for campaign targeting

---

## 2. Dataset Description
The dataset contains customer-level information, including:
- Age
- Job
- Balance
- Housing loan
- Person loan
- Default status
- Response label (Target Variable)

---

## 3. Methodology

### 3.1 Data Processing
- Created target variable (conversion)
- Converted variables into appropriate formats
- Created grouped features:
  - Job_group (active / non-active / unknown)
  - Has debt (combined from housing and personal loan)

### 3.2 Exploratory Data Analysis (EDA)
- Calculated overall response rate
- Analyzed conversion distribution across:
  - Age
  - Job Group
  - Balance
  - Debt status
- Identified patterns related to high-conversion segments

### 3.3 Modeling
- Applied classification model (Logistic Regression)
- Evaluated model performance using AUC (Area Under Curve)
- Conducted feature ablation analysis to assess feature importance

---

## 4. Key results
- **Overall Conversion Rate: 47.38%**
- **The model achieves an AUC of 0.64**

### Key findings:
- Balance is the strongest driver. Customers with higher account balances show significantly higher conversion rates.
  ![Balance vs Conversion](images/balance_conversion.png)
- Debt status has a clear negative impact. Customers without debt (no housing or personal loans) are more likely to convert.
  ![Balance and Debt Heatmap](images/balance_debt_heatmap.png)
- Job group has a moderate effect. Non-active customers (e.g., students, retirees) tend to have higher conversion rates.
  ![Job group vs Conversion](images/job_group_conversion.png)
- Age shows a non-linear pattern, but its contribution to prediction is limited when used as a linear feature. 
  ![Age vs Conversion](images/age_conversion.png)

---

## 5. Model Summary
The model indicates that debt status is the most influential feature, with a significant drop in AUC when removed. Account balance also plays a key role, showing a consistent positive relationship with conversion. In contrast, age contributes relatively little to predictive performance when modelled as a linear variable, aligning with its non-linear (U-shaped) pattern observed in EDA.
| Feature Removed | AUC | AUC Drop |
|----------------|-----|----------|
| has_debt       | 0.606 | 0.037 |
| balance        | 0.632 | 0.011 |
| job_group      | 0.638 | 0.005 |
| age            | 0.640 | 0.003 |
Removing 'has_debt' leads to the largest drop in AUC, indicating it provides the strongest predictive signal. 

---

## 6. Business Recommendations
For future term deposit campaigns, customer targeting priority can be:
1. High-balance customers without debt
2. Medium-balance customers without debt, especially non-active groups
3. Low-balance or high-debt customers (lower priority)
This strategy can improve campaign efficiency by focusing on high-conversion segments.

---

## 7. Limitations
- The dataset is based on a past marketing campaign and may not fully represent future customer behavior.
- The model uses limited features and does not include detailed financial or behavioral data.
- The 'duration' feature was excluded to avoid data leakage, which may limit predictive performance.
- Some variables (e.g., default) are highly imbalanced and were not included in the final report. 
- This analysis focuses on customer characteristics rather than campaign execution variables.

---

## 8. Future Improvements
- Incorporate campaign-related features (e.g., contact frequency, previous outcome) to evaluate marketing strategy effectiveness.
- Explore non-linear models (e.g., tree-based models) to better capture complex relationships.
- Include richer customer financial data (e.g., investment behavior) to improve prediction accuracy.

---
























