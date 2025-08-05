# 🚗 Car Insurance Claim Prediction

This project focuses on predicting whether a customer will make a **car insurance claim** based on policy and vehicle-related features using machine learning models. The goal is to aid insurance companies in identifying potential claims and optimizing risk management strategies.

---

## 📌 Table of Contents

- [About the Dataset](#about-the-dataset)
- [Problem Statement](#problem-statement)
- [Data Preprocessing & EDA](#data-preprocessing--eda)
- [Handling Class Imbalance](#handling-class-imbalance)
- [Feature Importance](#feature-importance)
- [Model Building & Evaluation](#model-building--evaluation)
- [Results](#results)
- [Conclusion](#conclusion)

---

## 📊 About the Dataset

The dataset includes various features related to customer insurance policies and vehicle specifications.

### 🧾 Policy Features

- `policy_id`: Unique identifier for the policy.
- `subscription_length`: Duration of the insurance subscription.
- `customer_age`: Age of the policyholder.
- `vehicle_age`: Age of the insured vehicle.
- `region_code`: Code representing the geographical region of the policyholder.
- `region_density`: Population density of the region.

### 🚗 Vehicle Features

- `model`, `fuel_type`, `engine_type`, `max_power`, `max_torque`: Vehicle performance attributes.
- `displacement`, `cylinder`: Engine specifications.
- `airbags`, `is_esc`, `is_tpms`, `is_adjustable_steering`, `is_parking_sensors`, `is_parking_camera`: Safety features.
- `steering_type`, `rear_brakes_type`, `turning_radius`, `length`, `width`, `gross_weight`: Other vehicle characteristics and dimensions.

### 🎯 Target Variable

- `claim_status`: 
  - `1` - Claim Made  
  - `0` - No Claim  
  This is the binary classification target the model aims to predict.

---

## ❓ Problem Statement

Predict whether a customer will make an insurance claim using structured policy and vehicle data. The model helps in early risk assessment and proactive claim management.

---

## 📈 Data Preprocessing & EDA

- Performed **exploratory data analysis** on both **numerical** and **categorical** variables.
- Handled missing values and irrelevant fields.
- Visualized distributions, correlations, and category-wise comparisons.

---

## ⚖️ Handling Class Imbalance

The target variable `claim_status` was **imbalanced**, with significantly more non-claim records.

To address this:

- Applied **oversampling** using `resample` from `sklearn.utils`.
- Balanced both classes to improve training performance and avoid model bias.

---

## ⭐ Feature Importance

Top features influencing claim predictions:

| Feature               | Importance Score |
|-----------------------|------------------|
| policy_id             | 0.3218           |
| subscription_length   | 0.2457           |
| customer_age          | 0.1766           |
| vehicle_age           | 0.1344           |
| region_density        | 0.0556           |
| region_code           | 0.0550           |
| model                 | 0.0009           |
| length                | 0.0008           |
| engine_type           | 0.0007           |
| width                 | 0.0007           |

---

## 🤖 Model Building & Evaluation

Multiple classification models were built and evaluated:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier ✅
- Gradient Boosting Classifier
- Support Vector Machine

Used standard classification metrics for evaluation:

- Accuracy
- Precision
- Recall
- F1-score

---

## 📊 Results

### ✅ Best Performing Model: Random Forest Classifier

#### 📘 Training Set Classification Report

| Class | Precision | Recall | F1-Score | Support |
|-------|-----------|--------|----------|---------|
| 0     | 1.00      | 0.98   | 0.99     | 38270   |
| 1     | 0.98      | 1.00   | 0.99     | 38511   |
| **Accuracy** |       |        | **0.99** | 76781   |

#### 📙 Test Set Classification Report

| Class | Precision | Recall | F1-Score | Support |
|-------|-----------|--------|----------|---------|
| 0     | 1.00      | 0.94   | 0.97     | 16574   |
| 1     | 0.95      | 1.00   | 0.97     | 16333   |
| **Accuracy** |       |        | **0.97** | 32907   |

The Random Forest model achieved **99% accuracy on training data** and **97% on test data**, showing excellent generalization and balanced performance.

---

## 🧾 Conclusion

- Built a robust ML model to predict car insurance claims.
- Performed complete data preprocessing, class balancing, feature analysis, and model comparison.
- **Random Forest** delivered the best performance and is suitable for real-world deployment in the insurance domain.


