# Model Card: D2C Customer Churn Prediction Engine

## 1. Intended Use
* **Primary Objective:** Predicts whether a customer will churn (fail to make a purchase) in the subsequent 60-day testing window[cite: 2].
* **Target Users:** Marketing Ops, Customer CRM Retention Teams, and Support Leadership[cite: 2].
* **Downstream Actions:** Automated delivery of tailored retention campaigns and prioritizing high-risk, high-value accounts for direct support intervention[cite: 2].

## 2. Pre-Snapshot Training Data Structure
* **Input Sources:** Compiled using `rfm_modeling_snapshot.csv`, capturing data through the cutoff date of `2025-09-30`[cite: 1].
* **Key Feature Pillars:** Raw transactional RFM vectors, 30-day web application activity metrics, and 90-day support ticket logs[cite: 1].

## 3. Modeling Framework & Approach
* **Algorithm:** Random Forest Classifier wrapped inside a functional scikit-learn pipeline layout.
* **Hyperparameters:** `n_estimators=150`, `max_depth=10`, `class_weight='balanced'`, `random_state=42`.
* **Feature Processing:** Categorical values are hot-encoded; continuous variables are scaled using standard normalization vectors.

## 4. Evaluated Performance Metrics
* **Decision Threshold:** 0.2913 *(Aggressively optimized on validation set to maximize recall)*
* **ROC-AUC:** 0.8890
* **F1-Score:** 0.7861
* **Recall:** 94.05% (Successfully captures 158 out of 168 total churners)
* **Precision:** 67.52% (Accepts higher false-positive rates to defend user volumes)

## 5. Architectural Limitations & Edge Cases
* **Margin Erosion Risk:** The low threshold catches almost all churners but incurs 76 false positives, risking over-distribution of promotional discounts.
* **Static Context Restriction:** Dependent on a fixed data snapshot layout; performance may degrade if purchasing behaviors change over time[cite: 1, 2].

## 6. Ethical Considerations & Risks
* **Incentive Bias:** Avoid systematically excluding lower-tier profiles or specific regions from receiving support assistance based on lower historical monetary scores.
* **Privacy Controls:** Features must honor all regional privacy indicators. Do not process records if a customer revokes data consent[cite: 1].

## 7. Production Monitoring Requirements
* **Data Drift Detection:** Monitor monthly shifts in features like `recency_days` or `sessions_30d` using population stability checks[cite: 1].
* **Retraining Pipeline Triggers:** Force automated model updates every 60 days, or immediately if prediction precision drops below 60%.

## 8. Out-of-Scope Deployments
* **Unsupported Contexts:** Do not deploy this model to analyze B2B distributor behavior, or evaluate accounts during major holiday promotional weeks where sales patterns are heavily skewed[cite: 2].