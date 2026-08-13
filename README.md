Customer Churn Analysis with Python & SQL
An end-to-end data analysis project exploring customer churn patterns by extracting, cleaning, and transforming relational database tables using Python (pandas) and SQL (sqlite3).

📌 Project Overview
Understanding why customers churn is critical for subscription-based business models. This project extracts multi-table data from an SQLite database containing customer demographics, subscription details, and support tickets to perform data cleaning, schema alignment, feature engineering, and churn behavior analysis.

🛠️ Tech Stack & Libraries
Language: Python 3.x

Database Querying: sqlite3

Data Manipulation: pandas, numpy

Data Visualization: matplotlib, seaborn

📂 Data Structure
The project processes data extracted from customer_churn.db, consisting of three relational tables:

Table Name	Description	Key Features
db_customer	Customer demographic data	customerid, name, country, state, gender, dob, interests
db_subscription	Contract & plan details	customerid, subscription_start_date, renewal_date, cancellation_date, plan_type, contract_type, monthly_charges, cltv, churn_score
db_support	Customer service tickets & feedback	customerid, complaint_date, escalations, csat_score, comment
🧹 Key Data Cleaning Steps
Database Extraction: Extracted schema dynamically via SQLite master queries and populated pandas DataFrames.

Type Casting: Converted string date fields (dob, subscription_start_date, renewal_date, cancellation_date, complaint_date) to datetime64 objects.

Data Standardization: Cleaned categorical inconsistencies (e.g., mapped Male/Men and Female/Women).

Missing Value Imputation: Imputed missing country values using mapping dictionaries based on state-level data.

Schema Pruning: Dropped non-informative columns (e.g., empty columns like pincode and col_1).



Bash
pip install pandas numpy matplotlib seaborn
Update Database Path
Ensure your local path to customer_churn.db is updated in the notebook:

Python
data_loc = r"path/to/your/customer_churn.db"
Execute the Notebook
Open churn_analysis.ipynb in Jupyter Notebook or VS Code and run all cells sequentially.
