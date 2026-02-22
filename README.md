### 📌 Skills Demonstrated

* Data cleaning and preprocessing
* Exploratory data analysis
* Feature engineering
* Handling class imbalance
* Logistic regression modeling
* Model evaluation (Precision, Recall, ROC-AUC)
* Threshold tuning
* Business interpretation of ML results







### 📊 Customer Churn Prediction – Logistic Regression

#### 🔎 Project Overview



This project aims to predict customer churn for a telecom company using supervised machine learning.



Customer churn prediction helps businesses proactively identify customers at risk of leaving and take retention actions to reduce revenue loss.



#### 📁 Dataset



* 7,043 customers
* 21 features
* Target variable: Churn (Yes / No)
* Key features include:
* Contract type
* Tenure
* Monthly charges
* Payment method
* Internet service type



#### 🧹 Data Preparation



Identified and handled hidden missing values in TotalCharges

Converted categorical variables using one-hot encoding

Scaled numerical features using StandardScaler

Performed train/test split (80/20)

Addressed class imbalance using class\_weight="balanced"



#### 📊 Exploratory Data Analysis (EDA)



###### Key observations:



* Month-to-month customers have significantly higher churn (~43%)
* Long-term contracts drastically reduce churn
* Customers with shorter tenure are far more likely to churn
* Higher monthly charges show correlation with churn
* Fiber optic internet users show increased churn tendency



#### 🤖 Modeling Approach



Two Logistic Regression models were trained:

Standard Logistic Regression

Balanced Logistic Regression (to handle class imbalance)

Threshold tuning was applied to improve churn recall.



#### 📈 Model Performance (Balanced Model)



* Accuracy: 73%
* Recall (Churn class): 79%
* ROC-AUC Score: 0.75



The balanced model significantly reduced false negatives compared to the baseline model, improving detection of churned customers.



#### 🔑 Key Predictors of Churn



###### Strongest indicators:



* Short tenure
* Month-to-month contract
* Fiber optic internet service
* Electronic check payment method
* Protective factors:
* Long-term contracts (1-year and 2-year)
* Higher tenure



#### 💼 Business Recommendations



1. Focus retention efforts on early-stage customers
2. Incentivize migration from month-to-month to long-term contracts
3. Target high-risk internet service users with personalized retention offers
4. Monitor customers with high churn probability for proactive outreach



#### 🛠 Technologies Used



* Python
* Pandas
* NumPy
* Seaborn / Matplotlib
* Scikit-learn



#### ▶️ How to Run



1. Install dependencies:
2. pip install -r requirements.txt
3. Open the notebook:
4. Customer\_Churn\_Prediction\_Logistic\_Regression.ipynb
5. Run all cells.





