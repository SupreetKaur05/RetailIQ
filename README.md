# 🛍️ RetailIQ: E-Commerce Sales Analytics & Profit Prediction

> An end-to-end Business Intelligence and Data Analytics project that transforms raw e-commerce transaction data into meaningful business insights using **Python, MySQL, Google Looker Studio, and Machine Learning**.

---

# 📌 Project Overview

RetailIQ is an end-to-end analytics project developed to analyze e-commerce sales data and support data-driven business decisions.

The project begins with raw transactional data, followed by comprehensive data cleaning and preprocessing using Python. The cleaned dataset is normalized into multiple relational tables and imported into MySQL for business analysis. SQL is used to extract valuable insights through analytical queries, while Google Looker Studio provides interactive dashboards for business visualization. Finally, a Linear Regression model is implemented to predict order profit.

This project demonstrates the complete data analytics workflow from data preparation to business intelligence and predictive analytics.

---

# 🎯 Objectives

* Clean and preprocess raw e-commerce transaction data.
* Handle missing values and duplicate records.
* Normalize the dataset into relational tables.
* Perform business analysis using SQL.
* Build an interactive dashboard using Google Looker Studio.
* Predict order profit using Machine Learning.
* Present insights through professional visualizations.

---

# 🛠️ Technology Stack

| Category                | Technologies         |
| ----------------------- | -------------------- |
| Programming Language    | Python               |
| Data Processing         | Pandas, NumPy        |
| Data Visualization      | Matplotlib           |
| Machine Learning        | Scikit-learn         |
| Database                | MySQL                |
| Dashboard               | Google Looker Studio |
| Development Environment | Google Colab         |
| Version Control         | Git & GitHub         |

---

# 📂 Project Structure

```text
RetailIQ-Ecommerce-Analytics/

├── data/
│   ├── raw/ecommerce_original.csv
│   └── cleaned├── 02_ecommerce_cleaned_after_pandas
│              └── customers      
││              └── orders
│               └── payments
│               └── products
├── notebooks/
│   ├── 01_Data_Preprocessing.ipynb
│   ├── 02_Customer_Preprocessing.ipynb
│   └── 03_Order_Preprocessing.ipynb
│   └── 04_Payment_Preprocessing.ipynb
│   └── 05_Product_Preprocessing.ipynb
│   └── 06_Profit_prediction.ipynb
│
├── SQL/
│   ├── 01_database_setup.sql
│   ├── 02_data_import_process.md
│   └── 03_SQL_Documentation.sql
│
├── dashboard/
│   ├── RetailIQ.pbix
│   ├── RetailIQ-Ecommerce-Dashboard
│
├── images/
│
├── requirements.txt
└── README.md
```

---

# 📊 Dataset Information

**Dataset Type:** E-Commerce Sales Dataset

**Total Records:** 36,367

**Major Features**

* Order Date
* Time
* Aging
* Customer ID
* Gender
* Device Type
* Customer Login Type
* Product Category
* Product
* Sales
* Quantity
* Discount
* Shipping Cost
* Order Priority
* Payment Method
* Profit

---

# 🧹 Data Preprocessing

The dataset was prepared using Python and Pandas.

The following preprocessing steps were performed:

* Missing value handling
* Duplicate removal
* Data type conversion
* Feature validation
* Dataset normalization
* Splitting into four relational tables

Generated tables:

* Customers
* Products
* Orders
* Payments

---

# 🔍 Exploratory Data Analysis

Exploratory Data Analysis was conducted to understand the overall sales performance and customer purchasing behaviour.

Major analyses include:

* Revenue Distribution
* Profit Analysis
* Customer Distribution
* Product Category Analysis
* Payment Method Analysis
* Device Type Analysis
* Order Priority Analysis

---

# 🗄️ SQL Business Analysis

Business insights were extracted using SQL.

Key analyses include:

* Total Revenue
* Total Profit
* Total Orders
* Average Order Value
* Total Quantity Sold
* Revenue by Product Category
* Revenue by Gender
* Revenue by Device Type
* Revenue by Customer Login Type
* Top Customers by Revenue
* Top Products by Revenue
* Customer Segmentation
* Revenue Contribution Analysis
* Profit Margin Analysis
* Payment Method Performance
* Order Priority Analysis

---

# 📈 Interactive Dashboard

The project includes an interactive dashboard developed using Google Looker Studio.

Dashboard Pages:

* Executive Overview
* Customer Insights
* Product Performance
* Operations Dashboard

Dashboard Features:

* Dynamic Filters
* KPI Cards
* Interactive Charts
* Customer Analytics
* Product Analytics
* Operational Analytics

---

# 🤖 Machine Learning

## Problem Statement

Predict the profit generated from an order using historical transaction data.

### Target Variable

Profit

### Machine Learning Model

Linear Regression

### Workflow

* Feature Selection
* One-Hot Encoding
* Train-Test Split (80:20)
* Model Training
* Prediction
* Model Evaluation

### Evaluation Metrics

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

---

# 📈 Model Performance

| Metric   | Value    |
| -------- | -------- |
| MAE      | **0.25** |
| MSE      | **0.08** |
| RMSE     | **0.29** |
| R² Score | **1.00** |

---

# 💡 Key Business Insights

* Fashion category generated the highest revenue.
* Member customers contributed the majority of overall sales.
* Web platform accounted for most customer transactions.
* Credit Card was the most preferred payment method.
* Medium priority orders generated the highest revenue and profit.
* High-value customers contributed significantly to overall revenue.

---

# 🚀 Future Improvements

* Customer Churn Prediction
* Product Recommendation System
* Sales Forecasting
* Customer Lifetime Value Prediction
* Streamlit Dashboard Deployment
* Real-Time Data Integration

---

# 📸 Dashboard Preview
* Executive Overview
> <img width="1078" height="812" alt="image" src="https://github.com/user-attachments/assets/b060edfe-9870-481c-a849-0466b9757355" />
* Customer Insights
> <img width="1081" height="820" alt="image" src="https://github.com/user-attachments/assets/7685053e-98f8-4412-9041-3be8f7893411" />
* Product Performance
> <img width="1084" height="810" alt="image" src="https://github.com/user-attachments/assets/307159f5-111d-4c44-aed5-b50928509e13" />
* Operations Dashboard
> <img width="1080" height="813" alt="image" src="https://github.com/user-attachments/assets/37cdf6f1-065e-4073-ad87-56dccacde8e2" />




# ▶️ How to Run the Project

1. Clone the repository.
2. Install the required libraries.
3. Run the preprocessing notebook.
4. Execute SQL scripts in MySQL.
5. Open the Looker Studio dashboard.
6. Run the profit prediction notebook.

---

# 📚 Repository Highlights

✔ End-to-End Analytics Workflow

✔ Data Cleaning with Python

✔ SQL Business Analysis

✔ Interactive Data Visualization Dashboard using Google Looker Studio

✔ Machine Learning Prediction

✔ Professional Documentation

---

# 👨‍💻 Author

**Sahil**

B.E. Computer Science & Engineering

UIET, Panjab University, Chandigarh

GitHub: https://github.com/sahilverma2612

---

# ⭐ If you found this project useful, consider giving it a star.
