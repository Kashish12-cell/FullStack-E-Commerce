# 🛒 FullStack E-Commerce Web Application

A complete, fully functional e-commerce web application built from scratch using Java, MySQL, and Vanilla JavaScript — connected to a real relational database with no external web frameworks.

---

## 📌 Project Overview

This is a full-stack e-commerce platform where customers can browse products, manage a shopping cart, apply discount coupons, place orders, and write reviews. An admin panel allows complete store management including products, users, and orders.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Database | MySQL 9.7 |
| Backend | Java + JDBC |
| API Server | Java Built-in HTTP Server (Port 8080) |
| Frontend | HTML, CSS, Vanilla JavaScript |
| JSON | Gson Library |
| DB Driver | MySQL Connector/J 9.7.0 |

---

## ✨ Features

### Customer
- Register & Login with role-based access
- Search products and filter by category
- Shopping cart with quantity management
- Apply coupon codes for discounts
- Place orders and track order history
- Write product reviews with star ratings

### Admin
- Add and delete products
- View all registered users
- Manage all customer orders
- Update order status in real-time
- Sales analytics chart by category

---

## 🗄️ Database Schema

9 relational tables:
users          → id, name, email, password, role
products       → id, category_id, name, description, price, stock_qty
categories     → id, name
orders         → id, user_id, total_amount, status, created_at
order_items    → id, order_id, product_id, quantity, unit_price
addresses      → id, user_id, street, city, country
reviews        → id, user_id, product_id, rating, comment
coupons        → id, code, discount_pct
product_images → id, product_id, url

---

## 📁 Project Structure
ecommerce-java/
├── lib/
│   ├── mysql-connector-j-9.7.0.jar
│   └── gson-2.10.1.jar
├── src/
│   ├── dao/
│   │   ├── DBConnection.java
│   │   ├── UserDAO.java
│   │   ├── ProductDAO.java
│   │   ├── OrderDAO.java
│   │   └── ReviewDAO.java
│   ├── models/
│   │   ├── User.java
│   │   ├── Product.java
│   │   └── Order.java
│   ├── ApiServer.java
│   └── Main.java
└── src/web/
├── index.html
├── style.css
└── app.js

---

## ⚙️ Setup & Run

### Prerequisites
- Java JDK 21+
- MySQL Server 9.7+

### Step 1 — Create Database
```sql
CREATE DATABASE ecommerce_db;
USE ecommerce_db;
```

### Step 2 — Configure Password
In `src/dao/DBConnection.java`:
```java
private static final String PASSWORD = "your_mysql_password";
```

### Step 3 — Run
Double-click `run.bat` or:
```bash
javac -cp "lib\mysql-connector-j-9.7.0.jar;lib\gson-2.10.1.jar" -d out src\models\*.java src\dao\*.java src\ApiServer.java
java -cp "out;lib\mysql-connector-j-9.7.0.jar;lib\gson-2.10.1.jar" ApiServer
```

### Step 4 — Open Frontend
Open `src/web/index.html` in browser.

---

## 🔑 Test Accounts

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@shop.com | admin123 |
| Customer | ali@gmail.com | ali123 |

---

## 🔗 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products` | Get all products |
| POST | `/api/products` | Add product |
| POST | `/api/products/delete` | Delete product |
| POST | `/api/login` | Login |
| POST | `/api/register` | Register |
| GET | `/api/users` | Get all users |
| POST | `/api/orders/place` | Place order |
| GET | `/api/orders/:userId` | Get user orders |
| GET | `/api/orders/all` | Get all orders |
| POST | `/api/orders/status` | Update status |
| POST | `/api/reviews/add` | Add review |
