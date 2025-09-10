# Credit Card Fraud Detection  

## 📌 Problem Statement  
The objective of this project is to develop a machine learning model capable of detecting fraudulent credit card transactions.  

We will be working with a dataset created through a collaboration between **Worldline** and the **Machine Learning Group (MLG)**. The dataset is available on [Kaggle](https://www.kaggle.com/mlg-ulb/creditcardfraud) and contains **284,807 transactions**, of which only **492 are fraudulent**. Because fraud cases represent less than 0.2% of the data, the dataset is **heavily imbalanced** and requires special handling before building models.  

---

## 💼 Business Problem Overview  
For banks and financial institutions, retaining profitable customers is a top priority. However, fraud poses a major risk—not just in terms of financial losses, but also by damaging customer trust and the bank’s reputation.  

According to the [Nilson Report](https://nilsonreport.com/upload/content_promo/The_Nilson_Report_Issue_1164.pdf), global card fraud losses were projected to reach **$30 billion by 2020**. With the rapid growth of online payments and digital transactions, fraudsters are constantly finding new ways to exploit systems.  

To tackle this, machine learning has become an essential tool. Automated fraud detection models help reduce:  
- Time-consuming manual reviews  
- Chargebacks and penalty fees  
- False rejections of genuine transactions  

---

## 🔎 Understanding Fraud  
Credit card fraud refers to unauthorized use of cardholder information for financial gain. One of the most common methods is **skimming**, where fraudsters copy the data stored on a card’s magnetic strip. Other common techniques include:  
- Modifying or tampering with valid cards  
- Creating counterfeit cards  
- Using stolen or lost cards  
- Deceptive telemarketing practices  

---

## 📊 Dataset Description  
The dataset consists of transactions carried out by European cardholders over two days in **September 2013**.  

- **Total transactions:** 284,807  
- **Fraudulent transactions:** 492 (≈0.172%)  
- **Features:**  
  - Most features (V1–V28) are **principal components** obtained using PCA to protect sensitive information.  
  - `Time`: Seconds elapsed between the first transaction and the current transaction.  
  - `Amount`: Transaction amount.  
  - `Class`: Target variable (1 = Fraud, 0 = Legitimate).  

Due to confidentiality, raw features were transformed using **PCA**, but they still carry enough information for modeling.  

---

## 🛠️ Project Pipeline  

1. **Data Understanding**  
   - Load and explore the dataset.  
   - Identify important features for model training.  

2. **Exploratory Data Analysis (EDA)**  
   - Perform univariate and bivariate analysis.  
   - Check for skewness or anomalies in the data.  
   - Handle class imbalance issues.  

3. **Train/Test Split**  
   - Split data into training and testing sets.  
   - Use **k-fold cross-validation** to ensure balanced representation of fraud cases in each fold.  

4. **Model Building & Hyperparameter Tuning**  
   - Train multiple machine learning models.  
   - Experiment with different resampling techniques (e.g., **SMOTE, undersampling, oversampling**) to address class imbalance.  
   - Optimize hyperparameters for best performance.  

5. **Model Evaluation**  
   - Since the dataset is imbalanced, accuracy alone is not sufficient.  
   - Use metrics such as **Precision, Recall, F1-Score, and ROC-AUC** to evaluate models.  
   - Focus on minimizing false negatives (i.e., missing fraud cases).  

---

## ✅ Key Takeaway  
Fraud detection is not just about achieving high accuracy but about **correctly identifying rare fraudulent transactions** while minimizing disruption for genuine customers. This project demonstrates how machine learning can be applied to solve this real-world challenge effectively.  
