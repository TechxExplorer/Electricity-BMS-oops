# ⚡ Electricity Billing System

A desktop-based **Electricity Billing Management System** built using **Java Swing** for GUI and **MySQL (via JDBC)** for database management.
This project allows users to manage customers, generate bills, calculate charges, and handle payments securely.

---

## ✨ Features

1. **User Authentication** – Secure login and signup system.
2. **Customer Management** – Add, update, and view customer details.
3. **Billing** – Calculate monthly bills based on unit consumption.
4. **Payments** – Pay and track electricity bills.
5. **Bill Generation** – Generate and display electricity bills.
6. **Database Integration** – Stores all data in MySQL tables.
7. **User-Friendly GUI** – Interactive forms built with Java Swing.

---

## 🛠️ Project Details

* **Language:** Java
* **IDE:** Eclipse IDE
* **Database:** MySQL
* **Connectivity:** JDBC (Java Database Connectivity)
* **Number of Classes:** 16

### 📂 Core Classes

* Splash Screen
* Signup
* Login
* Project (Main Dashboard)
* New Customer
* Update Information
* Pay Bill
* Generate Bill
* View Information
* Bill Details
* Calculate Bill
* Customer Details
* Deposit Details
* Meter Information
* Paytm (for mock payments)
* Database Connection (JDBC setup)

---

## 🗄️ Database Structure (MySQL)

This project requires **5 MySQL tables**:

* **Login Table** → (UserName, Password, Name, MeterNumber, UserType)
* **Bill Table** → (MeterNumber, Units, Month, TotalBill, Status)
* **Customer Table** → (Name, MeterNumber, Address, State, City, Email, Phone)
* **Meter Information Table** → (MeterNumber, MeterLocation, MeterType, PhaseCode, BillType, Days)
* **Tax Table** → (cost_per_unit, meter_rent, service_charge, service_tax, swacch_bharat_cess, fixed_tax)

---

## 📸 Screenshots

### 🔑 Sign Up

![SignUp Screenshot](https://github.com/ayushguptasah/Electricity_Billing_System/assets/72430178/f201f3cd-f1b9-4b70-a311-35acdbd9ed93)

### 🔐 Login

![Login Screenshot](https://github.com/ayushguptasah/Electricity_Billing_System/assets/72430178/1d40a106-8cf1-4542-8fa3-e8ef1decfb17)

### 👥 Add Customer

![Add Customer](https://github.com/ayushguptasah/Electricity_Billing_System/assets/72430178/68410d8b-3399-4872-b325-15bd876eb5e6)

### 📊 Calculate Bill

![Calculate Bill](https://github.com/ayushguptasah/Electricity_Billing_System/assets/72430178/7b8931de-6e88-4b35-83d9-e6dc42bb05c2)

### 📋 Customer Details

![Customer Details](https://github.com/ayushguptasah/Electricity_Billing_System/assets/72430178/5bafadc6-2acf-4e21-bc9a-040814a10f57)

### 🧾 Generate Bill

![Generate Bill](https://github.com/ayushguptasah/Electricity_Billing_System/assets/72430178/d8b54ed1-ecfb-4e32-8cd8-6f1349441008)

### 💳 Deposit Details

![Deposit Details](https://github.com/ayushguptasah/Electricity_Billing_System/assets/72430178/f4c741ee-361d-4516-9d84-2e83a6a43c7b)

---

## 🚀 How to Run

1. Clone this repository.
2. Import the project into **Eclipse IDE** (or any Java IDE).
3. Install and configure **MySQL**.
4. Import the provided database schema into MySQL.
5. Update the **JDBC connection string** in the code with your MySQL credentials.
6. Run the `Project.java` file to start the application.

---

## 📌 Future Improvements

* Add role-based access (Admin/User).
* Integrate real online payment gateway.
* Provide analytics/dashboard for bill statistics.
* Cloud database support.

---

## 👨‍💻 Author

Developed by **Techxexplorer** 🚀
