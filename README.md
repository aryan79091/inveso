# 📈 Inveso — Paper Trading Platform v2

A full-stack paper trading app built with **Node.js + Express + MySQL** backend and a **React + Vite** frontend. Includes a dedicated **Analytics Dashboard** showcasing SQL window functions, CTEs, and aggregations — ideal for a Data Analyst portfolio.

---

## 🗂️ Project Structure

```
inveso-trading/
├── backend/
│   ├── db/
│   │   ├── database.js      ← MySQL pool + auto-creates tables
│   │   └── schema.sql       ← Standalone SQL schema (portfolio artifact)
│   ├── middleware/
│   │   └── auth.js          ← JWT authentication middleware
│   ├── routes/
│   │   ├── auth.js          ← Signup / Login / Profile
│   │   ├── stocks.js        ← Search, quotes, chart, options chain (Yahoo Finance)
│   │   ├── trading.js       ← Buy/sell orders, portfolio, watchlist
│   │   └── analytics.js     ← 6 advanced SQL analytics queries
│   ├── server.js
│   ├── package.json
│   └── .env.example
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── Navbar.jsx
    │   │   ├── StockSearch.jsx
    │   │   ├── StockChart.jsx      ← Recharts area chart
    │   │   ├── OrderModal.jsx
    │   │   └── ProtectedRoute.jsx
    │   ├── pages/
    │   │   ├── Login.jsx
    │   │   ├── Signup.jsx
    │   │   ├── Dashboard.jsx       ← Overview + live watchlist
    │   │   ├── TradingPage.jsx     ← Search, chart, buy/sell
    │   │   ├── OptionsPage.jsx     ← Options chain (Black-Scholes)
    │   │   ├── PortfolioPage.jsx   ← Holdings with live P&L
    │   │   └── AnalyticsPage.jsx  ← SQL analytics dashboard
    │   ├── context/AuthContext.jsx
    │   ├── api.js
    │   ├── main.jsx
    │   └── index.css
    ├── index.html
    ├── vite.config.js
    └── package.json
```

---

## ⚙️ Setup

### Prerequisites
- **Node.js** v18+
- **MySQL** 8.0+ running locally (or XAMPP / MySQL Workbench)

### 1. Create the database

Open MySQL and run:
```sql
CREATE DATABASE inveso_trading CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Or import the full schema:
```bash
mysql -u root -p < backend/db/schema.sql
```

### 2. Configure environment

```bash
cd backend
cp .env.example .env
```

Edit `.env`:
```
PORT=5500
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=inveso_trading
JWT_SECRET=any_long_random_string_here
```

### 3. Install & start backend

```bash
cd backend
npm install
npm start          # or: npm run dev  (uses nodemon)
```

Server starts on **http://localhost:5500**. Tables are auto-created on first run.

### 4. Install & start frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on **http://localhost:3000**

---

## 🚀 Features

| Feature | Details |
|---|---|
| Auth | JWT signup/login, bcrypt hashed passwords |
| Stock Search | Yahoo Finance real NSE/BSE data |
| Live Quotes | Real-time price, change %, 52w high/low |
| Charts | Area chart with 1D/5D/1M/3M/1Y |
| Watchlist | Add/remove, live prices |
| Buy/Sell | Market & limit orders, MySQL transactions |
| Options Chain | Black-Scholes pricing, 21 strikes, CE/PE |
| Options Trading | Buy/sell options with lot size |
| Portfolio | Holdings with live unrealised P&L |
| Order History | Full equity + options history |
| **Analytics** | **6 SQL queries — window fn, CTE, aggregation** |

---

## 📊 Analytics SQL Queries (Portfolio Showcase)

Each query is displayed with its SQL in the UI:

| # | Chart | SQL Technique |
|---|---|---|
| 1 | Cumulative P&L Over Time | `SUM() OVER (ORDER BY date)` — Window Function |
| 2 | Win Rate by Stock | `WITH buys AS (...), sells AS (...)` — CTE |
| 3 | Monthly Trading Volume | `DATE_FORMAT()` + `GROUP BY` |
| 4 | Most Traded Stocks | `COUNT()` + `SUM()` + `ORDER BY` |
| 5 | Realised P&L Table | CTE JOIN + `CASE` expression |
| 6 | Activity Heatmap | `DAYNAME()` + `HOUR()` + `GROUP BY` |

---

## 🛡️ Security Notes

- Never commit your real `.env` file
- Change `JWT_SECRET` to a long random string in production
- Starting balance: ₹10,00,000 virtual money per account

---

## 📦 Tech Stack

**Backend:** Node.js, Express, MySQL2, bcryptjs, jsonwebtoken, yahoo-finance2  
**Frontend:** React 18, Vite, React Router v6, Recharts, Axios
