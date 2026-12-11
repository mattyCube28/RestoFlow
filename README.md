# RestoFlow

**RestoFlow** is a full-stack restaurant chain management, POS operations, and SQL Server analytics platform built with **Microsoft SQL Server (T-SQL)**, **ASP.NET Core 8 Web API + Dapper**, and **React 19 + TypeScript + Vite + Tailwind CSS**.

---

## Overview

**RestoFlow** streamlines multi-location restaurant operations by combining a responsive POS dashboard with database-enforced business rules, real-time inventory tracking, kitchen station analytics, and automated staff optimization. Core business invariants are enforced directly inside MS SQL Server using stored procedures, user-defined functions, DML triggers, and structured error handling surfaced cleanly to the web client.

### Core Capabilities

- **Master-Detail Menu & Order Tracking**:
  - `GET /api/restaurant/dishes` aggregates menu items across `Dishes`, `MenuCategories`, `Suppliers`, `Restaurants`, and `Orders` with real-time sales totals and check counts.
  - `GET /api/restaurant/dishes/{id}/details` leverages Dapper's `QueryMultipleAsync` to return the master dish/supplier/location payload alongside its full detail sales history and waiter attribution in a single round-trip with zero row duplication.
- **Transactional Stored Procedures**:
  - `POST /api/restaurant/procedures/create-order` invokes `dbo.sp_CreateOrder` to validate stock levels, decrement inventory, and record the sale in `dbo.Orders`.
  - `POST /api/restaurant/procedures/add-dish` invokes `dbo.sp_AddMenuDish` to register new menu items with supplier and kitchen station metadata.
  - `POST /api/restaurant/procedures/optimize-staff` invokes `dbo.sp_RemoveUnderperformingStaff(@MinSalesThreshold)` to optimize non-managerial staffing at locations falling below a configurable revenue threshold.
- **Database-Level Analytics Functions**:
  - **Scalar Functions** (`GET /api/restaurant/functions/scalar`): `dbo.fn_GetMaxOrderForDish(@DishName)` retrieves peak single-order metrics per dish; `dbo.fn_GetCategoryDishCount(@CategoryID)` counts active dishes per kitchen station.
  - **Table-Valued Function** (`GET /api/restaurant/functions/table`): `dbo.fn_GetDishesAnalyticsByCategory(@CategoryID)` returns a real-time analytics breakdown of orders, portions sold, revenue, and remaining sales quota per category.
- **Database-Enforced Business Rules & Auditing**:
  - `dbo.tr_PreventOver100Sales` prevents overselling beyond a 100-portion cap per dish using `RAISERROR` and `ROLLBACK TRANSACTION`.
  - `dbo.createOrdersTrigger` enforces operating-hours restrictions (09:00–18:00, weekdays) on menu additions and logs blocked attempts into `dbo.DishesAttemptLogs`.
  - `dbo.tr_OrdersLoging` maintains an audit trail of order operations.
  - The ASP.NET Core backend intercepts `SqlException` (Error `50000`, Severity `16`) and returns structured diagnostics (procedure/trigger name, T-SQL line number, and database message) directly to the UI.

---

## Architecture & Tech Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Database Engine** | Microsoft SQL Server (T-SQL) | Relational data store (`RestaurantDB`), stored procedures, scalar & table-valued functions, DML triggers, auditing, RBAC permissions |
| **Backend API** | C# 12, ASP.NET Core 8 Web API | RESTful API (`RestaurantController`), CORS configuration, structured `SqlException` translation |
| **Data Access** | Dapper (v2.1), `Microsoft.Data.SqlClient` | Parameterized SQL execution, `QueryMultipleAsync` Master-Detail loading, `CommandType.StoredProcedure` calls |
| **API Documentation** | Swagger / OpenAPI (`Swashbuckle.AspNetCore`) | Interactive endpoint explorer and testing at `/swagger` |
| **Frontend SPA** | React 19, TypeScript, Vite 8 | Reactive POS dashboard, typed DTO models, API proxying |
| **Styling & UI** | Tailwind CSS v4, Lucide React | Dark-themed POS interface with dish cards, kitchen station filters, Master-Detail drawer, and real-time DB error banners |

---

## Project Structure

```text
RestoFlow/
├── database/
│   ├── 01_initial_schema.sql            # Core RestaurantDB tables, seed data, baseline function & procedure
│   ├── 02_database_setup.sql            # Extended schema setup (categories, suppliers, staff extensions)
│   ├── 03_auditing.sql                  # Audit tables and order/menu change logging
│   ├── 04_permissions.sql               # Role-based SQL Server permissions
│   ├── 05_system_triggers.sql           # System-level DDL/DML triggers
│   ├── 06_business_rule_triggers.sql    # Sales quota and operating-hours enforcement triggers
│   └── 07_webapp_programmability.sql    # Full T-SQL functions & stored procedures for the Web API
├── backend/
│   └── RestoFlow.Api/
│       ├── Controllers/RestaurantController.cs
│       ├── Data/DbConnectionFactory.cs
│       ├── Models/RestaurantModels.cs
│       ├── Program.cs
│       └── appsettings.json
├── frontend/
│   ├── src/
│   │   ├── App.tsx
│   │   ├── types.ts
│   │   ├── index.css
│   │   └── main.tsx
│   ├── index.html
│   ├── package.json
│   └── vite.config.ts
└── README.md
```

---

## Getting Started

### Prerequisites

- Microsoft SQL Server (2019+ or Express / Developer Edition)
- .NET 8 SDK
- Node.js 20+ & npm

### 1. Initialize the Database (MS SQL Server)

Run the SQL scripts in `database/` in numerical order (`01_initial_schema.sql` through `07_webapp_programmability.sql`) against your MS SQL Server instance using SSMS or `sqlcmd`, and update the connection string in `backend/RestoFlow.Api/appsettings.json` if needed.

### 2. Run the Backend API (ASP.NET Core 8)

```bash
cd backend/RestoFlow.Api
dotnet run --urls "http://localhost:5272"
```

- Swagger UI: `http://localhost:5272/swagger`

### 3. Run the Frontend Dashboard (React + Vite)

```bash
cd frontend
npm install
npm run dev
```

- Web application: `http://localhost:5173`
