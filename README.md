# Customer Churn Prediction for No-Churn Telecom

This project focuses on predicting customer churn for a telecom company using machine learning. The dataset was extracted from a SQL database and contains customer demographic, location, usage, and churn information.

The main objective is to identify customers who are likely to churn so that the business can take preventive retention actions.

## Techniques Used

- SQL data extraction
- Exploratory Data Analysis
- Invalid value treatment
- Feature engineering
- Outlier treatment using IQR capping
- One-hot encoding
- SMOTE for class imbalance
- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost
- Hyperparameter tuning using RandomizedSearchCV

## Final Model

The tuned Decision Tree model was selected as the final model because it improved churn recall and F1-score compared to the baseline models.

## Key Result

The final model achieved better churn identification, but the ROC-AUC score remained close to 0.50. This shows that the current dataset has limited predictive signal and additional business features would be required for stronger performance.

## Business Recommendation

The company should collect more customer behavior data such as complaints, recharge history, service quality, plan details, and customer support interactions to improve churn prediction accuracy.