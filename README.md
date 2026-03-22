# 🧠 Breast Cancer Detection Prediction

## 📌 Overview
This project aims to predict whether a breast tumor is **malignant (cancerous)** or **benign (non-cancerous)** using machine learning. Early detection of breast cancer can significantly improve survival rates, and this model demonstrates how data science can assist in medical diagnosis.

---

## 📂 Dataset
- Dataset used: **Breast Cancer Data.csv**
- Contains features computed from breast mass images.
- Target variable:
  - **M (Malignant) → 1**
  - **B (Benign) → 0**

### Data Preprocessing
- Removed unnecessary columns (`id`, `Unnamed: 32`)
- Converted categorical labels into numerical values
- Checked for missing values

---

## ⚙️ Technologies Used
- Python
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook

---

## 🧪 Machine Learning Model
- **Algorithm:** Logistic Regression
- Suitable for binary classification problems
- Fast, simple, and effective baseline model

---

## 🔄 Workflow
1. Load dataset using Pandas  
2. Clean and preprocess data  
3. Perform exploratory data analysis (EDA)  
4. Split data into training and testing sets  
5. Train Logistic Regression model  
6. Evaluate model using accuracy score  

---

## 📊 Results
- The model predicts whether a tumor is malignant or benign.
- Performance is evaluated using **accuracy score**.

---

## 🎯 Conclusion
This project shows how machine learning can be used for medical diagnosis. Logistic Regression provides a strong baseline for breast cancer classification and demonstrates the power of data-driven decision-making.

---

## 👨‍💻 Author
**Swarnadip Patra**
