# Retail-Banking-Transaction-Analysis-Using-SQL
# 🏦 Retail Banking Transaction Analysis | SQL Project

A MySQL-based data analytics project exploring retail banking customers, branches, accounts, transactions, loans, loan repayments, and card usage.

**Database:** `retail_banking_analysis`  
**SQL dialect:** MySQL  
**Author:** Aniket Chaudhari

---

## 📌 Project Overview

This project builds a relational retail banking database and uses SQL queries to examine customer profiles, account usage, transaction patterns, loan portfolios and repayments, and card engagement.

The SQL script includes database creation, seven table definitions, primary-key and foreign-key constraints, schema/table verification, row-count checks, and analytical queries grouped into project sprints.

## 🎯 Business Objectives

- Understand customer profiles, segments, KYC status, and activity.
- Compare account types, balances, interest rates, and branch activity.
- Analyze transaction volume, value, channels, descriptions, and monthly trends.
- Evaluate loan types, purposes, amounts, outstanding balances, and repayment behaviour.
- Examine card types, limits, outstanding balances, reward points, and networks.
- Use relational SQL analysis to support banking operations and product decisions.

## 🧱 Database Schema

The SQL script creates these seven tables:

| Table | Role | Primary key |
|---|---|---|
| `branches` | Branch details and location | `branch_id` |
| `customers` | Customer profile and segmentation | `customer_id` |
| `accounts` | Customer accounts and balances | `account_id` |
| `loans` | Loan details and outstanding balances | `loan_id` |
| `loan_payments` | Loan repayment records | `payment_id` |
| `cards` | Cards linked to accounts | `card_id` |
| `transactions` | Account transaction records | `transaction_id` |

### Relationship overview

```mermaid
erDiagram
    BRANCHES ||--o{ ACCOUNTS : maintains
    CUSTOMERS ||--o{ ACCOUNTS : owns
    BRANCHES ||--o{ LOANS : issues
    CUSTOMERS ||--o{ LOANS : receives
    LOANS ||--o{ LOAN_PAYMENTS : has
    ACCOUNTS ||--o{ CARDS : linked_to
    ACCOUNTS ||--o{ TRANSACTIONS : records
```

The relationships above reflect the foreign keys declared in the supplied SQL script.

## 🔍 Analysis Areas & Questions

The supplied script contains analysis questions numbered **Q11–Q74** (64 numbered questions), organized as follows:

| Area | Questions | Focus |
|---|---:|---|
| Basic data exploration | Q11–Q20 | Customer/account counts, types, active customers, completed transaction amount, loan/card types, outstanding loan balance |
| Customer profile & segmentation | Q21–Q32 | Segment, gender, city/state, income, credit score, activity, KYC, customer tenure |
| Account usage & branch activity | Q33–Q40 | Account types, average/total balances, customer account counts, branch activity, interest rates, account status |
| Transaction patterns | Q41–Q50 | Transaction types, amounts, channels, descriptions, monthly trends, active accounts, customer segments |
| Loan performance & repayment | Q51–Q62 | Loan types/purposes, loan amounts, balances, tenure, branch comparisons, payment delays, penalties, payment methods |
| Card usage & product engagement | Q63–Q74 | Card types, credit limits, balances, active cards, reward points, networks, multiple-card accounts |

## 🧠 SQL Concepts Demonstrated

- Database and table creation: `CREATE DATABASE`, `CREATE TABLE`
- Primary keys and foreign keys
- Schema inspection: `SHOW TABLES`, `DESCRIBE`
- Metadata inspection using `INFORMATION_SCHEMA`
- Data exploration: `SELECT`, `DISTINCT`, `WHERE`, `ORDER BY`
- Aggregations: `COUNT`, `SUM`, `AVG`
- Grouped analysis: `GROUP BY`, `HAVING`
- Multi-table analysis using `JOIN`
- Date analysis using `DATE_FORMAT` and `TIMESTAMPDIFF`
- Combining table counts using `UNION ALL`
- Top-N analysis using `ORDER BY` and `LIMIT`
- Subqueries

**Note:** The supplied script does not currently demonstrate CTEs or window functions. Add them only if you implement and test those queries.

## 🔄 Project Workflow

```mermaid
flowchart TD
    A[Create retail_banking_analysis database] --> B[Create seven relational tables]
    B --> C[Define primary and foreign keys]
    C --> D[Verify tables and relationships]
    D --> E[Check table row counts]
    E --> F[Explore customers and accounts]
    F --> G[Analyze transactions and loans]
    G --> H[Analyze loan payments and cards]
    H --> I[Document verified findings]
```

## 📁 Repository Structure

```text
retail-banking-transaction-analysis-sql/
├── README.md
├── sql/
│   └── Retail_Banking_Transaction_Analysis.sql
├── data/
│   └── README.md
├── documentation/
│   ├── data-dictionary.md
│   ├── business-questions.md
│   └── validation-notes.md
└── screenshots/
    └── README.md
```

## ▶️ How to Run

1. Install MySQL Server and MySQL Workbench.
2. Open `sql/Retail_Banking_Transaction_Analysis.sql` in MySQL Workbench.
3. Review the script and run the database/table setup section first.
4. Import your source data into the seven tables, if the data is maintained separately.
5. Verify table structures, foreign-key relationships, and row counts.
6. Run the analytical queries and review their outputs.
7. Save genuine query-result screenshots and document findings.

## ⚠️ Validation Notes Before Publishing

A review of the supplied SQL script found two references in the loan-payment analysis that do not match the `loan_payments` table definition:

- **Q59** filters on `lp.due_date`, but the table definition does not declare a `due_date` column. It declares `payment_date` and `days_late`.
- **Q60** sums `lp.penalty_amount`, but the declared column is `penalty`.

Resolve these query/schema mismatches and execute the full script successfully before presenting those results as validated. Also confirm that the source data is loaded and that all seven row counts are non-zero where expected.

The script contains `CREATE DATABASE` and `CREATE TABLE` statements. If you rerun it against an existing database, handle existing objects deliberately rather than assuming a clean environment.

## 📊 Results & Screenshots

Add actual MySQL Workbench result screenshots to `screenshots/` and embed them here. Suggested screenshots:

- Customer segmentation and KYC analysis
- Account balances by account type
- Monthly transaction trend
- Transaction volume by channel
- Loan portfolio by loan type
- Loan repayment and penalty analysis
- Card usage and reward-point analysis

Example Markdown image syntax:

```md
![Monthly transaction analysis](screenshots/monthly-transaction-analysis.png)
```

No result screenshots or source-data files were included with the supplied `.sql` file, so this README does not invent query outputs, KPI values, or business findings.

## 💡 Business Value

When executed against complete and validated data, this analysis can help banking stakeholders understand customer segments, account activity, transaction channel usage, loan exposure and repayment behaviour, and card engagement.

Add quantified conclusions only after running the queries against your actual dataset.

## 👨‍💻 Author

**Aniket Chaudhari**  
B.Tech Computer Science | Data Analytics

**Skills:** MySQL · SQL · Relational Database Design · Joins · Aggregations · Subqueries · Date Functions · Data Analysis

---

If you find this project useful, consider giving the repository a ⭐.
