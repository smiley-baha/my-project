# Application Architecture Diagram

## System Architecture

```
╔═══════════════════════════════════════════════════════════════════════╗
║                         CLIENT LAYER (Browser)                        ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐  ║
║  │   login.html     │  │farmerview.html   │  │ Admindashboard   │  ║
║  │  (Login Portal)  │  │ (Farmer View)    │  │   (Admin Panel)  │  ║
║  └────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘  ║
║           │                     │                     │              ║
║           └─────────────────────┼─────────────────────┘              ║
║                                 │                                    ║
║                        Makes HTTP Fetch Calls                        ║
║                        (JSON Request/Response)                       ║
║                                                                       ║
╚═════════════════════════════════════════════════════════════════════════╝
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
           ┌──────────────────────────────────────────────┐
           │      HTTP Requests (Port 5000)              │
           │  /login, /userlogin, /register              │
           │  /admin/*, /farmer/*, /api/*                │
           └──────────────────────────────────────────────┘
                    ▲
                    │
╔═══════════════════════════════════════════════════════════════════════╗
║              APPLICATION LAYER (Express.js Server)                    ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  ┌─────────────────────────────────────────────────────────────┐   ║
║  │                     server.js (Main)                         │   ║
║  │  ┌────────────────────────────────────────────────────────┐ │   ║
║  │  │  Authentication Layer (JWT Middleware)                │ │   ║
║  │  │  - verifyAdmin()                                       │ │   ║
║  │  │  - verifyFarmer()                                      │ │   ║
║  │  └────────────────────────────────────────────────────────┘ │   ║
║  │                                                             │   ║
║  │  ┌────────────────────────────────────────────────────────┐ │   ║
║  │  │  Route Handlers (21+ Endpoints)                        │ │   ║
║  │  │  ┌──────────────────────────────────────────────────┐ │ │   ║
║  │  │  │ AUTH ROUTES                                      │ │ │   ║
║  │  │  │ - POST /login (Admin/Staff)                     │ │ │   ║
║  │  │  │ - POST /userlogin (Farmer)                      │ │ │   ║
║  │  │  │ - POST /register (Farmer self-reg)              │ │ │   ║
║  │  │  └──────────────────────────────────────────────────┘ │ │   ║
║  │  │  ┌──────────────────────────────────────────────────┐ │ │   ║
║  │  │  │ ADMIN ROUTES                                     │ │ │   ║
║  │  │  │ - Staff Management (list, register, delete)     │ │ │   ║
║  │  │  │ - Fruit Management (add, update, list)          │ │ │   ║
║  │  │  │ - Inventory Management (add, view)              │ │ │   ║
║  │  │  │ - Payment Processing (view, record)             │ │ │   ║
║  │  │  │ - Farmer Management (list, delete, register)    │ │ │   ║
║  │  │  │ - Reports (summary, by-fruit, activities)       │ │ │   ║
║  │  │  │ - Statistics (staff-stats, dashboard-stats)     │ │ │   ║
║  │  │  └──────────────────────────────────────────────────┘ │ │   ║
║  │  │  ┌──────────────────────────────────────────────────┐ │ │   ║
║  │  │  │ FARMER ROUTES                                   │ │ │   ║
║  │  │  │ - GET /farmer/dashboard (View dashboard)        │ │ │   ║
║  │  │  └──────────────────────────────────────────────────┘ │ │   ║
║  │  │  ┌──────────────────────────────────────────────────┐ │ │   ║
║  │  │  │ API ROUTES (General)                             │ │ │   ║
║  │  │  │ - GET /api/items                                │ │ │   ║
║  │  │  │ - POST /api/items                               │ │ │   ║
║  │  │  └──────────────────────────────────────────────────┘ │ │   ║
║  │  └────────────────────────────────────────────────────────┘ │   ║
║  │                                                             │   ║
║  │  ┌────────────────────────────────────────────────────────┐ │   ║
║  │  │  Security Features                                     │ │   ║
║  │  │  - JWT Token Validation (expires 1 hour)              │ │   ║
║  │  │  - Role-based Access Control (Admin/Staff/Farmer)     │ │   ║
║  │  │  - Password Hashing (bcryptjs)                        │ │   ║
║  │  │  - CORS Enabled                                       │ │   ║
║  │  │  - Input Validation & Sanitization                    │ │   ║
║  │  └────────────────────────────────────────────────────────┘ │   ║
║  └─────────────────────────────────────────────────────────────┘   ║
║                                                                       ║
╚═════════════════════════════════════════════════════════════════════════╝
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
   SQL Queries            Connection Pool
   (db.query)             (mysql.createPool)
        │                       │
        └───────────┬───────────┘
                    ▼
╔═══════════════════════════════════════════════════════════════════════╗
║                  DATA LAYER (MySQL Database)                         ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  Database: emali_fruits (localhost)                                   ║
║                                                                       ║
║  ┌────────────────────────────────────────────────────────────────┐ ║
║  │ Table: admins                                                  │ ║
║  │ ├─ id (Primary Key)                                           │ ║
║  │ ├─ username (Unique)                                          │ ║
║  │ ├─ password (Hashed)                                          │ ║
║  │ ├─ role (admin/staff)                                         │ ║
║  │ └─ timestamps                                                 │ ║
║  └────────────────────────────────────────────────────────────────┘ ║
║                                                                       ║
║  ┌────────────────────────────────────────────────────────────────┐ ║
║  │ Table: users (Farmers)                                         │ ║
║  │ ├─ id (Primary Key)                                           │ ║
║  │ ├─ regNo (Registration Number - Unique)                       │ ║
║  │ ├─ name, email, phone (Unique)                                │ ║
║  │ ├─ password (Hashed)                                          │ ║
║  │ ├─ accountNumber, paymentPreference                           │ ║
║  │ ├─ registeredBy (Admin who registered)                        │ ║
║  │ └─ timestamps                                                 │ ║
║  └────────────────────────────────────────────────────────────────┘ ║
║                                                                       ║
║  ┌────────────────────────────────────────────────────────────────┐ ║
║  │ Table: fruits                                                  │ ║
║  │ ├─ id (Primary Key)                                           │ ║
║  │ ├─ fruitId (Unique Identifier)                                │ ║
║  │ ├─ fruitName                                                  │ ║
║  │ ├─ pricePerKg                                                 │ ║
║  │ └─ timestamps                                                 │ ║
║  └────────────────────────────────────────────────────────────────┘ ║
║                                                                       ║
║  ┌────────────────────────────────────────────────────────────────┐ ║
║  │ Table: inventory                                               │ ║
║  │ ├─ id (Primary Key)                                           │ ║
║  │ ├─ regNo (Foreign Key → users.regNo)                          │ ║
║  │ ├─ fruitId (Foreign Key → fruits.fruitId)                     │ ║
║  │ ├─ quantity (kg)                                              │ ║
║  │ ├─ totalAmount (price)                                        │ ║
║  │ ├─ recordedBy (Staff member name)                             │ ║
║  │ └─ timestamps                                                 │ ║
║  └────────────────────────────────────────────────────────────────┘ ║
║                                                                       ║
║  ┌────────────────────────────────────────────────────────────────┐ ║
║  │ Table: payments                                                │ ║
║  │ ├─ id (Primary Key)                                           │ ║
║  │ ├─ regNo (Foreign Key → users.regNo)                          │ ║
║  │ ├─ amount (paid)                                              │ ║
║  │ ├─ paymentMode (CASH/MPESA/BANK_TRANSFER)                     │ ║
║  │ ├─ recordedBy (Staff member name)                             │ ║
║  │ └─ timestamps                                                 │ ║
║  └────────────────────────────────────────────────────────────────┘ ║
║                                                                       ║
║  ┌────────────────────────────────────────────────────────────────┐ ║
║  │ Table: items (Legacy - for API compatibility)                 │ ║
║  │ ├─ id (Primary Key)                                           │ ║
║  │ ├─ name                                                       │ ║
║  │ ├─ description                                                │ ║
║  │ └─ timestamps                                                 │ ║
║  └────────────────────────────────────────────────────────────────┘ ║
║                                                                       ║
╚═══════════════════════════════════════════════════════════════════════╝
```

