# Crowd Energy Prediction 🎸

This project was developed as part of **IIT Guwahati Coding Week – Machine Learning Task 1**.

## 📌 Objective
- Predict **Crowd Energy (0–100)** for future concerts
- Evaluate the Lead Singer’s hypotheses using data-driven analysis
- Perform **venue-specific modeling**

## 🧠 Approach
- Extensive data cleaning (currency normalization, outlier removal, leakage prevention)
- Exploratory Data Analysis (EDA) to test hypotheses
- Feature engineering (cyclical time encoding, interactions)
- Regularized regression with cross-validation

## 📊 Key Results
- Crowd energy drivers vary significantly across venues
- V_Gamma shows strong price sensitivity

## 📁 Repository Structure
```text
notebooks/   → analysis notebook  
reports/     → findings PDF  
data/        → datasets  
prediction/  → prediction dataset