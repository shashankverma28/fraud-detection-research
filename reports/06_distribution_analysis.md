## Transaction Amount Distribution

The transaction amount variable exhibits substantial positive skewness and a pronounced heavy right tail. The majority of transactions occur at relatively small amounts, while a small subset of transactions have exceptionally large values.

Boxplot analysis reveals a large number of observations classified as statistical outliers. However, these observations should not be removed automatically because anomalous behavior may represent fraudulent activity rather than data errors.

The distribution is clearly non-normal, suggesting that future feature engineering techniques such as logarithmic transformations may be beneficial.

The Time variable represents elapsed seconds since the first recorded transaction and spans approximately two days of activity. The transaction volume exhibits clear temporal variation and appears to follow repeated cyclical patterns, likely reflecting daily human transaction behavior. However, class-specific analysis is required to determine whether fraudulent transactions exhibit distinct temporal characteristics.