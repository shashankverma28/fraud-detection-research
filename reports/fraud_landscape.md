Types of Fraud

  - Credit Card & Transaction Fraud: Includes Card-Not-Present (CNP) Fraud (the most critical e-commerce risk using stolen details online) and Card-Present Fraud (physical retail exploitation using cloned/stolen cards).
  - Identity and Account-Level Fraud: Encompasses Account Takeover (ATO) (unauthorized access to existing accounts via credential stuffing or phishing) and Synthetic Identity Fraud (combining real and fabricated PII to manufacture entirely new, deceptive credit personas).
  - Systemic and Network-Level Fraud: Involves manipulation of financial infrastructure, such as Merchant Fraud (dissolving businesses before chargebacks hit) and Money Laundering (concealing illicit capital through complex account networks).

Why Fraud Detection is Difficult

Fraud detection is fundamentally an adversarial problem. Unlike stable machine learning classification tasks (e.g., distinguishing cats from dogs), fraud targets continuously observe system defenses and actively alter their characteristics to evade detection engines.

1. Class Imbalance

Real-world payment streams exhibit extreme class skewness, often running at a 0.1% fraud rate (e.g., 1,000 fraudulent transactions out of 1,000,000 total). Standard algorithms optimizing for raw accuracy fail completely by hardcoding a "legitimate" baseline prediction, which yields 99.9% accuracy but misses 100% of the actual risk.

2. Concept Drift

The statistical profiles of fraudulent actions migrate dynamically over non-stationary timelines. For instance, an operational shift can occur where historical large suspicious transactions morph into distributed networks of many small stealth transactions designed to sail right under deterministic high-risk rule boundaries.

3. Adversarial Behavior

Fraudsters explicitly probe defensive layers, identify mathematical decision thresholds (such as transaction amount caps), and deliberately execute structured evasion attacks—such as split-payment structures (₹9,900, ₹9,800)—to bypass fraud score thresholds. Maintaining pipeline robustness requires building models capable of handling tactical data manipulation.