## Data Flow Sequence Diagram

```
┌─────────────┐                ┌─────────────┐               ┌──────────────┐
│  Browser    │                │   Express   │               │    MySQL     │
│  (Frontend) │                │   Server    │               │  Database    │
└──────┬──────┘                └──────┬──────┘               └──────┬───────┘
       │                              │                             │
       │  1. POST /userlogin          │                             │
       ├─ {phone, password} ────────>│                             │
       │                              │  2. Query users table      │
       │                              ├────── SELECT * FROM users  │
       │                              │─────── WHERE phone = ? ───>│
       │                              │                             │
       │                              │        3. Return user row   │
       │                              │<────────────────────────────│
       │                              │                             │
       │                              │  4. Compare password       │
       │                              │  (bcrypt.compare)          │
       │                              │                             │
       │  5. Return JWT token         │                             │
       │<────────────────────────────────                           │
       │                              │                             │
       │ 6. Store token + redirect    │                             │
       │                              │                             │
       │  7. GET /farmer/dashboard    │                             │
       │     (token in header) ──────>│                             │
       │                              │  8. Verify JWT token       │
       │                              │  Extract regNo from token   │
       │                              │                             │
       │                              │  9. Query user details     │
       │                              ├─ SELECT * FROM users ─────>│
       │                              │─ WHERE regNo = ?           │
       │                              │                             │
       │                              │  10. Query inventory       │
       │                              ├──────────────────────────>│
       │                              │  SELECT FROM inventory i   │
       │                              │  JOIN fruits f             │
       │                              │  WHERE regNo = ?           │
       │                              │                             │
       │                              │  11. Query payments        │
       │                              ├──────────────────────────>│
       │                              │  SELECT FROM payments      │
       │                              │  WHERE regNo = ?           │
       │                              │                             │
       │                              │  12. Return all results    │
       │                              │<─────────────────────────────
       │  13. Return JSON with all    │                             │
       │      farmer data             │                             │
       │<────────────────────────────────                           │
       │                              │                             │
       │ 14. Render dashboard UI      │                             │
       │ with inventory & payments    │                             │
```

