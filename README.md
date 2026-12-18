# LedgerLens — Core Banking Data Analytics (Oracle SQL)

A hands-on **Oracle SQL** portfolio project that models a core banking system — branches, customers, accounts, and transactions — and answers real business questions using joins, aggregates, constraints, and analytical queries.

> **Note:** This is a learning/portfolio project. It is not a production banking system and does not process real transactions.

---

## Overview

**LedgerLens** simulates a bank's core data layer with four normalized tables and a curated dataset. It demonstrates:

- Relational database design with primary keys, foreign keys, unique constraints, check constraints, default values, and identity columns
- Realistic seed data for branches, customers, accounts, and transactions
- 50 SQL queries covering data retrieval, filtering, aggregation, reporting, and business analytics

---

## Technologies Used

- **Oracle Database** (Oracle Database XE compatible)
- **Oracle SQL**
- **Oracle SQL Developer** (or any Oracle SQL client)
- **Git & GitHub**

---

## Database Schema

```mermaid
erDiagram
    BRANCHES ||--o{ ACCOUNTS : "has"
    CUSTOMERS ||--o{ ACCOUNTS : "owns"
    ACCOUNTS ||--o{ TRANSACTIONS : "records"

    BRANCHES {
        NUMBER branch_id PK
        VARCHAR2 branch_code UK
        VARCHAR2 branch_name
        VARCHAR2 city
        VARCHAR2 state
        VARCHAR2 ifsc_code UK
        VARCHAR2 branch_type
        DATE opening_date
        VARCHAR2 status
    }

    CUSTOMERS {
        NUMBER customer_id PK
        VARCHAR2 customer_number UK
        VARCHAR2 customer_name
        DATE date_of_birth
        VARCHAR2 mobile_number UK
        VARCHAR2 email UK
        VARCHAR2 gender
        VARCHAR2 city
        VARCHAR2 state
        VARCHAR2 kyc_status
        VARCHAR2 customer_status
        TIMESTAMP created_at
    }

    ACCOUNTS {
        NUMBER account_id PK
        VARCHAR2 account_number UK
        NUMBER customer_id FK
        NUMBER branch_id FK
        VARCHAR2 account_type
        VARCHAR2 account_status
        DATE opening_date
        NUMBER balance
    }

    TRANSACTIONS {
        NUMBER transaction_id PK
        VARCHAR2 transaction_reference UK
        NUMBER account_id FK
        VARCHAR2 transaction_type
        NUMBER transaction_amount
        TIMESTAMP transaction_date
        VARCHAR2 transaction_status
        VARCHAR2 description
    }
```

### Relationships

- One **branch** can hold many **accounts** (`accounts.branch_id → branches.branch_id`)
- One **customer** can own many **accounts** (`accounts.customer_id → customers.customer_id`)
- One **account** can have many **transactions** (`transactions.account_id → accounts.account_id`)
- Each table's `*_id` is an identity-generated primary key; business identifiers (`branch_code`, `customer_number`, `account_number`, `transaction_reference`) are `UNIQUE`

### Data Rules Enforced by Constraints

| Table | Allowed Values / Rules |
|---|---|
| `branches` | `branch_type` ∈ `REGULAR`, `HEAD OFFICE`, `RURAL`, `URBAN`; `status` ∈ `ACTIVE`, `INACTIVE` |
| `customers` | `gender` ∈ `MALE`, `FEMALE`, `OTHER`; `kyc_status` ∈ `PENDING`, `VERIFIED`, `REJECTED`; `customer_status` ∈ `ACTIVE`, `INACTIVE`, `BLOCKED` |
| `accounts` | `account_type` ∈ `SAVINGS`, `CURRENT`, `SALARY`, `FIXED DEPOSIT`; `account_status` ∈ `ACTIVE`, `INACTIVE`, `BLOCKED`, `CLOSED`; `balance >= 0` |
| `transactions` | `transaction_type` ∈ `DEPOSIT`, `WITHDRAWAL`, `TRANSFER`, `INTEREST`; `transaction_status` ∈ `SUCCESS`, `FAILED`, `PENDING`; `transaction_amount > 0` |

---

## Project Structure

