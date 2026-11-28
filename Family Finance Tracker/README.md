# 💷 Family Finance Tracker

An Excel budgeting and cash-flow tool designed around the slightly inconvenient fact that household income does not always arrive neatly once a month.

I built this because a standard monthly budget can show that the numbers work overall while completely missing **when** the money arrives and **when** bills need to be paid. Wages, Universal Credit, Child Benefit and DLA can all follow different payment patterns, and weekends or bank holidays can move payment dates. This tracker combines monthly budgeting with pay-cycle cash flow so the user can see both the overall position and whether the right money is available at the right time.

## 📊 What the Workbook Does

The workbook includes:

- A guided **Start Here** page and colour-coded user inputs
- Household setup for one or two adults
- Support for no earnings, one job or two jobs
- Optional Child Benefit, Universal Credit and DLA income
- Weekly, monthly and four-weekly payment patterns
- Automatic adjustments when pay dates fall on weekends or England and Wales bank holidays
- One-off income such as bonuses, refunds or gifts
- A zero-based budget where every pound is given a job
- Bills, savings, spending, subscriptions and debt tracking
- Budget-versus-actual monitoring
- Pay-cycle cash-flow checks to highlight shortfalls before the next payment
- A 14-month planning view
- A 12-month income outlook showing five-Monday months, double DLA months and altered payment dates
- An automatically updating dashboard with six charts

## 🧭 Workbook Tabs

### Start Here
A guided overview of the tracker, the order in which to complete it and the meaning of the input colours.

### Household Setup
The main input page for household details, benefits, jobs, one-off income and England and Wales bank holidays.

### Outgoings
A structured register for bills, savings, spending, subscriptions and debts, including due dates, budgeted amounts, actual payments and outstanding debt.

### Budget Planner
The selected month's income calendar, zero-based budget and optional spending envelopes. It also shows the relevant pay-cycle cash-flow position.

### Pay Day Plan
A calculated view of wage and Universal Credit estimates, the remainder of the current pay month, the following month's budget and what each pay cycle must cover.

### Cash Flow
A forward-looking pay-cycle plan showing money in, bills due, envelopes, shortfalls and the running balance across 26 cycles.

### Month Plan
A 14-month comparison of income, regular outgoings, envelopes and the amount left to allocate.

### Income Outlook
A 12-month forecast by income source, including payment-date changes, five-Monday Child Benefit months and months containing two DLA payments.

### Dashboard
A summary of income, budgeted spending, actual spending, savings, debt and the amount still to allocate, supported by six automatically updating charts.

The technical **Settings** and **Chart Data** sheets are hidden because they support the calculations and dashboard rather than requiring user input.

## ✅ How to Use It

1. Read **Start Here**.
2. Complete the yellow cells on **Household Setup**.
3. Check the England and Wales bank-holiday list and add future dates when required.
4. Add regular bills, savings, spending, subscriptions and debts to **Outgoings**.
5. Choose the planning month on **Budget Planner**.
6. Allocate the remaining income until **Left to Give a Job** reaches £0.00.
7. Review **Pay Day Plan** and **Cash Flow** for any periods that run short.
8. Use **Month Plan**, **Income Outlook** and **Dashboard** to review the longer-term position.

Yellow cells are intended for user input. White and grey calculated cells contain formulas and should normally be left alone.

## 🛠️ Excel Skills Demonstrated

- Structured Excel Tables
- Named ranges
- LET, IF and IFERROR
- INDEX and MATCH
- SUMIF, SUMIFS and SUMPRODUCT
- DATE, EDATE, EOMONTH, WEEKDAY and WORKDAY
- TEXTJOIN and SORTBY
- Data validation and dropdown lists
- Conditional formatting
- Dynamic dashboard calculations
- Chart support tables
- Multi-sheet data modelling
- Cash-flow forecasting and exception checking

## 🔍 Design Approach

The workbook separates user inputs from the calculation engine. Household details, income settings and outgoings are entered once and linked through the planning, cash-flow and dashboard sheets.

The aim was not simply to total income and expenditure. It was to answer the more useful question:

> **Will the right money be available when each payment is due?**

The workbook therefore models individual payment dates, bank-holiday changes, four-weekly income and pay cycles that cross calendar-month boundaries rather than treating every month as one single pot.

## 💻 Compatibility

The workbook is designed for **Microsoft Excel 365 or Excel 2021 and later**. It uses newer functions including `LET`, `TEXTJOIN` and `SORTBY`, so some calculations or dashboard features may not work correctly in older Excel versions or other spreadsheet applications.

## ⚠️ Important Notes

The workbook in this repository is a blank portfolio template and does not contain personal household, client or commercially sensitive information.

The Universal Credit figure is a simplified planning estimate based on the entitlement, work allowance and taper entered by the user. It is not a full benefit-entitlement calculation and should be checked against the user's Universal Credit statement.

Benefit rates, rules and bank-holiday dates can change. The template includes official 2026/27 Child Benefit and DLA rates for demonstration, but users should check current information on GOV.UK and update the yellow input cells when required. Forecasts continue using the entered rates until they are changed.

This workbook is a personal planning tool and does not provide financial or benefits advice.

## 🤖 AI Use

I designed the purpose, structure, requirements and user journey for the workbook. Microsoft Copilot was used as a development assistant while I built and refined parts of the formula logic, tested edge cases, improved the instructions and carried out workbook checks.

I reviewed the outputs, made the final design decisions and tested the finished workbook.
