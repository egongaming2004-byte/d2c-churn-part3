# Churn Error Analysis & Performance Audit Report

## 1. High-Level Performance Metrics Overview
* **Selected Decision Threshold:** 0.2913
* **False Positives (FP):** 76 users
* **False Negatives (FN):** 10 users

## 2. Business Risk Trade-offs & Economic Impacts

* **False Positives (Type I Error):** System flags an active, healthy customer as a churn risk.
  * *Business Risk:* Financial margin dilution. Because the decision threshold was intentionally set low to catch maximum churners, we have a higher false positive rate (76 users). The core business risk here is over-allocating promotional marketing budgets or offering unnecessary margin-eroding discounts to customers who would have remained loyal naturally.
* **False Negatives (Type II Error):** System flags an actively deteriorating account as completely safe.
  * *Business Risk:* Absolute customer attrition. With only 10 false negatives, this risk is heavily mitigated. However, for these 10 users, the business fails to intervene entirely, allowing valuable accounts to slip away silently to competitor brands, resulting in permanent Lifetime Value (LTV) destruction.

---

## 3. Case-by-Case Profile Review Register

### False Positive Cases (Predicted Churn, Actually Retained)
1. **CUST00024**
   * **Metrics:** Recency: 4 days, Frequency: 1, Monetary: ₹481.35, Support Tickets: 0, Last Visit: 0 days ago.
   * **Interpretation:** This customer is highly recent but has low overall transaction velocity. The low decision threshold flagged them as a risk, but their active digital presence kept them retained.
2. **CUST00030**
   * **Metrics:** Recency: 5 days, Frequency: 5, Monetary: ₹2,819.98, Support Tickets: 2, Last Visit: 3 days ago.
   * **Interpretation:** A high-value champion profile flagged by the model due to an uptick in support tickets (2 in the last 90 days), triggering a defensive risk alert even though they had no intention of leaving.
3. **CUST00032**
   * **Metrics:** Recency: 33 days, Frequency: 1, Monetary: ₹694.18, Support Tickets: 0, Last Visit: 13 days ago.
   * **Interpretation:** Borderline core behavior metrics. A 33-day purchase gap combined with single-order dependency looked like onboarding drop-off to the algorithm, but the user naturally stabilized.
4. **CUST00043**
   * **Metrics:** Recency: 24 days, Frequency: 1, Monetary: ₹363.01, Support Tickets: 0, Last Visit: 0 days ago.
   * **Interpretation:** Flagged due to minimal transaction history over a 180-day window. The model treated low purchase density as an exit indicator, ignoring the recent web login.
5. **CUST00044**
   * **Metrics:** Recency: 72 days, Frequency: 1, Monetary: ₹899.51, Support Tickets: 0, Last Visit: 10 days ago.
   * **Interpretation:** High transactional recency gap (72 days). The long duration since the last check-out matched the model's churn signature, but the customer remains open to the brand.

### False Negative Cases (Predicted Safe, Actually Churned)
6. **CUST00016**
   * **Metrics:** Recency: 215 days, Frequency: 0, Monetary: ₹0.00, Support Tickets: 0, Last Visit: 32 days ago.
   * **Interpretation:** Slipped through as a false negative due to zero activity profile baselines. This account experienced early structural attrition that the model failed to flag in time.
7. **CUST00018**
   * **Metrics:** Recency: 111 days, Frequency: 1, Monetary: ₹329.21, Support Tickets: 0, Last Visit: 37 days ago.
   * **Interpretation:** Slipped through because the historical data lacked strong active friction signals like returns or support complaints, resulting in silent attrition.
8. **CUST00025**
   * **Metrics:** Recency: 165 days, Frequency: 1, Monetary: ₹517.97, Support Tickets: 0, Last Visit: 29 days ago.
   * **Interpretation:** Long-term dormancy that missed classification triggers because the account profile looked completely static rather than actively degrading.
9. **CUST00067**
   * **Metrics:** Recency: 63 days, Frequency: 2, Monetary: ₹1,246.44, Support Tickets: 1, Last Visit: 5 days ago.
   * **Interpretation:** The model was deceived by the highly recent digital app visit (5 days ago) and assumed active interest, failing to realize the user was logging in to evaluate alternative options before abandoning.
10. **CUST00082**
    * **Metrics:** Recency: 254 days, Frequency: 0, Monetary: ₹0.00, Support Tickets: 0, Last Visit: 44 days ago.
    * **Interpretation:** Extreme dormancy profile where the lack of recent interaction tokens left the model with insufficient variance to flag active churn behavior accurately.