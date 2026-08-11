# Paisabazaar Banking Fraud Analysis

## Project Overview

This project focuses on analyzing customer financial and credit-related data to identify patterns associated with **credit risk, financial distress, and potential fraudulent behavior**.

The analysis uses Exploratory Data Analysis (EDA), data cleaning, statistical visualization, and rule-based risk assessment to generate insights that can support better financial decision-making and risk management.

## Objectives

- Analyze customer financial and credit-related information.
- Explore factors influencing customer credit scores.
- Handle missing values and outliers to improve data quality.
- Identify high-risk financial behavior and potential fraud indicators.
- Visualize relationships between income, debt, credit utilization, and credit scores.
- Develop a rule-based risk flagging system for identifying potentially high-risk customers.
- Generate stakeholder-friendly insights for financial risk management.

## Dataset

The analysis uses customer-level financial data containing variables related to:

- Annual Income
- Monthly Inhand Salary
- Credit Score
- Credit Utilization Ratio
- Outstanding Debt
- Number of Bank Accounts
- Number of Credit Inquiries
- Payment Behavior
- Other customer financial attributes

> **Note:** The dataset file (`dataset.csv`) is required to run the notebook.

## Technologies & Tools

- **Python**
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical computations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Plotly** – Interactive visualizations
- **Google Colab / Jupyter Notebook**

## Project Workflow

### 1. Data Loading

The dataset is loaded into a Pandas DataFrame for further analysis.

```python
df = pd.read_csv('dataset.csv')
```

### 2. Exploratory Data Analysis

The dataset is examined using:

- Dataset information and structure
- Descriptive statistics
- Credit score distribution
- Numerical and categorical variable analysis

This helps identify trends, distributions, and potential data-quality issues.

### 3. Data Cleaning

Missing values are handled using:

- **Median imputation** for numerical variables
- **Mode imputation** for categorical variables

Outliers in numerical variables are capped using the **1st and 99th percentiles** to reduce the influence of extreme observations.

### 4. Data Visualization

Several visualizations are created to understand relationships between financial variables.

Key analyses include:

- Income vs. Credit Utilization
- Annual Income vs. Credit Score
- Outstanding Debt vs. Credit Score
- Credit Score distribution

Interactive Plotly visualizations are also used to improve exploratory analysis.

## Fraud & Risk Assessment

A rule-based framework is implemented to identify customers who may require additional risk assessment.

### High-Risk Flag

Customers are flagged when they satisfy both conditions:

- Number of bank accounts > 8
- Outstanding debt > 50% of annual income

```python
High_Risk_Flag = 1
```

### Credit-Hungry Behavior

Customers with more than 10 credit inquiries are categorized as:

- **High Alert**
- **Normal**

This helps identify customers showing unusually high demand for credit.

## Key Insights

### Credit Utilization

Customers with high credit utilization and delayed payment behavior tend to have weaker credit profiles.

### Payment Behavior

Frequent delayed payments can be an important indicator of financial stress and increased credit risk.

### Income & Creditworthiness

Higher income can be associated with better credit profiles; however, income alone does not determine creditworthiness. Debt levels and credit utilization also play an important role.

### Financial Risk

A combination of high outstanding debt, multiple bank accounts, and frequent credit inquiries can indicate potentially risky financial behavior.

## Business Applications

The analysis can help financial organizations with:

- **Risk Management** – Identify potentially high-risk customers.
- **Fraud Screening** – Detect unusual financial behavior for further investigation.
- **Credit Assessment** – Understand factors associated with credit scores.
- **Customer Segmentation** – Group customers based on financial risk.
- **Personalized Financial Products** – Recommend appropriate credit-building or financial products.
- **Decision Support** – Provide data-driven insights for financial teams.

## Project Structure

```text
Paisabazaar-Banking-Fraud-Analysis/
│
├── Banking Fraud Analysis_.ipynb
├── dataset.csv
└── README.md
```

## How to Run

1. Clone or download this repository.
2. Add the required `dataset.csv` file to the project directory.
3. Open `Banking Fraud Analysis_.ipynb` using Jupyter Notebook or Google Colab.
4. Install the required Python libraries if necessary:

```bash
pip install pandas numpy matplotlib seaborn plotly
```

5. Run the notebook cells sequentially.

## Future Improvements

The project can be further enhanced by:

- Developing machine learning models for fraud prediction.
- Using feature engineering to improve risk indicators.
- Applying classification algorithms such as Logistic Regression, Random Forest, or XGBoost.
- Evaluating models using Precision, Recall, F1-Score, and ROC-AUC.
- Implementing advanced anomaly detection techniques.
- Building an interactive Power BI or Tableau dashboard.
- Creating a more comprehensive fraud-risk scoring system.

## Author

**Nitin Kumar**

Master of Operational Research  
University of Delhi

### Skills Demonstrated

**Python | Pandas | NumPy | SQL | Data Analysis | Exploratory Data Analysis | Data Visualization | Statistical Analysis | Risk Analysis | Fraud Detection**
