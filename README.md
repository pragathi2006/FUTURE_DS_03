# 📊 Task 3: Marketing Funnel & Conversion Analysis

## 🧾 Project Overview
This project analyzes marketing funnel data to understand customer behavior, identify conversion drop-offs, and evaluate the performance of different marketing channels. The goal is to improve lead-to-customer conversion rates through data-driven insights.

---

## 🎯 Objectives
- Analyze funnel stages from leads to customers  
- Identify drop-off points in the funnel  
- Evaluate marketing channel performance  
- Calculate conversion rates  
- Provide actionable business recommendations  

---

## 🛠️ Tools & Technologies Used
- Python (Pandas)  
- Google Colab  
- Power BI  
- GitHub  

---

## 📁 Dataset Description
Two datasets were used:
- **Marketing Qualified Leads Dataset**  
  - Contains lead information including `mql_id` and `origin` (channel)

- **Closed Deals Dataset**  
  - Contains converted customers with `won_date`  
  - Linked using `mql_id`

---

## 🔄 Workflow

### 1. Data Loading
- Imported datasets into Python (Colab)

### 2. Data Cleaning
- Handled missing values  
- Checked column structures  

### 3. Funnel Construction
- Leads = total `mql_id`  
- Customers = records with `won_date`  
- Merged datasets using `mql_id`

### 4. Metric Calculation
- Conversion Rate  
- Channel-wise Leads & Customers  
- Funnel drop-offs  

### 5. Visualization (Power BI)
- Funnel Chart  
- Bar Chart (Channel vs Customers)  
- KPI Cards (Leads, Customers, Conversion Rate)  

---

## 📊 Key Insights
- Significant drop-off observed between leads and customers  
- Certain marketing channels perform better in conversions  
- Lead generation is strong but conversion needs improvement  
- Funnel inefficiencies indicate optimization opportunities  

---

## 💡 Recommendations
- Improve targeting strategies to attract quality leads  
- Focus on high-converting marketing channels  
- Optimize follow-up and nurturing processes  
- Retarget unconverted leads  
- Improve landing pages and user experience  

---

## 📈 Conclusion
This analysis provides insights into marketing performance and highlights areas for improvement in conversion rates. The findings can help businesses optimize their marketing strategies and increase overall revenue.

---

## 📌 Repository Structure
