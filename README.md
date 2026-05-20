# ChurnZero 26 — Banking Customer Churn Prediction
**Team Name:** mohan.vaanya 
**Members:** Vaanya Mohan
**Event:** ChurnZero 26 Data Science Hackathon  

---

## 🎯 Problem Statement
Predict whether a bank customer will churn (close account or go inactive)
using 97 features across 8 categories including customer profile,
transaction behaviour, digital engagement, and complaint history.

---

## 📁 Repository Structure
---

## 🔧 How to Reproduce (Step-by-Step)

### Step 1 — Open in Google Colab
Click here →
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

Or go to [colab.research.google.com](https://colab.research.google.com),
click **File → Open Notebook → GitHub**, paste this repo URL.

### Step 2 — Upload the Dataset
Upload these two files to your Google Drive in a folder called `ChurnZero`:
- `ChurnZero_Dataset_v1.csv` (training set — 8,101 rows)
- `ChurnZero_Test_v1.csv` (test set — 2,026 rows)

### Step 3 — Install Dependencies
Run the first cell in the notebook:
```bash
!pip install shap imbalanced-learn lightgbm xgboost -q
```

### Step 4 — Run All Cells
Go to **Runtime → Run All**  
Total runtime: approximately 5–8 minutes

---

## 📦 Dependencies
| Library | Version | Purpose |
|---|---|---|
| pandas | latest | Data manipulation |
| numpy | latest | Numerical operations |
| scikit-learn | latest | ML utilities & metrics |
| lightgbm | latest | Primary model |
| xgboost | latest | Comparison model |
| imbalanced-learn | latest | SMOTE for class imbalance |
| shap | latest | Feature importance |
| matplotlib | latest | Visualisation |
| seaborn | latest | Visualisation |

---

## 🧠 Approach Summary

### Feature Engineering
- 7 new features created: `balance_health_score`, `digital_engagement_score`,
`complaint_intensity`, `product_diversity`, `credit_stress_score`,
`loyalty_score`, `is_inactive`
- Missing values: numeric → median, categorical → mode
- Encoding: Label Encoding for categorical columns

### Handling Class Imbalance
- SMOTE applied on training data only (no leakage)

### Models Trained
- LightGBM ← Best model
- XGBoost
- Random Forest

### Best Model
| Metric | Score |
|---|---|
| PR-AUC | 0.XXXX |
| F1 Score | 0.XXXX |
| Optimal Threshold | 0.XX |

*(Replace X values with your actual scores from Step 5)*

---

## 💰 Business Cost Analysis
| Scenario | Cost |
|---|---|
| No model (miss all churners) | ₹XX,XX,XXX |
| With our model | ₹XX,XX,XXX |
| **Total Savings** | **₹XX,XX,XXX** |

*(Replace with your actual numbers from Step 5)*

---

## 📊 Evaluation Metric
Primary metric: **PR-AUC** (Precision-Recall AUC)  
Secondary metric: **F1 Score** on positive class  
Business cost: FN = ₹40,000 | FP = ₹500

---

## 📌 Submission Files
- ✅ `ChurnZero_YourTeamName_Predictions.csv`
- ✅ `ChurnZero_YourTeamName_Code.ipynb`
- ✅ Presentation (submitted via Unstop)