## Role-Based Access Control (RBAC)

```
┌──────────────────────────────────────────────────────┐
│            User Roles & Permissions                  │
├──────────────────────────────────────────────────────┤
│                                                      │
│  👨‍💼 ADMIN                                          │
│  ├─ Can register staff                              │
│  ├─ Can delete staff                                │
│  ├─ Can add fruits & set prices                     │
│  ├─ Can add inventory for farmers                    │
│  ├─ Can view all farmers                            │
│  ├─ Can delete farmers                              │
│  ├─ Can record payments                             │
│  ├─ Can view all reports                            │
│  ├─ Can view dashboard statistics                   │
│  └─ Can access admin panel fully                    │
│                                                      │
│  👤 STAFF                                           │
│  ├─ Can view fruit list                             │
│  ├─ Can add inventory                               │
│  ├─ Can view farmer list                            │
│  ├─ Can view farmer dashboard                       │
│  ├─ Can record payments (if admin=true)             │
│  └─ Can view assigned reports only                  │
│                                                      │
│  🌾 FARMER                                          │
│  ├─ Can login with phone/email                      │
│  ├─ Can view own dashboard                          │
│  ├─ Can view own inventory history                  │
│  ├─ Can view own payment history                    │
│  └─ Can see account balance                         │
│                                                      │
└──────────────────────────────────────────────────────┘
```

## Environment Configuration

```
┌──────────────────────────────────────────────────────┐
│        Configuration (well/backend/db.js)            │
├──────────────────────────────────────────────────────┤
│                                                      │
│  Database Host:      localhost                       │
│  Database Port:      3306 (default MySQL)            │
│  Database User:      root                            │
│  Database Password:  bahati32901373#                │
│  Database Name:      emali_fruits                    │
│                                                      │
│  Server Port:        5000                            │
│  JWT Secret:         emali_secret_key               │
│  Token Expiry:       1 hour                          │
│                                                      │
│  Connection Pool:                                    │
│  ├─ Connections:     10                             │
│  ├─ Queue Limit:     0 (unlimited wait)             │
│  └─ Type:            mysql2 (native bindings)       │
│                                                      │
└──────────────────────────────────────────────────────┘
```

## File Structure

```
well/backend/
├── server.js                    ← Main Express server (21+ routes)
├── db.js                        ← MySQL connection pool
├── package.json                 ← Dependencies (express, mysql2, jwt, bcrypt)
│
├── fullstack-app/
│   ├── backend/
│   │   ├── src/
│   │   │   ├── app.js          ← App initialization (updated to MySQL)
│   │   │   ├── db.js           ← DB connection (mysql2)
│   │   │   ├── routes/
│   │   │   │   └── index.js    ← Routes (updated with module exports)
│   │   │   └── controllers/
│   │   │       └── index.js    ← Controllers (implemented with db queries)
│   │   └── package.json        ← Updated to use mysql2
│   │
│   └── database/
│       └── schema.sql          ← Complete MySQL schema (all tables)
│
└── [migration scripts for existing data]

well/FRONTEND/
├── login.html                  ← Main entry point
├── farmerview.html             ← Farmer dashboard
├── farmdashboard.html          ← Farm dashboard
├── Admindashboard.html         ← Admin dashboard
└── style.css                   ← Styling
```

---
**Architecture Status**: ✅ Complete - All layers properly connected
**Database**: ✅ MySQL with connection pooling
**Authentication**: ✅ JWT-based with role management
**API**: ✅ 21+ RESTful endpoints implemented
