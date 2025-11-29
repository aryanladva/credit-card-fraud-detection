# **Credit Card Fraud Detection --- End-to-End Machine Learning Project**

This project is a complete **industry-style machine learning pipeline**
for detecting fraudulent credit card transactions. The dataset is highly
imbalanced, so advanced techniques like **SMOTE**, **feature scaling**,
and **model evaluation with ROC-AUC** are used to build a reliable fraud
detection model.

------------------------------------------------------------------------

## 🚀 **Project Features**

### ✔ 1. Data Loading & Cleaning

-   Load the credit card dataset
-   Check missing values
-   Explore structure and summary

### ✔ 2. Exploratory Data Analysis (EDA)

-   Class imbalance visualization
-   Top correlated features
-   Basic statistical analysis

### ✔ 3. Data Preprocessing

-   Train-test split (stratified)
-   Handling **class imbalance using SMOTE**
-   **Feature scaling** for `Time` and `Amount`

### ✔ 4. Model Building

ML models trained: - **Logistic Regression** (baseline) - **Random
Forest Classifier** (main model)

### ✔ 5. Model Evaluation

Metrics included: - Confusion matrix - Accuracy, Precision, Recall,
F1-score - **ROC-AUC Curve** - Fraud Recall is especially highlighted

### ✔ 6. Model Saving

-   Best model saved using **joblib**:
    -   `final_fraud_detection_model.joblib`
    -   `scaler_amount_time.joblib`

### ✔ 7. Predictions Export

-   Test predictions stored in `creditcard_processed.csv`

### ✔ 8. Deployment Ready

-   Scaler + Model saved
-   Can be wrapped into API (FastAPI/Flask)
-   Can be used for real-time fraud detection systems

------------------------------------------------------------------------

## 📁 **Project Structure**

    FraudDetectionProject/
    │
    ├── notebook.ipynb
    ├── final_fraud_detection_model.joblib
    ├── scaler_amount_time.joblib
    └── README.md

⚠ **Dataset (`creditcard.csv`) is NOT included** due to large file size.
You can download it from Kaggle.

------------------------------------------------------------------------

## 🧠 **Technologies Used**

-   Python
-   Pandas, NumPy
-   Scikit-learn
-   imbalanced-learn (SMOTE)
-   Matplotlib
-   Joblib

------------------------------------------------------------------------

## 📊 **Key Insights**

-   Fraud transactions are extremely rare (\<0.2%)
-   Without SMOTE, models fail to learn fraud patterns
-   Random Forest gives the best Recall & ROC-AUC
-   Fraud detection focuses more on **Recall** (catching fraud) than
    just accuracy

------------------------------------------------------------------------

## 🏆 **Results Summary**

-   Random Forest achieves **high ROC-AUC** and detects frauds
    effectively
-   Logistic Regression also performs well but less powerful

------------------------------------------------------------------------

## 🛠 **Next Steps (Industry Level)**

-   Hyperparameter tuning (GridSearchCV)
-   Feature engineering
-   Real-time pipeline integration (Kafka / Spark)
-   API deployment using FastAPI
-   Model monitoring + drift detection

------------------------------------------------------------------------

## 📌 **How to Run the Project**

1.  Install dependencies:

```{=html}
<!-- -->
```
    pip install pandas numpy scikit-learn imbalanced-learn joblib matplotlib

2.  Open the Jupyter notebook
3.  Run all cells step-by-step
4.  Models will be saved automatically

------------------------------------------------------------------------

## ❤️ **Credits**

Dataset by: Kaggle (Credit Card Fraud Dataset)

Project Created By: **Aryan Ladva**

------------------------------------------------------------------------

If you like this project, ⭐ star the repository on GitHub!
