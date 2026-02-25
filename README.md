Customer Lifetime Value (CLV) Prediction Model
📌 Project Overview

🎯 Objective

To build a regression model that predicts customer lifetime value based on historical purchase behavior and customer features.

🛠️ Tools & Technologies

Python

Pandas & NumPy

Matplotlib & Seaborn

Scikit-learn

XGBoost / Random Forest (if used)

Jupyter Notebook

📂 Project Workflow
1️⃣ Data Preprocessing
Load customer transaction dataset
Handle missing values
Merge transaction and customer data
Convert date columns to datetime format
2️⃣ Feature Engineering
Created important business features such as:
Recency – Days since last purchase
Frequency – Number of purchases
Monetary Value – Total amount spent
Average Order Value (AOV)
Customer tenure
3️⃣ Exploratory Data Analysis (EDA)
Distribution of customer spending
Correlation analysis
Outlier detection
4️⃣ Model Building
Train-test split
Regression model training (Linear Regression / Random Forest / XGBoost)
Hyperparameter tuning (if applied)
5️⃣ Model Evaluation
Performance evaluated using:
MAE (Mean Absolute Error)
RMSE (Root Mean Squared Error)
R² Score
📈 Results
The model successfully predicts customer lifetime value with acceptable error margins, enabling better customer segmentation and marketing decisions.
