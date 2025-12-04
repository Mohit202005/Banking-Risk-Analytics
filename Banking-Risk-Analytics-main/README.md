 ![Dashboard Preview](dashboard_preview.png)
🏦 Banking Risk Analytics Dashboard

 📘 Project Overview
This project focuses on **risk analytics in banking** — understanding how financial institutions use data to minimize loan default risks and make better lending decisions.

Using **Power BI** and **Python (EDA)**, this project combines statistical analysis and visual analytics to identify high-risk customers, evaluate repayment likelihood, and support data-driven loan approvals.

---

 🎯 Objectives
- Analyze customer and banking relationship data to evaluate loan repayment behavior.
- Identify high-risk loan applicants using exploratory data analysis (EDA).
- Build an interactive Power BI dashboard to visualize risk patterns and business KPIs.
- Support banking decisions through data-driven insights.

---

 🧩 Dataset
The dataset contains information on:
- **Client demographics**
- **Banking relationship data**
- **Investment advisor interactions**
- **Period-based transaction summaries**

Tables used in this project include:
- `Banking Relationship`
- `Client-Banking`
- `Gender`
- `Investment Advisor`
- `Period`

These tables are interlinked through **primary and foreign keys** such as `Client_ID`, `Advisor_ID`, and `Bank_ID`.

---

 ⚙️ Data Preparation & Analysis
 Data Cleaning and Transformation
- Removed missing or inconsistent entries.
- Merged multiple tables using key relationships.
- Handled categorical data encoding and numeric normalization.
- Created new derived fields such as **income-to-loan ratio** and **relationship tenure**.

 Exploratory Data Analysis (Python)
Performed EDA using **Pandas**, **Matplotlib**, and **Seaborn** to explore relationships between variables and detect patterns that influence repayment risk.

Key Analytical Steps:
| Analysis Type | Purpose | Example Insights |
|----------------|----------|------------------|
| **Demographic Analysis** | Understand customer profiles | Most applicants are middle-income individuals aged 25–45. |
| **Income vs Loan Amount** | Evaluate financial capacity | Low income-to-loan ratio clients show higher default probability. |
| **Relationship Tenure** | Measure trust and reliability | Longer client-bank relationships correspond to fewer defaults. |
| **Advisor Impact** | Evaluate advisory influence | Clients with assigned investment advisors tend to repay on time. |
| **Gender-based Trends** | Identify demographic imbalance | Slightly higher default rate among male applicants. |

---

 📊 Power BI Dashboard Insights
The Power BI dashboard visually summarizes risk factors and supports management-level decision-making.

 Key Features:
- **KPI Cards:** Total Clients, High-Risk Clients, Average Loan Amount, Default Rate.
- **Pie Charts:** Risk Level Distribution (Low, Medium, High).
- **Bar Charts:** Default Rate by Gender, Relationship Tenure, and Advisor Presence.
- **Line Chart:** Loan Default Trend over Time.
- **Interactive Filters:** Analyze performance by time period, advisor, or region.

 Visual Indicators of Risk
- **Green:** Low-risk applicants (stable income, long tenure).
- **Yellow:** Moderate-risk applicants (average income, partial defaults).
- **Red:** High-risk applicants (low income, short tenure, frequent defaults).

---

 💡 Final Insights & Findings
1. **Income-to-Loan Ratio** is the strongest predictor of repayment success.  
2. Clients with **relationship tenure > 3 years** show significantly lower default probability.  
3. Presence of an **investment advisor** improves repayment discipline by ~15%.  
4. **High loan amounts** with **short tenure** increase default risk.  
5. **Seasonal patterns** in defaults suggest external economic influences.  

These insights allow banks to **score customers based on risk** and **prioritize safer lending opportunities**.

---

🧮 Risk Segmentation Logic
| Risk Level | Criteria | Recommendation |
|-------------|-----------|----------------|
| **Low Risk** | High income, long relationship, stable repayment history | Approve loan confidently |
| **Medium Risk** | Moderate income, average tenure, few delays | Further review needed |
| **High Risk** | Low income, short relationship, multiple defaults | Reject or request collateral |

---

 📁 Files Included
| File | Description |
|------|--------------|
| `banking_EDA_case_study.ipynb` | Jupyter Notebook for exploratory data analysis |
| `Banking Dashboard using PowerBI.pbix` | Power BI dashboard file |
| `README.md` | Project documentation |

---

🚀 How to Run
1. **Python EDA:**
   - Open `banking_EDA_case_study.ipynb` in **Google Colab** or **Jupyter Notebook**.
   - Run all cells to view data cleaning, correlations, and visual insights.

2. **Power BI Dashboard:**
   - Open `Banking Dashboard using PowerBI.pbix` in **Power BI Desktop**.
   - Explore interactive visuals and apply filters to analyze risk profiles.

---

🧠 Future Enhancements
- Integrate a **machine learning model** (e.g., logistic regression or random forest) for automatic risk prediction.  
- Connect dashboard to a **live SQL database** for real-time analytics.  
- Add **loan approval simulation** based on applicant risk score.

---

 👤 Author
Kamal kumar 
📊 Data Analyst | Power BI Developer  
📧 kmalraj3535@gmail.com  
🔗 [LinkedIn Profile](http://linkedin.com/in/kamal-kumar-009a0a256)

---

## 🔗 Project Tags
`#PowerBI` `#Python` `#BankingAnalytics` `#EDA` `#DataVisualization` `#RiskAnalysis` `#FinancialAnalytics` `#BusinessIntelligence`
