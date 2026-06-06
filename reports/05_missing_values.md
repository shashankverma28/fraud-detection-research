## Data Quality Assessment

The Credit Card Fraud Detection dataset contains no missing values across any of its 31 features. All columns contain 284,807 non-null observations, indicating a complete dataset that does not require missing-value imputation.

Duplicate analysis identified 1,081 duplicated observations. Among these duplicates, 1,062 correspond to legitimate transactions and 19 correspond to fraudulent transactions.

Although duplicates are predominantly legitimate transactions, the fraud rate within duplicated observations (approximately 1.76%) is substantially higher than the overall dataset fraud rate (0.1727%). This suggests that duplicated observations may contain disproportionately more fraudulent activity and therefore should not be removed without further investigation.

For the purposes of exploratory analysis, duplicate observations will be retained. Their impact on model performance can be evaluated in later stages of the project.


## Summary Statistics Findings

The transaction amount variable exhibits substantial right skewness. The median transaction amount is 22, whereas the mean transaction amount is 88.35, indicating the presence of a relatively small number of very large transactions.

The maximum transaction amount is 25,691.16, which is more than one thousand times larger than the median transaction amount. This suggests a heavy-tailed distribution and the presence of extreme observations.

The dataset spans approximately two days of transaction activity based on the Time variable.

The target variable Class has a mean of 0.001727, corresponding to a fraud rate of approximately 0.1727%. This confirms the presence of severe class imbalance.


