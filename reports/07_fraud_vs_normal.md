## Fraud versus Genuine Transaction Amount Analysis

Comparison of transaction amounts reveals substantial overlap between fraudulent and legitimate transactions.

Fraudulent transactions exhibit a higher mean transaction amount (122.21) than legitimate transactions (88.29). However, the median fraudulent transaction amount (9.25) is substantially lower than the median legitimate transaction amount (22.00).

This indicates that fraudulent activity is not exclusively associated with high-value transactions. Instead, the fraud distribution appears to contain both very small and moderately large transactions, consistent with behaviors such as card testing attacks and low-value validation purchases.

The considerable overlap between fraud and legitimate transaction amounts suggests that transaction amount alone is insufficient for reliable fraud detection and should be combined with additional features.

The fraud and genuine transaction time distributions exhibit substantial overlap. While minor differences are observable, temporal information alone is unlikely to provide strong discriminatory power. However, Time may contribute useful information when combined with other features in a multivariate model.

Among the examined features, V14 exhibits substantially greater separation between fraudulent and legitimate transactions than either Amount or Time. Fraudulent transactions are concentrated at strongly negative V14 values, whereas legitimate transactions are centered near zero. This suggests that V14 is a highly informative predictor for fraud detection.

Several PCA-transformed features, particularly V10, V12, V14, and V17, exhibit substantial distributional separation between fraudulent and legitimate transactions. These features show considerably less overlap than Amount or Time and therefore appear to contain significant predictive information for fraud detection.