
# Phishing Website Detector (ML + Cybersecurity)

Binary classification pipeline comparing **Logistic Regression** (baseline) and **Random Forest** on the UCI Phishing Websites dataset (11,055 websites, 30 security features).

## Results (80/20 Stratified Test Split — 2,211 websites)
- **Random Forest Accuracy:** 97.42% (2,154 / 2,211)
- **Phishing Class (0):** Precision 0.98 | Recall 0.96 | F1 0.97
- **Legitimate Class (1):** Precision 0.97 | Recall 0.98 | F1 0.98
- **Error Breakdown:** 36 False Negatives (missed phishing), 21 False Positives (safe sites flagged)

## Key Insights
The most influential detection features were `sslfinal_state` and `url_of_anchor`, followed by `web_traffic` and `having_sub_domain`.

## Tech Stack
Python, Pandas, Scikit-learn, Matplotlib, Google Colab

## Next Steps
- Evaluate cross-dataset generalization on newer phishing datasets (e.g., PhiUSIIL 2024)
- Compare with Gradient Boosting (XGBoost/LightGBM) and a PyTorch MLP baseline
## Model Comparison (80/20 Stratified Test Split — 2,211 websites)
| Model | Accuracy | Phishing F1 | Legitimate F1 |
| :--- | :---: | :---: | :---: |
| Logistic Regression (Baseline) | ~92% | — | — |
| PyTorch MLP (3-layer, 25 epochs) | **96.16%** | 0.96 | 0.97 |
| Random Forest (200 trees) | **97.42%** | 0.97 | 0.98 |
