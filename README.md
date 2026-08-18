# 📦 SmartStock — Intelligent Inventory Management System

**SmartStock** is a full-stack **Smart Inventory Demand Management System** built with **Java Spring Boot, React.js, MySQL, and REST APIs**.

Unlike a traditional inventory CRUD application, SmartStock combines **real-time stock tracking, demand analysis, inventory alerts, supplier management, and demand-aware smart replenishment recommendations** to help businesses make better inventory decisions.

---

## 🚀 Project Overview

Managing inventory manually can lead to:

* Overstocking
* Stockouts
* Delayed replenishment
* Poor demand planning
* Inefficient supplier management
* Excess inventory holding costs

SmartStock addresses these problems by analyzing **current stock, historical sales, demand velocity, safety stock, reorder levels, supplier lead time, minimum order quantity, and maximum stock limits**.

The system converts this information into actionable inventory recommendations.

### Core Idea

> **Track inventory → Analyze demand → Detect risk → Calculate replenishment → Recommend the right order quantity**

---

## ✨ Key Features

### 📊 1. Real-Time Inventory Dashboard

Provides an overall view of the inventory system.

* Total products
* Total stock units
* Low-stock products
* Out-of-stock products
* Inventory health
* Demand forecast
* Recent stock movements

The dashboard provides a quick understanding of the current inventory situation.

---

### 📦 2. Product Management

Manage complete product information including:

* Product name
* SKU
* Description
* Price
* Current quantity
* Reorder level
* Safety stock
* Lead time
* Minimum Order Quantity (MOQ)
* Maximum stock level
* Supplier association

Supports:

* Add product
* Update product
* Delete product
* View products

---

### 🔄 3. Stock Movement Management

Track inventory transactions through:

* PURCHASE
* SALE

Whenever a stock movement is recorded, the product inventory is automatically updated.

The system also validates sales so that inventory cannot become negative.

For example:

```text
Current Stock = 19

Sale Requested = 25

Allowed Sale = 19
Remaining Stock = 0
```

This prevents invalid inventory states.

---

### ⚠️ 4. Intelligent Inventory Alerts

SmartStock continuously evaluates inventory health.

The system identifies conditions such as:

* OUT OF STOCK
* REORDER REQUIRED
* MONITOR
* STOCK HEALTHY

Alerts are calculated using inventory planning parameters and demand-based calculations instead of relying only on a fixed stock threshold.

---

### 📈 5. Demand Analytics

SmartStock analyzes historical sales to estimate demand.

It calculates:

* Average Daily Demand
* 7-Day Forecast
* 30-Day Forecast
* 90-Day Forecast

Example:

```text
Average Daily Demand = 3.03 units/day

7-Day Forecast  ≈ 22 units
30-Day Forecast ≈ 91 units
90-Day Forecast ≈ 273 units
```

This helps businesses understand expected future inventory requirements.

---

### 🧠 6. Smart Replenishment Engine

One of the major features of SmartStock is its **demand-aware replenishment engine**.

The system considers:

* Current stock
* Average daily demand
* Supplier lead time
* Safety stock
* Reorder level
* Minimum Order Quantity
* Maximum Stock Level

### Calculation

#### Step 1 — Lead Time Demand

```text
Lead Time Demand =
Average Daily Demand × Lead Time Days
```

#### Step 2 — Demand-Based Reorder Point

```text
Demand-Based ROP =
Lead Time Demand + Safety Stock
```

#### Step 3 — Effective Reorder Point

```text
Effective ROP =
Max(Reorder Level, Demand-Based ROP)
```

#### Step 4 — Target Stock

```text
Target Stock =
Effective ROP + Safety Stock
```

#### Step 5 — Initial Recommended Order

```text
Initial Order =
Target Stock − Current Stock
```

The final recommendation is then adjusted according to **MOQ and maximum stock constraints**.

---

### 💡 Example Smart Recommendation

Suppose:

