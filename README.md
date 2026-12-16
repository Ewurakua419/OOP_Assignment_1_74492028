# OOP_Assignment_1_74492028
1st OOP Assignment
74492028
Ewurakua Amoah


A `BankAccount` class that simulates current and savings accounts with realistic banking rules.

## Features
- Two account types, set with an enum: **CURRENT** and **SAVINGS**
- Minimum balances (current: 100.00, savings: 10.00)
- Withdrawals with validation (no negative amounts) and a monthly withdrawal limit for savings accounts
- Tracks accounts that are **"in the red"** (below the minimum balance) and blocks withdrawals and transfers while they are
- Transfers between accounts in either direction
- Monthly maintenance: interest for savings accounts, a fee for current accounts
- `TestBankingApp` driver that tests normal and edge cases

## Concepts practised
Encapsulation · enums · constants · constructor overloading · business-rule validation · testing edge cases

## How to run
```bash
javac *.java
java TestBankingApp
```
