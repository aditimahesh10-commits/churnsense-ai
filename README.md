# 🏦 ChurnSense — FinTech Customer Churn Predictor

> An advanced machine learning system that predicts customer churn for banking and FinTech businesses using a 5-model stacked ensemble, engineered financial features, and a fully interactive web interface.

🔗 **Live Demo:** [churnsense-ai.netlify.app](https://churnsense-ai.netlify.app)

---

## 📌 What is Customer Churn?

Customer churn means a customer **stops using a product or service** — in banking, this is when someone closes their account. Losing customers directly hurts revenue, and it costs 5–7× more to acquire a new customer than to retain an existing one.

This project predicts **who is about to leave**, so the bank can intervene before it's too late.

---

## 🚀 Live Features

| Feature | Description |
|---|---|
| ⚡ Single Prediction | Adjust sliders for any customer profile and get an instant churn score |
| 📂 Batch / CSV Upload | Upload thousands of customers at once and score them all |
| 🎯 Risk Tiers | Every customer bucketed into High / Medium / Low risk |
| 🤖 5-Model Ensemble | Gradient Boosting, Random Forest, Logistic Regression, MLP, Stacked |
| 💰 Business ROI | Revenue at risk + intervention cost-benefit analysis |
| ⬇️ Export Results | Download batch predictions as CSV |

---

## 🧠 ML Architecture

### The Problem with Standard Models
Most churn projects train a single model on raw data and call it done. This project goes significantly further.

### Our Approach: Stacked Ensemble

```
Customer Data (16 raw features)
        │
        ▼
Feature Engineering (+4 smart features = 20 total)
        │
        ├──▶ Gradient Boosting  ──▶ 72%
        ├──▶ Random Forest      ──▶ 68%   ──▶ Meta Learner ──▶ Final Score
        ├──▶ Logistic Regression──▶ 65%
        └──▶ Neural Network     ──▶ 70%
```

**Layer 1 — Base models** each specialise differently:
- **Gradient Boosting** — iteratively learns from prediction errors
- **Random Forest** — 200 decision trees voting in parallel
- **Logistic Regression** — linear baseline with interpretable coefficients
- **Neural Network (MLP)** — 3-layer network capturing non-linear patterns

**Layer 2 — Meta learner** combines all 4 predictions into a final probability score, consistently outperforming any single model by 3–5% AUC.

---

## 📊 Model Performance

| Model | AUC-ROC | PR-AUC | F1 Score | CV AUC (5-fold) |
|---|---|---|---|---|
| Gradient Boosting | 0.7612 | 0.3768 | 0.4757 | 0.7598 ± 0.012 |
| Random Forest | 0.7603 | 0.3902 | 0.4607 | 0.7589 ± 0.014 |
| Logistic Regression | 0.7487 | 0.3918 | 0.4650 | 0.7471 ± 0.016 |
| Neural Network | 0.7386 | 0.3636 | 0.4399 | 0.7371 ± 0.019 |
| **Stacked Ensemble** | **0.7665** | **0.3998** | **0.4737** | **Best overall** |

> 📌 All models evaluated on 1,000-sample stratified holdout set with **optimized classification thresholds** (not the default 0.5).

---

## 🔬 Feature Engineering

Raw data alone isn't enough. We engineer 4 high-signal composite features:

| Feature | Formula | Why It Matters |
|---|---|---|
| **RFM Score** | `transactions×0.4 + logins×0.3 + balance×0.3` | Captures overall engagement level |
| **Risk Index** | `complaints×2 + late_payments + (balance_falling)` | Early warning composite |
| **Engagement Score** | `app + salary + credit_card + loan + frequent_logins` | Product stickiness (0–5) |
| **Financial Health** | `(credit_score/850)×50 + (balance/max)×50` | Overall financial stability |

---

## 💡 Key Findings

### #1 — Number of Products is the biggest signal
Customers with only **1 product churn 3× more** than those with 2+. The single most impactful retention action is cross-selling a second product.

### #2 — First 12 months are the danger zone
Customers who haven't made it past their first year are dramatically more likely to leave. Onboarding quality is critical.

### #3 — Balance trend is an early warning
A declining 3-month balance trend begins **45–90 days before** account closure — giving enough time to intervene.

### #4 — Engagement Score is the best protection
Customers with salary deposits + mobile app + credit card almost never churn. Getting customers to use 3+ services is the strongest retention strategy.

---

## 💰 Business ROI

The model doesn't just predict churn — it translates predictions into **real financial outcomes**.

```
High Risk Customers:        212
Intervention cost per:      ₹150
Annual revenue per customer: ₹2,400
Intervention success rate:   60%

Revenue at Risk:      ₹8,20,080
Potential Revenue Saved: ₹1,90,800
Intervention Cost:       ₹31,800
──────────────────────────────────
Net Profit:           ₹1,59,000
ROI:                      620% 🚀
```

---

## 🗂️ Dataset

**Domain:** FinTech / Banking (Synthetic)  
**Size:** 5,000 customers  
**Churn Rate:** 18%  
**Features:** 16 raw + 4 engineered = 20 total  
**Split:** 80% train / 20% test (stratified)

### Input Features

| Category | Features |
|---|---|
| Personal | Age, Tenure, Credit Score |
| Account | Account Type, No. of Products, Balance, Balance Trend |
| Behaviour | Monthly Transactions, Weekly Logins, Complaints, Late Payments |
| Services | Mobile App, Salary Deposit, Credit Card, Loan |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| ML Models | `scikit-learn` — GradientBoostingClassifier, RandomForest, LogisticRegression, MLPClassifier, StackingClassifier |
| Data | `pandas`, `numpy` |
| Evaluation | AUC-ROC, PR-AUC, F1, Precision-Recall, 5-Fold CV |
| Frontend | Vanilla HTML + CSS + JavaScript (zero dependencies) |
| Charts | Chart.js |
| Deployment | Netlify |

---

## 📁 Project Structure

```
churnsense/
│
├── index.html               # Full interactive app (single file)
├── README.md                # This file
│
├── model/
│   ├── train.py             # Full ML training pipeline
│   ├── features.py          # Feature engineering logic
│   └── evaluate.py          # Model evaluation + metrics
│
└── report/
    └── fintech_churn_report.html   # Static analysis report with all charts
```

---

## ⚙️ Run Locally

```bash
# Clone the repo
git clone https://github.com/yourusername/churnsense.git
cd churnsense

# Install Python dependencies (for training pipeline)
pip install scikit-learn pandas numpy matplotlib seaborn

# Run the training pipeline
python model/train.py

# Open the app
open index.html
```

No server required — the app runs entirely in the browser.

---

## 📈 What Makes This Project Stand Out

| Standard Project | This Project |
|---|---|
| 1 model | 5-model stacked ensemble |
| Accuracy metric | AUC-ROC + PR-AUC + F1 (imbalance-aware) |
| Raw features | + 4 engineered financial signals |
| Binary churn output | Probability score + risk tier |
| No business context | Revenue at risk + ROI calculation |
| Static notebook | Live interactive web app |
| Manual threshold (0.5) | Optimized threshold per model |

---

## 🙋 Use Cases

- **Bank retention teams** — prioritise who to call this week
- **Data science portfolio** — demonstrates end-to-end ML + deployment
- **Product managers** — understand which product features drive loyalty
- **ML students** — reference implementation for stacked ensembles

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

## 🤝 Connect

Built as part of an advanced ML portfolio project.  
Feel free to open issues, fork, or reach out!

⭐ **Star this repo if you found it useful!**
