# 💳 Credit Card Fraud Detection

## 📌 Overview
This project focuses on detecting fraudulent credit card transactions using machine learning techniques. The dataset is highly imbalanced, with only ~0.17% fraud cases, making it a challenging classification problem.

---

## 🎯 Objectives
- Handle imbalanced data using SMOTE
- Train and compare multiple classification models
- Evaluate models using precision, recall, F1-score, and ROC-AUC
- Optimize decision threshold for real-world performance
- Generate business insights from model predictions

---

## 🛠️ Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost
- SMOTE (imbalanced-learn)
- Matplotlib, Seaborn

---

## 📊 Dataset
- Source: Kaggle Credit Card Fraud Dataset
- Transactions: ~284,000
- Fraud Rate: ~0.17%
- Features: PCA-transformed (V1–V28), Time, Amount

---

## ⚙️ Workflow

### 1. Data Cleaning
- Removed duplicates
- Verified no missing values

### 2. Exploratory Data Analysis
- Analyzed class imbalance
- Studied transaction amount distribution
- Observed time-based patterns

### 3. Data Preprocessing
- Scaled Time and Amount features
- Stratified train-test split
- Applied SMOTE on training data

### 4. Model Training
- Logistic Regression
- Random Forest
- XGBoost

### 5. Model Evaluation
- Precision, Recall, F1-score
- ROC-AUC
- Confusion Matrix

### 6. Threshold Tuning
- Tested thresholds: 0.3, 0.5, 0.7
- Selected **0.7** for best balance

---

## 📈 Results

| Model              | Precision | Recall | F1 Score |
|------------------|----------|--------|----------|
| Logistic Regression | Low      | High   | Low      |
| Random Forest       | 0.77     | 0.76   | 0.77     |
| XGBoost             | Low      | High   | Moderate |

- Best Model: **Random Forest**
- ROC-AUC: ~0.97
- Optimal Threshold: **0.7**

---

## 💼 Business Insights
- False Negatives → Financial loss
- False Positives → Customer inconvenience
- Threshold tuning helps balance these trade-offs
- Model can be adjusted based on business priorities

---

## 🚀 Conclusion
This project demonstrates how to build a robust fraud detection system using machine learning, addressing class imbalance and aligning model performance with business needs.

---

## 📌 Future Improvements
- Hyperparameter tuning
- Real-time deployment (Streamlit / API)
- Advanced anomaly detection techniques
