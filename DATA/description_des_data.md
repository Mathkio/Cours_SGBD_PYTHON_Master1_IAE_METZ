# Dataset Overview: Credit Card Customer Attrition 📊

## 1. Description
This dataset provides a comprehensive snapshot of credit card customer accounts to analyze and predict **churn** (attrition). 

* **Timeline:** The sample starts in **March 2013**.
* **Definition of Attrition:** Customers who closed their credit card account within the six months following the snapshot (between **April and October 2013**).
* **Data Scope:** * **Snapshot data** as of March 2013 (current status, credit limits).
    * **Historical data** covering the 12 months prior to March 2013 (transaction frequency, amounts, revolving balances).
    * **Demographic profiles** (Age, Gender, Income, Education).

## 2. Key Features (Variables)
To meet **BCBS 239** standards for data granularity, the dataset includes:
* **Client Information:** `Customer_Age`, `Gender`, `Dependent_count`, `Education_Level`, `Marital_Status`, `Income_Category`.
* **Account Details:** `Card_Category`, `Months_on_book`, `Credit_Limit`.
* **Activity Metrics:** `Total_Revolving_Bal`, `Total_Trans_Amt`, `Total_Trans_Ct` (Key predictor).
* **Target Variable:** `Attrition_Flag` (Existing Customer vs. Attrited Customer).

## 3. Data Source
* **Platform:** Kaggle
* **Dataset Link:** [Credit Card Customer Attrition Analysis](https://www.kaggle.com/datasets/sakshigoyal7/credit-card-customers)
* **Reference Code:** [Analysis by JustCasey](https://www.kaggle.com/code/justcasey/credit-card-customer-attrition-analysis)

## 4. Usage in this Project
This data is stored in a **Relational Database (SQL)** to simulate a real-world banking environment for **Visa**. It allows us to perform complex joins and queries to identify behavioral patterns that lead to financial loss.