```text
Current Stock        = 22
Average Daily Demand = 3.03
Lead Time            = 7 days
Safety Stock         = 10
Reorder Level        = 20
MOQ                  = 20
Maximum Stock        = 100
```

Then:

```text
Lead Time Demand
= 3.03 × 7
= 21.23
```

```text
Demand-Based ROP
= 21.23 + 10
= 31.23
```

```text
Effective ROP
= max(20, 31.23)
= 31.23
```

```text
Target Stock
≈ 42
```

```text
Initial Order
= 42 − 22
= 20
```

Since the supplier MOQ is also 20:

```text
Recommended Order = 20 units
```

This demonstrates how SmartStock produces a recommendation using multiple business constraints instead of simply saying:

> "Stock is low, order more."

---

### 🏢 7. Supplier Management

Manage supplier information including:

* Supplier name
* Contact person
* Email
* Phone
* Address
* Lead time
* Active/inactive status

Products can be associated with suppliers so that **supplier-specific lead time** can be used during replenishment calculations.

---

### 💰 8. Inventory Planning

SmartStock supports practical inventory planning parameters:

| Parameter            | Purpose                               |
| -------------------- | ------------------------------------- |
| Reorder Level        | Basic inventory threshold             |
| Safety Stock         | Extra inventory buffer                |
| Lead Time            | Expected supplier delivery time       |
| MOQ                  | Minimum quantity accepted by supplier |
| Maximum Stock        | Maximum desired inventory             |
| Average Daily Demand | Historical demand velocity            |

These parameters work together to produce smarter inventory decisions.

---

## 🏗️ System Architecture

```text
                    ┌─────────────────────────┐
                    │       React Frontend    │
                    │                         │
                    │  Dashboard              │
                    │  Products               │
                    │  Stock Movements        │
                    │  Alerts                 │
                    │  Demand Analytics       │
                    │  Recommendations        │
                    │  Suppliers              │
                    └────────────┬────────────┘
                                 │
                              REST API
                                 │
                                 ▼
                    ┌─────────────────────────┐
                    │    Spring Boot Backend  │
                    │                         │
                    │ Controllers             │
                    │ Services                │
                    │ Repositories            │
                    │ Business Logic           │
                    └────────────┬────────────┘
                                 │
                              JPA / Hibernate
                                 │
                                 ▼
                    ┌─────────────────────────┐
                    │        MySQL DB         │
                    │                         │
                    │ Products                │
                    │ Stock Movements         │
                    │ Suppliers               │
                    └─────────────────────────┘
```

---

## 🛠️ Technology Stack

### Backend

* **Java**
* **Spring Boot**
* **Spring Data JPA**
* **Hibernate**
* **Maven**
* **REST APIs**

### Frontend

* **React.js**
* **Vite**
* **JavaScript**
* **HTML5**
* **CSS3**

### Database

* **MySQL**

### Development Tools

* **Visual Studio Code**
* **Git**
* **GitHub**
* **Postman / REST API testing**

---

## 📁 Project Structure

```text
SmartStock/
│
├── smartstock/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       │   └── com/
│   │       │       └── stocksense/
│   │       │           └── smartstock/
│   │       │               ├── controller/
│   │       │               ├── entity/
│   │       │               ├── repository/
│   │       │               └── service/
│   │       │
│   │       └── resources/
│   │
│   └── pom.xml
│
└── smartstock-frontend/
    ├── src/
    │   ├── App.jsx
    │   └── ...
    ├── package.json
    └── vite.config.js
```

---

## 🔌 Main REST API Endpoints

### Products

```text
GET    /api/products
GET    /api/products/{id}
POST   /api/products
PUT    /api/products/{id}
DELETE /api/products/{id}
```

### Stock Movements

```text
GET  /api/stock-movements
POST /api/stock-movements
```

### Analytics

```text
GET /api/analytics
```

### Inventory Alerts

```text
GET /api/alerts
```

### Recommendations

```text
GET /api/recommendations
```

### Suppliers

