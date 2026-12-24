# Banking Customer & Transaction Analysis

### Dashboard Link

[Open in Power BI](https://app.powerbi.com/groups/me/reports/75a834dc-0716-401c-99c2-0d3932ad0fc9/63ef8a6dc07ada4b7514?redirectedFromSignup=1&experience=power-bi) · Power BI may require sign-in. [View screenshots below](#report-snapshot).

## Problem Statement

Do debits and credits occur equally often, and which customer groups account for the largest share of this sample?

I combined **customer, account and transaction records** in SQL Server to study payment activity and balances in **Power BI**.

**Power BI | Perplexity | SQL Server | SQL | DAX | Power Query**

### Steps followed

- **Step 1.** Corrected date inconsistencies across three SQL Server tables before joining them.

- **Step 2.** Used left joins to combine customers, accounts and transactions, then reviewed missing values in Power Query.

- **Step 3.** Grouped customers by age and compared debit and credit activity using a dedicated measures table.

**How to check the result**

Compare debit and credit counts first. Then switch to monthly transaction value to see how much money moved.

**Calculation**

```text
Debit share = Debit transaction count / Total transaction count
```

## Report Snapshot

- [**Report page 1**](Dashboard-Screenshots/Page-1.jpg)
- [**Report page 2**](Dashboard-Screenshots/Page-2.jpg)

![Report page 1](Dashboard-Screenshots/Page-1.jpg)

![Report page 2](Dashboard-Screenshots/Page-2.jpg)

## Insights

### [1] Transaction mix

Debits and credits each accounted for about **half of transactions**. Equal counts can still represent different amounts.

### [2] Monthly value

Monthly transaction value ranged from about **2.7M to 3.0M**, a difference of roughly **0.3M**.

### [3] Customer ages

The two largest groups were **26–35** and **36–50**. These results describe **10,000 synthetic records** across three tables.

## Project Files

- [`Power BI report (.pbix)`](./Project%20%28Using%20AI%20Tools%20-%20Combined%20Banking%20Dataset%29%20PowerBI.pbix) — Open the model and visuals in Power BI Desktop.
- [`Dashboard-Screenshots/`](Dashboard-Screenshots/) — 2 report pages available without signing in.

### Author

**Abhishek Singh Janawa**

🔗 [**GitHub Repository**](https://github.com/Abhisingh-code/Project-CombinedBankingDataAnalysis-UsingAI-SQLserverPowerBI) · [LinkedIn](https://www.linkedin.com/in/abhishek-singh-janawa-6b717415a/)
