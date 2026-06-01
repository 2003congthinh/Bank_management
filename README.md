# C++ Bank Management System

A lightweight, console-based banking application written in C++. This project demonstrates foundational programming concepts including structured data (using `struct`), array management, standard input/output operations, and menu-driven control flow. 

## 🏦 Features

* **Account Creation:** Open a new bank account by providing an account number, name, address, account type (Savings/Current), and initial deposit.
* **Transactions:** * **Deposit:** Add funds to an existing account.
  * **Withdraw:** Remove funds, featuring basic validation to prevent overdrawing beyond the current balance.
* **Account Management:**
  * **Check Account:** View the details and current balance of a specific account.
  * **Modify:** Update the account holder's name, address, or account type.
  * **Delete:** Erase an account's data and free up the slot for a new user.
  * **Show All:** Display a list of all active accounts in the system.

## 🛠️ Technical Implementation

* **Language:** C++
* **Architecture:** Procedural programming utilizing a `bankmanagement` struct to encapsulate account properties and methods.
* **Storage:** In-memory fixed array limitation (`bankmanagement b[5]`). *Note: Data is not persistent and will reset when the application is closed.*
* **Interface:** Command-line interface with a continuous `while` loop, cleared dynamically using `system("CLS")`.