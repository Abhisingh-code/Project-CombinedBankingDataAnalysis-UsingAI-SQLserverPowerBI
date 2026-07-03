## Combined Banking Data Analysis Dashboard

Dashboard Link : https://app.powerbi.com/groups/me/reports/75a834dc-0716-401c-99c2-0d3932ad0fc9/63ef8a6dc07ada4b7514?redirectedFromSignup=1&experience=power-bi

## Problem Statement

The objective of this dashboard is to analyze banking customer data and transaction behavior to gain meaningful insights into account distribution, customer demographics, and financial trends. 

This dashboard helps stakeholders understand how customers interact with banking services by analyzing transaction types, balances, and monthly activity. It also highlights inactive accounts and identifies patterns in financial inflow and outflow and also to monitor financial performance, identify high-value customers, and detect inactive accounts. The dashboard supports data-driven decision-making by offering clear insights into customer behavior and banking operations.


### Steps Followed

Step 1 : Created dataset using 'Perplexity' for 10,000 records and also generated SQL queries(for creating table and inserting data into it) with the help of 'Perplexity'.  

Step 2 : open 'SQL Server Management Studio' and created a database and created tables named 'Customers Table', 'Accounts Table', 'Transactions Table' and then inserted data into the tables.

Step 3 : Removed date Inconsistencies in tables named 'Customers Table', 'Accounts Table' and 'Transactions Table' by writing update statements for all three tables to bring date in (MM/DD/YYYY) format with the help of 'Preplexity'.

