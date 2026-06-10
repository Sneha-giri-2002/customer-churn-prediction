# Customer Churn Prediction and Analysis

## 📋 Project Overview
Developed an end-to-end **Customer Churn Prediction** system using the Telco Customer Churn dataset. The goal was to help a telecom company identify customers who are likely to leave so they can take proactive retention actions.

**Churn Rate in Dataset**: **26.54%** (significantly high for the telecom industry)

---

## 🛠️ Technologies Used
- **Language**: Python
- **Libraries**: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
- **Techniques**: Data Cleaning, EDA, Feature Engineering, One-Hot Encoding, Logistic Regression

---

## 📊 Key Insights from EDA
- Month-to-month contract customers churn at **42.71%** (very high)
- Fiber optic users churn at **41.89%**
- Customers who churn pay higher monthly charges on average (**$74.44** vs **$61.27**)
- New customers (low tenure) have the highest risk of churning

These insights highlight issues with **onboarding**, **pricing**, and **contract flexibility**.

---

## 🔧 Data Preprocessing
- Fixed incorrect data types (`TotalCharges`)
- Handled missing values in `TotalCharges` using business logic (new customers with `tenure = 0` → `TotalCharges = 0`)
- Converted target variable `Churn` to binary (0 = No, 1 = Yes)

---

## ⚙️ Feature Engineering
- Created binary features: `MonthToMonth`, `HasFiber`
- Created `TenureGroup` for better pattern recognition
- Applied **One-Hot Encoding** on all categorical variables
- Scaled numerical features using `StandardScaler`

---

## 🤖 Model Building
- **Algorithm**: Logistic Regression
- **Train-Test Split**: 80% training, 20% testing
- **Accuracy**: **82%**

### Model Performance
| Class | Precision | Recall | F1-Score |
|-------|-----------|--------|----------|
| 0 (No Churn) | 0.86     | 0.90  | 0.88    |
| 1 (Churn)    | 0.69     | 0.60  | 0.64    |

---

## 💡 Business Recommendations
1. **Improve Onboarding** for new customers (first 100 days)
2. **Incentivize longer contracts** to reduce month-to-month churn
3. **Review pricing** of Fiber optic plans to reduce bill shock
4. Use the model to proactively contact high-risk customers

---

## 🧠 What I Learned
- Importance of **business understanding** while doing data analysis
- How to clean real-world messy data
- Why Feature Engineering and proper preprocessing are crucial
- Difference between accuracy and business impact in imbalanced problems (churn prediction)

---

## 🚀 How to Run the Project
1. Clone the repository
2. Open the Jupyter Notebook
3. Run the cells step by step

---

**Status**: Completed (Core ML + Analysis)

**Note**: Focused on building strong fundamentals in data cleaning, EDA, and modeling rather than a dashboard.
