# 📊 Finance Data Analysis & Loan Classification Model  
### 🔍 End-to-End Machine Learning Project using Python  
**Dataset:** Bank_Personal_Loan_Modelling.xlsx  
**Script File:** Finance_Data_Analysis.py  

---

## 📁 Project Overview

Is project ka main objective tha **bank loan dataset ko clean, preprocess aur analyze karke ek ML model banana**, jo accurately predict kar sake ki koi customer *loan eligible* hai ya nahi.  
Project ko poori tarah 5 major steps me design kiya gaya:

1. Data Understanding & Exploration  
2. Cleaning & Preprocessing  
3. Feature Transformation & Encoding  
4. Model Building (Logistic Regression & SVM)  
5. Model Evaluation & Conclusion  

Project ka focus tha **data quality improve karna, skewed distributions ko normal banana, and classification accuracy maximize karna**.

---

## 🧠 1. Data Understanding & Initial Exploration  

Initial stage me dataset ko deeply analyze kiya gaya:

- Missing values check kiye  
- Statistical summary observe ki (mean, median, std)  
- Numerical & categorical features identify kiye  
- Outliers detect kiye  
- Correlation analysis kiya  
- Data distributions plot kiye  

**Objective:**  
✔ Data quality samajhna  
✔ Preprocessing pipeline design karna  
✔ Financial factors ka impact analyze karna (Income, CCAvg, Mortgage, Securities Account)

---

## 🧹 2. Data Cleaning & Preprocessing  

### 🔸 a) Outlier Handling  
Dataset me kuch extreme values thi, especially in:

- Income  
- CCAvg  
- Mortgage  

Outliers ML model ko biased bana sakte the, isliye:

- IQR method apply kiya  
- Skewed columns par **PowerTransformer (Yeo-Johnson)** lagaya  
- Distribution smooth & normalized banaya  

---

### 🔸 b) Encoding Categorical Data  
Models text samajh nahi sakte, isliye:

- Label Encoding  
- One-Hot Encoding  

use karke categorical columns ko numeric format me convert kiya.

---

### 🔸 c) Feature Scaling  
Skewed financial data model ki accuracy ko reduce kar raha tha.  
Isliye:

- **PowerTransformer** (sklearn) apply kiya  
- Sabhi numerical features ko normalized space me transform kiya  

Benefits:  
✔ Training fast  
✔ SVM performance improved  
✔ Model stability increase  

---

### 🔸 d) Train-Test Split  
Dataset ko 2 parts me split kiya:

- **80% Training**  
- **20% Testing**  

Taaki unseen data par model ki actual performance test ho sake.

---

## 🤖 3. Model Building  

Is project me do ML models train kiye gaye:

### ✔ Logistic Regression  
- Simple, fast, interpretable baseline model  
- Probability-based classification provide karta hai  

### ✔ Support Vector Machine (SVM)  
- Non-linear boundaries handle kar sakta hai  
- Hyperplane separation method use karta hai  
- Complex patterns ko accurately capture karta hai  

---

## 📈 4. Model Evaluation  

Models ka comparison multiple metrics par kiya gaya:

- Accuracy  
- Precision  
- Recall  
- F1-Score  
- Confusion Matrix  

**Results Summary:**  
- Logistic Regression → decent baseline  
- **SVM → higher accuracy & better classification performance**  

---

## 🏁 5. Conclusion  

✔ Complete ML pipeline develop ki gayi (cleaning → encoding → scaling → modeling → evaluation)  
✔ PowerTransformer ne model accuracy significantly improve ki  
✔ SVM ne best performance diya  
✔ Project demonstrate karta hai ki **data preprocessing ka financial prediction accuracy par huge impact hota hai**  
✔ Final model bank customers ki loan eligibility accurately predict karta hai  

---

## 📦 Installation & Requirements

```bash
pip install numpy pandas scikit-learn matplotlib