```text
LedgerLens/
├── branches/
│   ├── branch_table.sql        # CREATE TABLE branches
│   ├── branch_data.sql         # 5 sample branches
│   └── branch_queries.sql      # 10 branch queries
├── customers/
│   ├── customer_table.sql      # CREATE TABLE customers
│   ├── customer_data.sql       # 5 sample customers
│   └── customer_queries.sql    # 10 customer queries
├── accounts/
│   ├── account_table.sql       # CREATE TABLE accounts
│   ├── account_data.sql        # 5 sample accounts
│   └── account_queries.sql     # 10 account queries
├── transactions/
│   ├── transaction_table.sql   # CREATE TABLE transactions
│   ├── transaction_data.sql    # 8 sample transactions
│   └── transaction_queries.sql # 10 transaction queries
├── analytics/
│   └── banking_analytics.sql   # 10 cross-table analytics queries
└── README.md
```

---

## Sample Data

| Table | Records | Highlights |
|---|---|---|
| `branches` | 5 | Hyderabad, Madhapur, Karimnagar, Warangal, Nizamabad |
| `customers` | 5 | Mix of KYC/customer statuses across Telangana cities |
| `accounts` | 5 | Savings, Salary, Current; one blocked account |
| `transactions` | 8 | Deposits, withdrawals, transfers, interest; success, pending, and failed states |

---

## How to Run

### 1. Prerequisites

- Oracle Database (e.g., **Oracle Database XE**) running locally or accessible remotely
- **Oracle SQL Developer** or SQL*Plus / any Oracle SQL client

### 2. Execute the scripts in this order

Table creation order matters because of foreign keys. Data files must be loaded before queries that depend on them.

```text
1.  branches/branch_table.sql
2.  branches/branch_data.sql
3.  branches/branch_queries.sql

4.  customers/customer_table.sql
5.  customers/customer_data.sql
6.  customers/customer_queries.sql

7.  accounts/account_table.sql
8.  accounts/account_data.sql
9.  accounts/account_queries.sql

10. transactions/transaction_table.sql
11. transactions/transaction_data.sql
12. transactions/transaction_queries.sql

13. analytics/banking_analytics.sql
```

> `account_table.sql` references both `customers` and `branches`, and `transaction_table.sql` references `accounts` — always create parent tables first.

---

## What's Inside

### Module Queries (10 each)

- **Branches:** list active branches, filter by city, count by city/type, branches opened after 2017, status categorization with `CASE`
- **Customers:** filter by status/KYC, counts by city and KYC status, Hyderabad customers, alphabetical listing
- **Accounts:** active accounts, accounts joined with customer and branch details, balances above 20,000, totals and averages, counts and totals by account type
- **Transactions:** filter by status, counts and totals by type, high-value transactions, transactions with customer names, summary by account

### Banking Analytics (Cross-Table)

1. Customer account overview
2. Total deposits by customer
3. Total withdrawals by customer
4. Customer transaction activity
5. Branch-wise total account balance
6. Branch-wise transaction volume
7. Customers with failed or pending transactions
8. Account balance and transaction summary
9. Top 5 customers by successful transaction amount
10. Overall banking summary

---

## SQL Concepts Demonstrated

`CREATE TABLE` · `INSERT` · `SELECT` · `WHERE` · `INNER JOIN` · `LEFT JOIN` · `GROUP BY` · `ORDER BY` · `HAVING`-free aggregation · `SUM()` · `COUNT()` · `AVG()` · `ROUND()` · `CASE` · `IN` · `DISTINCT` · `FETCH FIRST ... ROWS ONLY` · Primary Keys · Foreign Keys · Unique Constraints · Check Constraints · Default Values · Identity Columns · `COMMIT`

---

## Example Query

**Business question:** Which 5 customers have the highest successful transaction amount?

```sql
SELECT
    c.customer_name,
    SUM(t.transaction_amount) AS total_transaction_amount
FROM customers c
JOIN accounts a
    ON c.customer_id = a.customer_id
JOIN transactions t
    ON a.account_id = t.account_id
WHERE t.transaction_status = 'SUCCESS'
GROUP BY c.customer_name
ORDER BY total_transaction_amount DESC
FETCH FIRST 5 ROWS ONLY;
```

---

## Future Enhancements

- Common Table Expressions (CTEs) and window functions
- PL/SQL packages and stored procedures for banking operations
- Reconciliation and anomaly-detection queries
- Data quality checks and performance tuning with indexes
- Interactive dashboards on top of the analytics queries

---

## Author

**Shailesh**

---

If you find this project useful, consider giving it a star!
