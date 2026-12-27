###Day-02 SQL Learning

### 1. Branches and Cities

TrustBank has 12 branches across 7 cities:

- Chennai – 3 branches
- Coimbatore – 2 branches
- Madurai – 1 branch
- Bengaluru – 2 branches
- Hyderabad – 2 branches
- Kochi – 1 branch
- Tiruchirappalli – 1 branch

### 2. Customer Account Details

Customer C00001 (Arun Sharma) has two accounts:

- Savings Account
- Fixed Deposit (FD)

### 3. Transaction Channels

The transactions table contains 16 distinct channel values:

NEFT, NEFT-OUT, Card, ATM, Branch, UPI, IMPS, CARD-POS, RTGS, BR-CASH, IMPS-P2A, ATM-WDL, UPI-P2M, POS, UPI-P2P, and RTGS-OUT.

### 4. Transaction Column Data Types

- Date and Time: `txn_datetime` – DATETIME
- Numeric: `txn_id` – BIGINT, `amount` – DECIMAL(12,2)
- Text: `account_id`, `txn_type`, `channel`, `category` – VARCHAR

### 5. Loan Details

Loan ID: LN000001

- Loan Type: Home
- Principal: ₹18,19,000 (Original loan amount)
- EMI: ₹16,518.41 (Monthly installment)
- Outstanding: ₹14,80,211.25 (Remaining loan amount)
- Overdue Days: 0 (No overdue days)
- Status: Active

### 6. Total Transactions

The transactions table contains 47,402 records.

### 7. Branches Table Screenshot

![TrustBank Branches Table](branches_result.png)
