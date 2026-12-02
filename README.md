# 📊 ABC Capital: Enterprise Financial Intelligence Dashboard

A dynamic, interactive Power BI dashboard built to analyze company financial performance, covering revenue, profitability, budget vs actual variance, cash flow, scenario forecasting, and department-wise results.

---

## 📝 Short Description / Purpose

The ABC Capital Financial Performance Dashboard is a 6-page Power BI report that helps finance teams and management track key financial KPIs, compare actual results against budget, and forecast outcomes under different business scenarios. It is intended for finance analysts, department heads, and business leaders who need a single, interactive view of company performance to support faster, data-driven decisions.

---

## 🛠️ Tech Stack

The dashboard was built using the following tools and technologies:<br>
- 📊 **Power BI Desktop**: main platform used for report creation and visualization.<br>
- 📂 **Power Query**: data cleaning and transformation layer.<br>
- 🧠 **DAX (Data Analysis Expressions)**: calculated measures for revenue, EBITDA, margins, variances, cash flow, and scenario logic.<br>
- 📝 **Data Modeling**: star-schema model with fact and dimension tables, with relationships set up for cross-filtering and aggregation.<br>
- 📁 **File Format**: `.pbix` for development and `.png` for dashboard previews.

---

## 🗄️ Data Source

**Source:** [Add source, e.g. Kaggle / synthetic dataset / company sample data]

The data is organized as a star schema:

| Type | Tables |
|------|--------|
| Fact tables | `Fact_Transactions`, `Fact_Budget`, `Fact_CashFlow`, `Fact_CapEx` |
| Dimension tables | `Dim_Calendar`, `Dim_Department`, `Dim_Region`, `Dim_Account`, `Dim_Scenario` |
| Helper tables | `PnL_Lines`, `CF_Steps`, what-if parameters (Revenue Growth %, Expense Inflation %, Tax Rate %) |

---

## ✨ Features / Highlights

### 🔹 Business Problem
Finance teams often work with scattered reports and spreadsheets, which makes it hard to see how the business is really performing.

Key questions such as:
- How are revenue, EBITDA, and net profit trending against budget?
- Which departments are driving or hurting profitability?
- How healthy is the company's cash position?
- What happens to profit if revenue growth, expenses, or tax rates change?

...are difficult to answer quickly from raw transaction data.

### 🔹 Goal of the Dashboard
To deliver an interactive financial reporting tool that:
- Tracks core financial KPIs in one place.
- Compares actual vs budget and highlights variances.
- Supports planning through what-if scenario forecasting.
- Shows cash flow movement and department-level performance.

### 🔹 Walkthrough of Key Visuals

**1. Executive Summary**
- KPI cards: Total Revenue, EBITDA, Net Profit, Net Margin %, Free Cash Flow.
- Slicers for Region, Department, and Date.
- Cumulative cash flow trend, revenue trend, and budget variance view.
- Scenario vs department comparison table.

**2. KPI Overview**
- Detailed KPI cards: Gross Profit, COGS, OPEX, Depreciation, Interest, Tax, Other Income.
- Operating Margin %, Contribution Margin, Budget Revenue, Operating Cash Flow, Variance %.

**3. 🟡 Dynamic P&L Statement**
- P&L table showing Actual, Budget, Variance, and Variance % by line item.
- Year and Date slicers for dynamic filtering.

**4. 🟠 Scenario & Forecasting**
- What-if parameters: Revenue Growth %, Expense Inflation %, Tax Rate %.
- Scenario Revenue, Scenario EBITDA, Scenario Net Profit, and Scenario Cash Flow.
- Actual vs scenario comparison by department and over time.

**5. 🔵 Cash Flow Dashboard**
- Waterfall chart of net cash flow by cash type.
- Opening Cash, Operating, Investing, Financing Cash Flow, and Closing Cash.
- Net cash flow vs closing cash trend.

**6. 🟣 Department Performance**
- Department profit and contribution margin (%).
- CapEx share by department.
- Average headcount vs salary cost.

### 🔹 Business Impact & Insights
- **Budget Control:** Finance teams can quickly spot where actuals differ from budget and why.
- **Profitability Analysis:** Management can identify the highest- and lowest-performing departments.
- **Cash Management:** The waterfall and closing cash views show where cash is generated and used.
- **Strategic Planning:** Scenario analysis helps estimate the impact of growth, inflation, and tax changes before decisions are made.

**Key findings:** *(replace with your own results)*
- [Top-performing department and its profit / margin]
- [Largest budget variance and the line item behind it]
- [Cash flow trend and closing cash position]

---

## 🖼️ Screenshots / Demos

### Executive Summary
![Executive Summary](https://github.com/Paliwal-rupesh/ABC-Capital-Financial-Performance-Analysis/blob/main/ABC%20Capital%20Executive%20Summary.png?raw=true)

### Dynamic P&L Statement
![Dynamic P&L Statement](ABC%20Capital%20Dynamic%20P%26L%20Statement.png)

### Cash Flow Analysis
![Cash Flow Analysis](ABC%20Capital%20Cashflow%20Analysis.png)

### Department Performance
![Department Performance](ABC%20Capital%20Department%20Performance%20Analysis.png)

### Scenario & Forecasting Analysis
![Scenario & Forecasting Analysis](ABC%20Capital%20Scenario%20and%20Forecasting%20Analysis.png)

---

## 📁 Repository Files
- Power BI report file (`ABC Capital Financial Performance Analysis Project.pbix`)
- Dashboard screenshots (`.png`)
- `README.md`: project documentation
