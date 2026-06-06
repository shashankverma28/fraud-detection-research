# Credit Card Fraud Detection Dataset – Exploratory Data Analysis Report

## 1. Dataset Overview

The Credit Card Fraud Detection dataset contains 284,807 transactions and 31 variables. The target variable is `Class`, where:

* Class = 0 indicates a legitimate transaction
* Class = 1 indicates a fraudulent transaction

The dataset contains 492 fraudulent transactions, corresponding to a fraud rate of approximately 0.1727%.

The variables `V1–V28` are PCA-transformed features used to preserve confidentiality, while `Time` and `Amount` retain their original interpretation.

The dataset spans approximately two days of transaction activity.

---

## 2. Data Quality Findings

### Missing Values

A complete missing-value analysis was performed using both `df.info()` and `df.isnull().sum()`.

Result:

* No missing values were detected in any feature.
* All 31 columns contain 284,807 non-null observations.

Therefore, no imputation strategy is required.

### Duplicate Rows

Duplicate analysis identified 1,081 duplicated observations.

Duplicate class distribution:

* Genuine transactions: 1,062
* Fraudulent transactions: 19

Fraud rate among duplicates:

* Approximately 1.76%

Overall fraud rate:

* Approximately 0.1727%

The fraud rate among duplicate observations is approximately ten times higher than the overall fraud rate, suggesting that duplicate observations may contain disproportionately more fraudulent behavior. Duplicate rows were retained for analysis.

---

## 3. Distribution Analysis

### Transaction Amount

The Amount variable exhibits strong positive skewness.

Summary statistics:

* Mean: 88.35
* Median: 22.00
* Maximum: 25,691.16

The large difference between the mean and median indicates a highly right-skewed distribution.

Histogram, KDE, and boxplot analysis revealed:

* Heavy right tail
* Large number of outliers
* Non-normal distribution

These findings suggest that future feature-engineering approaches such as logarithmic transformations may be beneficial.

### Transaction Time

The Time variable represents elapsed seconds since the first recorded transaction.

The distribution spans approximately two days and exhibits cyclical behavior consistent with human transaction activity.

Temporal transaction volume is not uniformly distributed throughout the observation period.

---

## 4. Fraud vs Genuine Transaction Analysis

### Transaction Amount

Fraudulent transactions:

* Mean Amount: 122.21
* Median Amount: 9.25

Legitimate transactions:

* Mean Amount: 88.29
* Median Amount: 22.00

Fraudulent transactions exhibit a higher mean amount but a lower median amount.

This suggests that fraud occurs across both low-value and moderate-value transactions and is not restricted to large purchases.

Transaction amount alone is insufficient for reliable fraud detection.

### Transaction Time

Fraud and legitimate transactions exhibit substantial overlap in their temporal distributions.

Minor differences exist, but Time appears to provide limited discriminatory power as a standalone feature.

### PCA Feature Analysis

The strongest visual separation between fraud and genuine transactions was observed for:

* V17
* V14
* V12
* V10

These features exhibit significantly less overlap between classes than either Amount or Time.

The distributions indicate that fraudulent transactions tend to occupy regions of feature space that are uncommon for legitimate transactions.

---

## 5. Correlation Findings

Correlation analysis was performed using Pearson correlation coefficients.

Strongest negative correlations with fraud:

| Feature | Correlation |
| ------- | ----------: |
| V17     |      -0.326 |
| V14     |      -0.303 |
| V12     |      -0.261 |
| V10     |      -0.217 |
| V16     |      -0.197 |
| V3      |      -0.193 |
| V7      |      -0.187 |

Strongest positive correlations with fraud:

| Feature | Correlation |
| ------- | ----------: |
| V11     |       0.155 |
| V4      |       0.133 |
| V2      |       0.091 |

The strongest fraud-related features identified through KDE analysis were also among the most highly correlated with the target variable, providing consistent evidence of their predictive utility.

### Multicollinearity

Correlation analysis among the strongest fraud-related features revealed near-zero pairwise correlations.

This is consistent with the orthogonality properties of PCA-transformed variables.

Multicollinearity does not appear to be a major concern among the most informative features.

---

## 6. Leakage Risk Assessment

Potential sources of leakage considered:

* Future transaction outcomes
* Chargeback information
* Post-investigation labels
* Features unavailable at transaction time

No obvious leakage variables were identified in the dataset.

However, the anonymized nature of PCA-transformed variables prevents complete verification of leakage risk.

Future modeling stages should continue to evaluate potential temporal leakage and data-splitting issues.

---

## 7. Research Questions

### Q1. Do fraud transactions have larger amounts?

Partially.

Fraudulent transactions have a higher mean amount but a lower median amount than legitimate transactions.

Fraud occurs across both low-value and moderate-value transactions.

### Q2. Do frauds occur at specific times?

Not strongly.

Fraud and legitimate transactions show substantial temporal overlap.

### Q3. Which features separate fraud best?

Based on KDE analysis, mean-difference analysis, and correlation analysis:

* V17
* V14
* V12
* V10

appear to be the strongest fraud-discriminating features.

### Q4. Which features appear least useful?

Based on current evidence:

* Time
* Amount

appear substantially weaker than the leading PCA features.

### Q5. Can suspicious patterns be visually identified?

Yes.

Several PCA-transformed variables exhibit clear separation between fraud and legitimate transactions.

These patterns suggest strong predictive potential.

---

## 8. Research Hypotheses

H1: Fraudulent transactions occupy distinct regions of PCA feature space.

H2: V17, V14, V12, and V10 are among the strongest predictive features for fraud classification.

H3: Amount alone provides limited fraud-detection capability.

H4: Combining multiple PCA features will substantially outperform any individual feature.

H5: Tree-based and ensemble models will outperform simple linear models on this dataset.

---

## 9. Future Experiments

Stage 3 will establish baseline fraud-detection models using:

* Logistic Regression
* Decision Trees
* Random Forest

Performance will be evaluated using:

* Precision
* Recall
* F1 Score
* PR-AUC
* ROC-AUC
* Matthews Correlation Coefficient

Future stages will investigate:

* SMOTE
* SMOTEENN
* Cost-sensitive learning
* Explainable AI
* Adversarial machine learning
* TRNG-based attack generation
* Robust fraud detection
