# ABC-Capital-Financial-Performance-Analysis
# ABC Corp - Financial Performance Analysis (Power BI)

## Overview
An enterprise financial intelligence dashboard that tracks company
performance across revenue, profitability, budget variance, cash flow,
and department results. It also includes scenario-based forecasting.

## Data Model (Star Schema)
- Fact tables: Fact_Transactions, Fact_Budget, Fact_CashFlow, Fact_CapEx
- Dimension tables: Dim_Calendar, Dim_Department, Dim_Region,
  Dim_Account, Dim_Scenario

## Dashboard Pages
1. Executive Summary - Revenue, EBITDA, Net Profit, Net Margin %,
   Free Cash Flow, cumulative cash flow, budget variance
2. KPI Overview - Gross Profit, COGS, OPEX, Depreciation, Interest, Tax,
   Operating Margin %, Contribution Margin
3. Dynamic P&L Statement - Actual vs Budget with variance and variance %
4. Scenario & Forecasting - What-if analysis using Revenue Growth %,
   Expense Inflation %, and Tax Rate %
5. Cash Flow Dashboard - Operating, Investing, and Financing cash flow,
   waterfall, opening and closing cash
6. Department Performance - Profit, contribution margin, CapEx,
   headcount, and salary cost by department

## Key DAX Measures
Total Revenue, Gross Profit, EBITDA, Net Profit, Net Margin %,
Operating Margin %, Budget Variance, Variance %, Free Cash Flow,
Cumulative Cash Flow, Scenario Revenue / EBITDA / Net Profit.

## Key Insights
- [Which department was most profitable?]
- [Where was the biggest budget variance?]
- [What did the cash flow trend show?]

## Tools
Power BI, DAX, Power Query