Step 4 : combined tables named 'Customers Table', 'Accounts Table' and 'Transactions Table' using columns name in each tables and created one single table named 'Combined Banking Dataset' by applying Left join in SQL query with the help of 'Perplexity'(there a lot of null values Starting from column: Account_AccountID because there were certain AccountID which existed in 'Transaction Table' but didn't exist in 'Account Table' and will be taken care of in PowerBI).

Step 5 : Loaded Data into powerBI Desktop from 'SQL Server Management Studio'.

Step 6 : Open power query editor & in view tab under Data preview section, check "column distribution", "column quality" & "column profile" options.

Step 7 : Also since by default, profile will be opened only for 1000 rows so you need to select "column profiling based on entire dataset".

Step 8 : Data Cleaning: 

(i) In 'Description' column null was replaced with (Unknown), 

![Description](https://github.com/Abhisingh-code/Uploadingimages/blob/05675d3b79e7a521e3d017631946f7a9fea254ba/PJ-AI-DES.jpg)

(ii) In 'Currency' column 'usd' was replaced with 'USD',

![Currency](https://github.com/Abhisingh-code/Uploadingimages/blob/05675d3b79e7a521e3d017631946f7a9fea254ba/PJ-AI-CUR.jpg)

(iii) In 'AccountType' column 'current' was replaced with 'Current',

![AccountType](https://github.com/Abhisingh-code/Uploadingimages/blob/05675d3b79e7a521e3d017631946f7a9fea254ba/PJ-AI-ACCTY.jpg)

(iv) An error occurred when 'TransactionDate' (text) type was changed to (Date) type for removing the error(Clicked on 'abc' text type and Under Locale, under Data Type select (Date) and under Locale select [English (United States)]. this error occurred because PowerBI tries to convert a column into a date type depending upon the region selected in the system).

![TransactionDate](https://github.com/Abhisingh-code/Uploadingimages/blob/05675d3b79e7a521e3d017631946f7a9fea254ba/PJ-AI-TD.jpg)

(v) For 'OpenDate' and 'DateofBirth' Columns same process was done as 'TransactionDate' column.

(vi) In 'Name' column null values were replaced with unknown.

![Name](https://github.com/Abhisingh-code/Uploadingimages/blob/05675d3b79e7a521e3d017631946f7a9fea254ba/PJ-AI-NAME.jpg)

Step 9 : A Measures Table was Created to represent DAX/calculated column and KPIs for:


# Page 1

    (1) Count of Transactions(DAX)
           COUNT(CombinedBankingDataset[TransactionID]) 

    * A 'Pie chart' was created to represent "Count of Transactions by Transaction Type"('TransactionType' was added in Legends and 'Count of Transactions' was added in Values)  

    (2) Monthly Transactions Amount(DAX)
            CALCULATE(SUM(CombinedBankingDataset[Amount]), ALLEXCEPT(CombinedBankingDataset, CombinedBankingDataset[TransactionDate].[Month]))

    * An 'Area chart' was added to represent "Monthly Transactions Amount by Month"('TransactionDate' was added in x-axis and only month was represented and ' Monthly Transactions Amount' was added in y-axis).

    (3) Top N filtering is used here 
      
    * A 'Stacked bar chart' was Created to represent "Total Amount by Name" ('Name' was added in y-axis and 'Amount'(Sum) was added in x-axis) and under filters pane, under names select all and uncheck unknown box and then in add data fields here add 'Name' select TOP N to represent top 2 names and under by values add Amount(Sum).   

    (4) Total Balance(DAX)
           SUM(CombinedBankingDataset[Balance])
   
    * A 'Clustered column chart' was created to represent "Total Balance by AccountType" ('AccountType' was added in x-axis and 'Total Balance' was added in y-axis) 

    (5) Inactive Accounts(DAX) 
        CALCULATE(DISTINCTCOUNT(CombinedBankingDataset[Account_AccountID]), FILTER(VALUES(CombinedBankingDataset[Account_AccountID]), CALCULATE(MAX(CombinedBankingDataset[TransactionDate]))< TODAY()-90))
  
     * A 'Line chart' was added to represent "Inactive Accounts by Year and Month" ('TransactionDate' was added in x-axis and only year and month was represented and 'Inactive Accounts' was added in y-axis) 


# Page 2

    (1) Customers Count by Gender(DAX)
           DISTINCTCOUNT(CombinedBankingDataset[CustomerID])

    * A 'Donut chart' was created to represent "Number Customers by Gender"('Gender' was added in Legends and 'Customers Count by Gender' was added in Values) 

    (2) Column using DAX
    
        (i) Customer Age(DAX)
               DATEDIFF(CombinedBankingDataset[DateOfBirth], TODAY(), YEAR)

![CustomerAge](https://github.com/Abhisingh-code/Uploadingimages/blob/fe5225bfd6be3aae5c468d9f5cffd2f6fdbcfb59/PJ-AI-CuAge.jpg)

        (ii) Customer Age Group(DAX) 
               SWITCH(TRUE(), [Customer Age]<=25, "â‰¤25", [Customer Age]<=35, "26-35", [Customer Age]<=50,"36-50","51+")

![CustomerAgeGroups](https://github.com/Abhisingh-code/Uploadingimages/blob/fe5225bfd6be3aae5c468d9f5cffd2f6fdbcfb59/PJ-Ai-CuAGp.jpg)

    * A 'Stacked column chart' was created to represent "Number of Customers by Age Group"('Customer Age Group' was added in x-axis and 'CustomerID'(Count) was added in y-axis)

    (3) Account Count by Type(DAX) 
           COUNT(CombinedBankingDataset[Account_AccountID])

    * A "Tree Map" was created to represent "Account Count by Type by Account Type"('AccountType' was added in categories and 'Account Count by Type' was added in values)

    (4) A 'Stacked bar chart' was Created to represent "Total Balance by Name" ('Name' was added in y-axis and 'Balance'(Sum) was added in x-axis) 

    (5) Monthly Transactions Balance(DAX) 
             CALCULATE(SUM(CombinedBankingDataset[Balance]), ALLEXCEPT(CombinedBankingDataset, CombinedBankingDataset[TransactionDate].[Month]))

    * An 'Area chart' was added to represent "Monthly Transactions Balance by Month"('TransactionDate' was added in x-axis and only month was represented and ' Monthly Transactions Balance' was added in y-axis).

Step 10 : Published the report to Power BI Service

Snapshot of Dashboard(Power BI Service)

![Page 1](https://github.com/Abhisingh-code/Uploadingimages/blob/0ba68289d72a5682f3fe05224c37520e967d46a5/PJ-AI-PAGE%201.jpg)

![Page 2](https://github.com/Abhisingh-code/Uploadingimages/blob/0ba68289d72a5682f3fe05224c37520e967d46a5/PJ-AI-PAGE%202.jpg)


## Insights

Total transactions are equally distributed between Debit and Credit transactions (~50% each)

Monthly transaction amounts fluctuate between approximately 2.7M to 3.0M across the year

Customer distribution shows major concentration in age groups 26–35 and 36–50

Savings and Current accounts are equally distributed among customers

Some customers show significantly negative balances, indicating higher withdrawals or liabilities

Inactive accounts are observed periodically across months, indicating potential churn risk
