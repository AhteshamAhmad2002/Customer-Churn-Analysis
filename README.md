# Customer Churn Analysis & Customer Intelligence 📊

## 📌 Project Overview

This project focuses on analyzing customer churn behavior to understand why customers leave a service and identify potential factors affecting customer retention.

Using Python, Pandas, NumPy, SQLite, Matplotlib, and Seaborn, I performed data cleaning, data transformation, feature engineering, exploratory data analysis (EDA), and data visualization to generate meaningful business insights.

The analysis helps businesses understand customer behavior, monitor churn patterns, identify high-risk customers, and make data-driven decisions to improve customer retention.

## 🛠️ Technologies & Tools Used

- **Python** – Data analysis and manipulation
- **Pandas** – Data cleaning, transformation, and analysis
- **NumPy** – Numerical operations and feature engineering
- **SQLite3** – Database management and SQL queries
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Jupyter Notebook** – Development and analysis environment

## 📂 Dataset Description

The project uses three interconnected datasets stored in an SQLite database:

1. **Customer Table:** Contains customer information such as customer ID, name, country, state, gender, and date of birth.
2. **Subscription Table:** Contains subscription details, plan type, contract type, monthly charges, cancellation date, customer lifetime value (CLTV), and churn score.
3. **Support Table:** Contains customer support information, complaint dates, escalation status, and customer satisfaction (CSAT) scores.

## 🔄 Project Workflow

### 1. Data Import & Database Management
- Connected to an SQLite database using Python.
- Retrieved database tables using SQL queries.
- Imported data into Pandas DataFrames.
- Inspected table structures and column information.

### 2. Data Cleaning & Preprocessing
- Renamed columns for better readability.
- Removed unnecessary columns.
- Converted date columns into appropriate datetime formats.
- Standardized inconsistent gender values.
- Handled missing country values using state-to-country mapping.
- Removed duplicate customer support records where required.

### 3. Feature Engineering
Created additional features to support the analysis:

- **Churn Flag:** Identified whether a customer has cancelled their subscription.
- **Complaint Count:** Calculated the number of complaints per customer.
- **Customer Tenure:** Calculated the number of days a customer has used the service.
- **Churn Risk:** Categorized customers into Low, Medium, and High risk based on their churn scores.

### 4. Data Integration
- Merged customer, subscription, and support datasets using customer ID.
- Used LEFT JOIN operations to combine customer information.
- Checked dataset dimensions before and after merging.
- Exported the final processed dataset into a CSV file.

### 5. Exploratory Data Analysis (EDA)

Analyzed important business KPIs and customer behavior:

- Overall Churn Rate
- Customer Retention Rate
- Churn Rate by Plan Type
- Average Revenue Per User (ARPU)
- Average Customer Tenure
- Revenue at Risk
- Customer Support Escalation Rate
- Average Complaints Per User
- Correlation between Support Escalations and Customer Churn

### 6. Data Visualization

Created visualizations using Matplotlib and Seaborn:

- Monthly Churn Trend
- Churn Rate by Plan Type
- Churn Rate by State
- Correlation Heatmap

Also used Pandas Pivot Tables to summarize churn rates, customer counts, and monthly charges across different subscription plans.

## 📈 Key Business Insights

The analysis generated the following insights:

| KPI | Result |
|---|---:|
| Churn Rate | 28.57% |
| Retention Rate | 71.43% |
| Average Revenue Per User (ARPU) | 18.85 |
| Average Customer Tenure | 1,452 Days |
| Revenue at Risk | 73.94 |
| Support Escalation Rate | 19.05% |
| Average Complaints Per User | 0.43 |

### Important Findings

- **Basic Plan:** Recorded the highest churn rate of 60%, indicating a potential customer retention concern.
- **Premium Plan:** Had the lowest churn rate of 14.29%.
- **Standard Plan:** Recorded a churn rate of 22.22%.
- **Support Escalations:** Showed a positive correlation of 0.77 with customer churn, indicating a strong relationship between escalated support issues and churn in this dataset.

## 💡 Business Recommendations

Based on the analysis:

- Investigate the reasons behind the high churn rate among Basic plan customers.
- Improve customer support processes to reduce escalations.
- Identify high-risk customers and introduce targeted retention strategies.
- Monitor customer satisfaction and complaint patterns.
- Develop personalized offers to encourage subscription renewals.

## 📁 Project Structure

```text
Customer-Churn-Analysis/
│
├── churn_analysis.ipynb
├── customer_churn.db
├── customer_churn_data_raw.xlsx
├── exported_churn_data.csv
└── README.md
```

## ▶️ How to Run the Project

1. Clone this repository:

```bash
git clone <your-repository-url>
```

2. Navigate to the project directory:

```bash
cd Customer-Churn-Analysis
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn openpyxl
```

4. Make sure the SQLite database (`customer_churn.db`) or the original Excel dataset is available in the project directory.

5. Open Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `churn_analysis.ipynb` and execute the cells sequentially.

## 🎯 Project Objective

The main objective of this project is to transform raw customer data into meaningful business insights, understand customer churn behavior, identify retention opportunities, and support better business decision-making through data analysis.

---

**If you find this project useful, feel free to explore the repository!**
