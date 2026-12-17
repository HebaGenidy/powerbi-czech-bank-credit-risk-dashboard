# 🏦 Czech Bank — Banking & Credit Risk Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop%20%26%20Service-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-0B2545?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-539173?style=for-the-badge)
![UI/UX](https://img.shields.io/badge/UI%2FUX-HTML%2FCSS%20Dark%20Mode-15221C?style=for-the-badge)

An end-to-end interactive **4-page Power BI Dashboard** analyzing Czech Bank’s financial operations, liquidity, customer transaction behavior, and loan default risk across **1M+ transactions**, **5,369 clients**, **4,500 accounts**, and **682 loans** (1993–1998).

> **Milestone Project:** Built as the final Power BI track graduation project during the Data Analysis Diploma at **EraaSoft**.

---

## 📋 Table of Contents
- [Business Problem & Objectives](#-business-problem--objectives)
- [Dashboard Architecture & Pages](#-dashboard-architecture--pages)
- [Key Business Insights](#-key-business-insights)
- [Strategic Recommendations](#-strategic-recommendations)
- [Data Modeling & Technical Stack](#-data-modeling--technical-stack)
- [Repository Structure](#-repository-structure)
- [Author & Connect](#-author--connect)

---

## 🎯 Business Problem & Objectives

A commercial bank's profitability relies on balancing **deposit liquidity**, **lending yield**, and **credit risk control**. Using the Czech Financial Dataset (Berka Dataset), this project answers three core executive questions:

1. **Liquidity Health:** Is the bank maintaining sustainable net cash inflows across its account base?
2. **Credit Risk Drivers:** Where are loan defaults concentrated (loan duration, issuance year, or regional socio-economic factors)?
3. **Revenue & Cost Optimization:** What cross-selling and digital automation opportunities exist within the current customer base?

---

## 🖥️ Dashboard Architecture & Pages

Designed with a custom **Dark Mode & Sage Mint (`#539173`)** executive theme, featuring dynamic HTML/CSS navigation sidebars, custom KPI cards, and cross-page synced filters:

### 1. Executive Overview
* **KPIs:** Total Clients (`5,369`), Net Cash Flow (`197.2M CZK`), Loan Portfolio (`103.3M CZK`), and Default Rate (`11.1%`).
* **Visuals:** Transaction Volume by Operation (`VKLAD`, `VYBER`, etc.), Loan Portfolio Risk Split, Accounts by Statement Frequency, and New Account Openings trend (1993–1998).

### 2. Loan & Risk Analysis
* **KPIs:** Total Loans (`682`, avg `151K CZK`), Loan Portfolio (`103.3M CZK`), Defaulted Amount (`15.6M CZK` across `76` bad loans), and Default Rate (`11.1%`).
* **Visuals:** Default Rate by Loan Duration (12–60 months), Annual Loan Issuance Volume (1993–1998), Defaulted Amount Share by Czech Region, and Socio-Economic Impact scatter analysis (Average Salary vs. Unemployment Rate).

### 3. Customer & Behavior
* **KPIs:** Issued Cards (`892`), Card Penetration (`<20%`), Average Account Balance, and Recurring Standing Orders volume.
* **Visuals:** Card tier distribution (`Classic`, `Junior`, `Gold`), spending behavior patterns, and standing order categories (household, insurance, leasing, loan payments).

### 4. Final Recommendations (Executive Strategy Board)
* A structured **2×2 Actionable Strategy Grid** paired with a **Projected Business Impact Bar** quantifying expected savings and growth targets.

*(Tip: Upload screenshots of the 4 dashboard pages to an `assets/` folder in this repository and link them here using `![Page Name](assets/page1.png)`.)*

---

## 🔍 Key Business Insights

1. **Strong Liquidity vs. Elevated Default Exposure:** The bank generates a healthy **+197.2M CZK Net Cash Flow**, yet loses **15.6M CZK** to defaults—an **11.1% default rate** across its 103.3M CZK loan portfolio.
2. **The 60-Month Loan Risk Spike:** Default probability increases steadily with loan duration, peaking in **48–60 month terms** where borrowers lack sufficient deposit history.
3. **1997 Lending Surge & Regional Vulnerability:** Loan issuance peaked in **1997** (>30M CZK), while default concentration correlates strongly with districts experiencing **higher unemployment and lower average salaries** compared to stable hubs like *Prague* and *South Moravia*.
4. **Untapped Credit Card Cross-Sell (<20% Penetration):** Over **80% of active bank accounts** do not hold a credit card despite strong liquidity, representing a major high-margin revenue gap.
5. **Cash-Heavy Transaction Mix:** Traditional cash withdrawals (`VYBER`) still dominate transaction volume over automated standing orders, driving higher branch operational costs.

---

## 💡 Strategic Recommendations

| Priority | Strategic Initiative | Target Metric | Projected Impact |
| :--- | :--- | :--- | :--- |
| **01 • Credit Risk** | Tighten underwriting on **60-month loans** (require 6-month consistent deposit history & risk-adjusted interest tiers in high-unemployment districts). | Default Rate Reduction | **-2.5% to -3.5%** (~**3.8M CZK** saved) |
| **02 • Cross-Sell** | Launch **pre-approved Classic & Gold card campaigns** targeting high-balance clients (`>50K CZK`). | Card Penetration | **19.8% ➔ 32.0%** (**+550** new cards) |
| **03 • Retention** | Incentivize **automated standing orders** via monthly statement fee waivers (`POPLATEK MESICNE`). | Automated Volume | **+18%** recurring payment retention |
| **04 • Expansion** | Reallocate branch acquisition budgets toward **high-salary, low-default regions** (*Prague*, *Central Bohemia*, *South Moravia*). | Risk-Adjusted ROI | **+15%** portfolio yield growth |

---

## 🛠️ Data Modeling & Technical Stack

* **Power Query (ETL):**
  * Cleaned and transformed 8 relational tables (`account`, `client`, `disp`, `card`, `loan`, `order`, `trans`, `district`).
  * Translated Czech banking codes (`PRIJEM` = Credit/Deposit, `VYDAJ`/`VYBER` = Withdrawal, `POPLATEK MESICNE` = Monthly Statement) into business-friendly labels.
  * Standardized historical date formats and engineered loan `Risk Status` classifications (`Good Loan` vs. `Bad Loan (Default)`).
* **Star Schema & DAX:**
  * Designed a clean Star Schema with a dedicated `Calendar` table and centralized `_Measures` table.
  * Resolved ambiguous multi-path filtering between `district`, `client`, and `account` using **`USERELATIONSHIP(account[district_id], district[district_id])`**.
  * Engineered time-intelligence and risk measures (`Net Cash Flow`, `Default Rate %`, `Loan Amount YoY %`, `New Accounts`).
* **Custom UI/UX Engineering:**
  * Built custom HTML/CSS visual measures for the dynamic navigation sidebar, hero banner, KPI cards, and executive recommendation cards.
  * Implemented seamless page navigation using transparent overlay buttons with hover states.

