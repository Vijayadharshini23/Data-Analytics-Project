# Day 07 – PayWave Digital Payments

## 1. Business Story

PayWave Digital Payments Pvt. Ltd. is a fictional digital wallet company operating in the Kochi region of Kerala.

It allows users to:
- Make payments to merchants using QR codes.
- Send money to friends.
- Pay bills.
- Recharge mobile phones.
- Add money to their wallets.

In 2025, PayWave served around 1,300–1,900 users and 137 merchants. It partnered with five banks: Kaveri, Deccan, Coastal, Sahyadri and Vindhya.

The company earns revenue through Merchant Discount Rate (MDR) on successful merchant payments. It also runs cashback campaigns to attract and retain users.

### 2. Business Problems

PayWave faces several business challenges:

- Duplicate payment postings.
- Cashback credited on failed payments.
- Refunds exceeding the original payment amount.
- Refunds issued for failed transactions.
- High payment failure rates at partner banks.
- Inconsistent merchant categories and user city details.
- Difficulty measuring campaign user retention.

Currently, the company uses Excel reports and separate systems to analyse payment data.

### 3. Project Objective

The objective of this project is to build a MySQL database and use SQL queries to analyse payment transactions, identify data-quality issues, measure business performance, evaluate merchant risk and understand campaign effectiveness.

### 4. Database Tables

The PayWave database contains five tables:

| Table Name | Description |
|---|---|
| merchants | Stores merchant details |
| campaigns | Stores cashback campaign details |
| users | Stores registered user details |
| transactions | Stores payment transaction details |
| refunds | Stores refund details |

### 5. Business Questions

The project aims to answer these seven business questions:

1. Which merchant has an unusually high refund rate?
2. Which partner bank has a high payment failure rate?
3. Are FIRST100 campaign users still active after joining?
4. Which merchant categories and merchants generate the highest GMV and MDR revenue?
5. How do monthly active users and GMV change during 2025?
6. How much cashback did each campaign spend compared with its GMV?
7. What data-quality issues exist in the database?

### 6. Tools Used

- MySQL 8
- MySQL Workbench
- SQL

### 7. Expected Outcome

Build a reliable SQL analytics database, identify business and data-quality issues, calculate important KPIs, and provide recommendations to support business decisions.