```text
GET    /api/suppliers
POST   /api/suppliers
PUT    /api/suppliers/{id}
DELETE /api/suppliers/{id}
```

---

## ⚙️ How to Run the Project

### Prerequisites

Make sure the following are installed:

* Java JDK
* Maven
* Node.js
* npm
* MySQL
* Git

---

### 1. Clone the Repository

```bash
git clone https://github.com/GiriPrasanth07/SmartStock.git
cd SmartStock
```

---

### 2. Configure MySQL

Create the database:

```sql
CREATE DATABASE smartstock_db;
```

Update the database configuration in:

```text
smartstock/src/main/resources/application.properties
```

Configure:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/smartstock_db
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD
```

---

### 3. Start the Backend

Navigate to the backend:

```bash
cd smartstock
```

Run:

```bash
mvn spring-boot:run
```

The backend runs on:

```text
http://localhost:8080
```

---

### 4. Start the Frontend

Open another terminal and navigate to:

```bash
cd smartstock-frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend will normally run on:

```text
http://localhost:5173
```

---

## 🔄 Application Workflow

```text
Add Product
     ↓
Assign Supplier
     ↓
Configure Inventory Parameters
     ↓
Record Purchases / Sales
     ↓
Inventory Automatically Updated
     ↓
Historical Sales Analyzed
     ↓
Average Demand Calculated
     ↓
Inventory Health Evaluated
     ↓
Demand-Based Reorder Point Calculated
     ↓
Supplier Constraints Applied
     ↓
Smart Replenishment Recommendation
```

---

## 🧪 Validation & Testing

The system was tested against important inventory edge cases, including:

* Valid product creation
* Product update validation
* Product deletion
* Purchase transactions
* Sale transactions
* Sale quantity greater than available stock
* Zero-stock condition
* Prevention of negative inventory
* Minimum quantity validation
* Maximum stock validation
* MOQ validation
* Inventory alert generation
* Demand calculation
* Replenishment calculation
* Supplier association
* Supplier lead-time usage
* Dashboard data consistency
* Frontend-backend integration

### Example

If available inventory is:

```text
Stock = 19
```

and the user attempts:

```text
Sale = 25
```

the system limits the transaction to the available stock rather than allowing inventory to become negative.

---

## 🎯 Real-World Use Case

SmartStock can be applied to businesses such as:

* Retail stores
* Electronics stores
* Supermarkets
* Pharmacies
* Warehouses
* Small and medium-sized businesses
* E-commerce inventory operations

The system helps reduce the risk of both **stockouts and unnecessary overstocking**.

---

## 🔮 Future Enhancements

Possible future improvements include:

* Machine Learning-based demand forecasting
* Seasonal demand analysis
* Multi-supplier comparison
* Purchase order generation
* Email/SMS inventory alerts
* Role-based authentication
* Admin and employee dashboards
* Advanced inventory charts
* Profit and inventory turnover analysis
* Cloud deployment
* Docker containerization
* AWS deployment
* Barcode/QR code integration

---

## 👨‍💻 Developer

**PONNAPALLI GIRI PRASANTH**

B.Tech — Information Technology
Vishnu Institute of Technology

Interested in:

* Java Development
* Backend Development
* Full-Stack Development
* Data Structures & Algorithms
* Software Engineering

---

## 📌 Project Highlights

> **SmartStock is not just an inventory CRUD application.**

The project demonstrates:

* Full-stack application development
* REST API design
* Database integration
* Spring Boot architecture
* JPA/Hibernate
* React frontend development
* Business-rule implementation
* Inventory validation
* Demand analysis
* Supplier-aware calculations
* Algorithmic replenishment recommendations
* End-to-end frontend-backend integration

---

## ⭐ Why SmartStock?

Traditional inventory systems often answer:

> **"How much stock do I have?"**

SmartStock goes further and answers:

> **"How much stock do I have, how quickly am I selling it, when will I need more, and how much should I order considering demand, safety stock, supplier lead time, MOQ and maximum stock?"**

That is the core intelligence behind **SmartStock**.
