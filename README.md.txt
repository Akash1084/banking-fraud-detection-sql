# 🏦 Banking Transactions & Fraud Detection Database

## 📌 Objective

Design and implement a normalized SQL database to simulate a real-world banking system with built-in fraud detection and analytical reporting.

---

## 🛠 Tools & Technologies

* PostgreSQL
* SQL (DDL, DML, Joins, Window Functions, Triggers)

---

## 🧱 Database Design

The system follows a 3NF relational model with the following tables:

* customers
* accounts
* branches
* merchants
* transactions
* risk_events

---

## 🔗 Relationships

* Customers → Accounts → Transactions
* Transactions → Risk Events
* Accounts → Branches
* Transactions → Merchants

---

## ⚙️ Key Features

### ✅ Data Integrity

* Constraints (amount > 0, valid currency)
* Foreign key relationships
* Timestamp validation

### 🚨 Fraud Detection Logic

* Velocity rule (multiple transactions in short time)
* Amount anomaly detection (z-score)
* High-value transaction threshold
* Device change detection

### ⚡ Real-Time Automation

* Trigger-based fraud detection on transaction insert

### 📊 Analytics & Insights

* Risky accounts ranking
* Merchant category analysis
* Daily & hourly transaction trends
* Top customers and active accounts

---

## 📈 Sample Insights

* Identified accounts with highest fraud flags
* Detected peak transaction hours
* Highlighted high-risk transaction categories

---

## 🚀 How to Run

1. Create database:
   CREATE DATABASE banking_fraud_db;

2. Run SQL files in order:

   * 01_schema.sql
   * 02_constraints.sql
   * 03_seed_data.sql
   * 04_core_queries.sql
   * 05_fraud_rules.sql
   * 06_analyst_views.sql
   * 07_triggers.sql

---

## 💼 Business Impact

This system simulates how banks:

* Monitor transactions in real time
* Detect suspicious activities
* Reduce fraud losses
* Support risk and compliance teams

---

## 🔮 Future Improvements

* Machine Learning-based fraud detection
* Real-time streaming integration
* Dashboard using Power BI / Tableau

---

## 📌 Conclusion

This project demonstrates practical SQL skills, data modeling, and fraud detection logic aligned with real-world banking systems.
