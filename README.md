# Portuguese Bank Marketing – Term Deposit Subscription Prediction

## Project Overview
This project uses data analysis and machine learning to predict whether a bank customer will subscribe to a term deposit following a marketing campaign.

The objective is to help banks identify potential customers and improve the effectiveness of direct marketing campaigns.

## Problem Statement
Bank marketing campaigns require time and resources. Predicting customer subscription likelihood can help banks prioritize customers and improve campaign targeting.

## Dataset
- Dataset: Portuguese Bank Marketing Additional Dataset
- File: `bank-additional-full.csv`
- Records: 41,188
- Features: 20 independent variables after excluding the target and duration.
- Target variable: `y` (yes/no)

The dataset contains customer demographics, previous campaign information and economic indicators.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Power BI
- Streamlit

## Project Workflow
1. Data loading and inspection
2. Data cleaning and duplicate removal
3. Exploratory Data Analysis (EDA)
4. Feature engineering
5. Data preprocessing
6. Train-test splitting
7. Machine learning model development
8. Model comparison
9. Random Forest hyperparameter tuning
10. Threshold optimization
11. Model evaluation and feature importance

## Machine Learning Models
Six classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. K-Nearest Neighbors (KNN)
5. Support Vector Machine (SVM)
6. Gradient Boosting

Random Forest was selected for further optimization.

## Final Model Performance

| Metric | Score |
|---|---:|
| Accuracy | 88.22% |
| Precision | 48.10% |
| Recall | 57.44% |
| F1-score | 52.36% |
| ROC-AUC | 80.42% |

The final model used a tuned Random Forest classifier with a probability threshold of approximately 0.55.

## Key Business Insights
- Students and retired customers showed relatively high subscription rates.
- Cellular contact had a higher subscription rate than telephone contact.
- Previous successful campaign outcomes were strongly associated with subscription.
- Subscription rates varied considerably across campaign months.
- Economic indicators were among the influential model features.

## Important Modeling Consideration
The `duration` feature was excluded because it is only known after a customer interaction and could cause target leakage in a pre-call prediction scenario.

The test dataset was also used during earlier model comparison and analysis. Therefore, the final evaluation should be interpreted with this limitation in mind.

## Project Files
- `Bank_Marketing_Term_Deposit_Subscription_Prediction.ipynb` – Main project notebook.
- `bank-additional-names.txt` – Dataset variable descriptions.

## Conclusion
This project demonstrates how machine learning can support bank marketing decisions by identifying customers who may be more likely to subscribe to term deposits.

The optimized Random Forest model provides a useful starting point for customer targeting, subject to further independent validation before real-world deployment.

## Author
Lokeswar
