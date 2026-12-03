# 📊 PhonePe Pulse – Digital Payments & Transaction Analytics Dashboard

An interactive **Power BI dashboard** that analyzes India's digital payments ecosystem using historical PhonePe Pulse data from 2018 to 2022.

The project explores transaction performance, user behaviour, mobile brand preferences, geographical distribution, and growth trends across **36 Indian States and Union Territories**.

---

## 📌 Project Overview

Digital payment platforms generate large volumes of data that can reveal valuable insights into consumer behaviour, transaction patterns, and regional performance.

The objective of this project is to transform raw PhonePe Pulse data into meaningful business insights through data cleaning, transformation, data modeling, DAX calculations, and interactive visualizations.

The dashboard consists of five analytical pages, each designed to answer different business questions.

## 🎯 Project Objectives

- Analyze digital payment transaction trends across India.
- Identify top-performing states and districts.
- Understand transaction distribution across payment categories.
- Analyze registered users and mobile brand preferences.
- Evaluate quarterly and yearly transaction growth.
- Compare geographical transaction performance.
- Build an interactive dashboard for business intelligence and decision-making.

---

## 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | Measures, KPIs and analytical calculations |
| Data Modeling | Fact and dimension table relationships |
| Shape Map | Geographical visualization |
| PhonePe Pulse | Data source |

---

## 📊 Dashboard Overview

The project contains five interactive dashboard pages.

### 1. Executive Overview

Provides a high-level summary of India's digital payment performance.

**Key Highlights:**
- Overall transaction amount and transaction volume.
- Quarterly transaction trends.
- Year-wise transaction performance.
- Top 10 states by transaction amount.
- Key performance indicators (KPIs).

### 2. Transaction Performance Analysis

Focuses on transaction behaviour and performance across different geographical regions and transaction categories.

**Key Highlights:**
- Transaction volume by transaction type.
- Quarterly transaction trends.
- Top-performing districts by transaction amount.
- Average Transaction Value (ATV).
- State-wise transaction comparisons.

### 3. User & Device Insights

Analyzes registered users and mobile device brand distribution.

**Key Highlights:**
- Registered user analysis.
- Mobile brand distribution and market share.
- Quarterly mobile brand performance.
- State-wise registered user analysis.
- Leading mobile brands.

### 4. Growth & Trend Analysis

Examines the growth patterns of digital payments over time.

**Key Highlights:**
- Quarter-over-quarter (QoQ) transaction growth.
- Year-over-year (YoY) transaction growth.
- Year-wise transaction amount.
- Quarterly transaction amount trends.
- Historical transaction growth patterns.

### 5. India State-wise Performance Analysis

Provides geographical insights into digital payment performance across India.

**Key Highlights:**
- Interactive India Shape Map.
- State-wise transaction amount distribution.
- Top 15 states by transaction volume.
- Top 10 states by Average Transaction Value.
- Top-performing states.
- Contribution of leading states to total transaction amount.

---

## 📸 Dashboard Screenshots

### Executive Overview
![Executive Overview](Screenshots/executive-overview.png)

### Transaction Performance Analysis
![Transaction Performance](Screenshots/transaction-analysis.png)

### User & Device Insights
![User and Device Insights](Screenshots/user-device-insights.png)

### Growth & Trend Analysis
![Growth and Trend Analysis](Screenshots/growth-trend-analysis.png)

### India State-wise Performance Analysis
![State-wise Performance](Screenshots/state-wise-analysis.png)

---

## 📈 Key Business Insights

The analysis identified several important findings:

| Metric | Finding |
|---|---|
| Total States/UTs | 36 |
| Leading State by Transaction Amount | Telangana |
| Top State Contribution | 13.61% |
| Top Five States Contribution | 54.25% |
| Leading State by Transaction Volume | Maharashtra |
| Leading Mobile Brand | Xiaomi |

**Additional observations:**
- Transaction performance varies considerably across Indian states.
- A small group of leading states contributes a significant share of total transaction value.
- Mobile brand preferences differ across the user base.
- Quarterly and yearly growth analysis reveals changing digital payment adoption patterns.

*Note: These findings are based on the dashboard's configured filters and analytical measures.*

---

## 🧮 Data Modeling & Analysis

The project uses a structured data model with fact tables and dimension tables.

### Fact Tables

- `aggregated_transaction`
- `aggregated_user`
- `map_transaction`
- `map_user`
- `top_transaction`
- `top_user`

### Dimension Tables

- `Dim_State`
- `Dim_Date`
- `Dim_District`
- `Dim_Transaction_Type`
- `Dim_Brand`

### Analytical Techniques

- Data cleaning and preprocessing.
- Data transformation using Power Query.
- Relationship management and data modeling.
- DAX-based KPI development.
- Time-based trend analysis.
- Comparative and geographical analysis.
- Interactive filtering and drill-down analysis.

---

## 💡 Skills Demonstrated

Through this project, I applied and strengthened my skills in:

- Data Analytics
- Business Intelligence
- Microsoft Power BI
- Power Query
- DAX
- Data Cleaning
- Data Transformation
- Data Modeling
- KPI Development
- Data Visualization
- Trend Analysis
- Business Insights and Data Storytelling

---

## 📂 Repository Structure

```text
PhonePe-Pulse-Digital-Payments-Analytics/
│
├── Dashboard/
│   └── PhonePe_Pulse_Analytics.pbix
│
├── Screenshots/
│   ├── executive-overview.png
│   ├── transaction-analysis.png
│   ├── user-device-insights.png
│   ├── growth-trend-analysis.png
│   └── state-wise-analysis.png
│
└── README.md
```

---

## 🚀 How to Explore the Project

1. Clone or download this repository.
2. Open the `Dashboard` folder.
3. Download the Power BI `.pbix` file.
4. Open it using Microsoft Power BI Desktop.
5. Explore the five dashboard pages.
6. Interact with slicers, filters, charts, KPIs, and the India Shape Map.

---

## 📚 Data Source

**PhonePe Pulse – Official GitHub Repository**

https://github.com/PhonePe/pulse

The project uses historical PhonePe Pulse data for educational and analytical purposes.

Please refer to the original data repository for its applicable licensing and attribution requirements.

---

## 👨‍💻 Author

**Priyank Mishra**

B.Tech – Data Science

**Areas of Interest:**
- Data Analytics
- Business Intelligence
- Data Visualization
- Statistical Analysis

**Technical Skills:**
Python | SQL | Excel | Power BI | Pandas | NumPy | Statistics

---

## ⭐ Feedback & Contributions

Suggestions, feedback, and discussions are welcome!

If you find this project useful, consider giving the repository a ⭐.

Thank you for visiting!

