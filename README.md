# Visa Inc. - Customer Attrition Analysis 💳

## 1. Business Problem (Financial Challenge)
**Visa Inc.**, as a global payment leader, relies on transaction volumes to generate revenue through processing fees. 
The core financial challenge is **Customer Attrition (Churn)**: when a cardholder stops using their Visa card, the company loses recurring transaction fees. 

**Objective:** Use data to identify "at-risk" customers before they churn to protect Visa's market share and revenue streams.

---

## 2. Proposed Data Architecture
To solve this problem, we require a robust and secure data environment.

### Database Type: Relational Database Management System (RDBMS)
- **Why this choice?**
    - **Data Integrity (ACID):** Financial data requires 100% accuracy. We cannot have "orphan" transactions or mismatched balances.
    - **Relational Logic:** We need to link **Customer Profiles** (Age, Income) with **Usage Behavior** (Transaction counts, Credit limits) using SQL Joins.
    - **Security & Standards:** RDBMS (like PostgreSQL or MySQL) is the industry standard for financial institutions like Visa to ensure data persistence and security.

---

## 3. Dataset Presentation
To simulate this business case, we used a dataset from **Kaggle** containing over **10,000 anonymized bank customers**.

### Key Data Points:
- **Demographics:** Age, Gender, Dependent count, Education level, and Income category.
- **Financial Status:** Card category (Blue, Silver, Gold, Platinum), Months on book, and Credit limit.
- **Behavioral Metrics (The "Red Flags"):** Total transaction count (last 12 months) and total revolving balance.
- **Target Variable:** `Attrition_Flag` (Internal classification: Existing vs. Attrited Customer).

---

## 4. Project Structure
The repository is organized as follows:
- 📁 **/DATA**: Contains the raw CSV file (`visa_customer_attrition.csv`) used for analysis.
- 📁 **/PRESENTATION**: Includes the final PPTX slides for the oral defense.
- 📁 **/SCRIPTS**: Contains SQL queries used to organize and exploit the data.
- 📄 **README.md**: Full project documentation.

---

## 5. Exploiting the Data
By using **SQL**, we can instantly identify patterns. 
*Example: Detecting customers with low transaction counts who are statistically more likely to leave.*