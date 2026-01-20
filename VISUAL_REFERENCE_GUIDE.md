# Database Connection - Visual Reference Guide

## 🎯 Quick Reference Cards

### Database Connection Details
```
╔════════════════════════════════════════════╗
║     MySQL Database Configuration           ║
╠════════════════════════════════════════════╣
║ Host:              localhost               ║
║ Port:              3306                    ║
║ User:              root                    ║
║ Password:          bahati32901373#        ║
║ Database:          emali_fruits             ║
║ Connection Type:   Pool (10 connections)   ║
╚════════════════════════════════════════════╝
```

### Server Configuration
```
╔════════════════════════════════════════════╗
║     Express Server Configuration           ║
╠════════════════════════════════════════════╣
║ Port:              5000                    ║
║ Hostname:          localhost               ║
║ URL:               http://localhost:5000   ║
║ Frontend Path:     ../FRONTEND/            ║
║ Static Files:      Yes (login.html, etc)   ║
║ CORS:              Enabled                 ║
║ Authentication:    JWT (1 hour expiry)     ║
╚════════════════════════════════════════════╝
```

### Authentication Configuration
```
╔════════════════════════════════════════════╗
║     Authentication & Authorization         ║
╠════════════════════════════════════════════╣
║ Method:            JWT (JSON Web Token)    ║
║ Secret Key:        emali_secret_key        ║
║ Token Expiry:      1 hour (3600 seconds)   ║
║ Hash Algorithm:    bcryptjs (10 rounds)    ║
║ Roles:             admin, staff, farmer    ║
╚════════════════════════════════════════════╝
```

---

## 🛣️ Route Map

### Authentication Routes
```
LOGIN FLOW:
┌─────────────────────────────────────────────┐
│ POST /login (Admin/Staff)                   │
├─────────────────────────────────────────────┤
│ Input:  { username, password }              │
│ Process: Check admins table                 │
│ Output: { token, username, role }           │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│ POST /userlogin (Farmer)                    │
├─────────────────────────────────────────────┤
│ Input:  { phone, password }                 │
│ Process: Check users table                  │
│ Output: { token, name, regNo }              │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│ POST /register (Self-register Farmer)       │
├─────────────────────────────────────────────┤
│ Input:  { name, email, phone, password }    │
│ Process: Insert to users table              │
│ Output: { regNo, message }                  │
└─────────────────────────────────────────────┘
```

### Protected Routes (Require JWT Token)
```
ADMIN ROUTES (Requires role='admin'):
┌─────────────────────────────────────────────┐
│ GET /admin/staff-list                       │
│ POST /admin/register-staff                  │
│ DELETE /admin/staff/:username               │
│ POST /admin/fruit                           │
│ PUT /admin/fruit/:fruitId                   │
│ GET /admin/fruits                           │
│ POST /admin/inventory                       │
│ GET /admin/inventory                        │
│ POST /admin/make-payment                    │
│ GET /admin/payment/:regNo                   │
│ GET /admin/farmers                          │
│ DELETE /admin/farmer/:regNo                 │
└─────────────────────────────────────────────┘

STAFF ROUTES (Requires role='admin' or 'staff'):
┌─────────────────────────────────────────────┐
│ POST /admin/register-farmer                 │
│ POST /admin/inventory                       │
│ POST /admin/make-payment                    │
│ GET /admin/reports/*                        │
│ GET /admin/staff-stats                      │
└─────────────────────────────────────────────┘

FARMER ROUTES (Requires regNo):
┌─────────────────────────────────────────────┐
│ GET /farmer/dashboard                       │
└─────────────────────────────────────────────┘
```

---

## 📊 Database Table Relationships

```
┌─────────────────────────────────────────────────────────────┐
│                    Database Schema                          │
└─────────────────────────────────────────────────────────────┘

┌──────────────────────┐
│      admins          │
├──────────────────────┤
│ id (PK)              │
│ username (UNIQUE)    │
│ password (hashed)    │
│ role (admin/staff)   │
│ timestamps           │
└──────────────────────┘
        │
        │
        └─── Uses in inventory.recordedBy
        └─── Uses in users.registeredBy
        └─── Uses in payments.recordedBy

┌──────────────────────┐        ┌──────────────────────┐
│      users           │        │      fruits          │
├──────────────────────┤        ├──────────────────────┤
│ id (PK)              │        │ id (PK)              │
│ regNo (UNIQUE)       │◄──┐    │ fruitId (UNIQUE)     │
│ name                 │   │    │ fruitName            │
│ email (UNIQUE)       │   │    │ pricePerKg           │
│ phone (UNIQUE)       │   │    │ timestamps           │
│ password (hashed)    │   │    └──────────────────────┘
│ accountNumber        │   │
│ paymentPreference    │   │    ┌──────────────────────┐
│ registeredBy         │   │    │   inventory          │
│ timestamps           │   │    ├──────────────────────┤
└──────────────────────┘   │    │ id (PK)              │
        ▲                  │    │ regNo (FK to users)  │
        │                  │    │ fruitId (FK→fruits)  │
        │                  │    │ quantity             │
        │                  └───►│ totalAmount          │
        │                       │ recordedBy           │
        │                       │ timestamps           │
        │                       └──────────────────────┘
        │
        │    ┌──────────────────────┐
        └────┤     payments         │
             ├──────────────────────┤
             │ id (PK)              │
             │ regNo (FK→users)     │
             │ amount               │
             │ paymentMode          │
             │ recordedBy           │
             │ timestamps           │
             └──────────────────────┘
```

---

## 🔄 User Journey Maps

### Farmer Journey
```
START
  │
  ├─→ Visit http://localhost:5000
  │
  ├─→ See login.html
  │
  ├─→ Select "Farmer" role
  │
  ├─→ Enter phone/email & password
  │
  ├─→ Click "Login"
  │    └─→ POST /userlogin
  │        └─→ Backend verifies credentials
  │            └─→ Return JWT token
  │
  ├─→ localStorage saves token
  │
  ├─→ Redirected to farmerview.html
  │
  ├─→ Fetches /farmer/dashboard with token
  │    └─→ Backend returns farmer data
  │
  ├─→ See dashboard with:
  │    ├─ Inventory history
  │    ├─ Payment history
  │    └─ Current balance
  │
  └─→ Can view data (read-only)
```

### Admin Journey
```
START
  │
  ├─→ Visit http://localhost:5000
  │
  ├─→ See login.html
  │
  ├─→ Select "Admin" role
  │
  ├─→ Enter username & password
  │
  ├─→ Click "Login"
  │    └─→ POST /login
  │        └─→ Backend verifies credentials
  │            └─→ Return JWT token + role
  │
  ├─→ localStorage saves token
  │
  ├─→ Redirected to Admindashboard.html
  │
  ├─→ Can perform various actions:
  │    ├─ Register/manage farmers
  │    ├─ Register/delete staff
  │    ├─ Manage fruit types & prices
  │    ├─ Record inventory
  │    ├─ Process payments
  │    ├─ View reports
  │    └─ View statistics
  │
  └─→ All operations saved to database
```

---

## 🔌 API Request/Response Examples

### Example 1: Farmer Login
```
REQUEST:
POST /userlogin
Content-Type: application/json

{
  "phone": "0712345678",
  "password": "password123"
}

RESPONSE (200 OK):
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "name": "John Farmer",
  "regNo": "REG0001",
  "role": "farmer"
}

RESPONSE (401 Unauthorized):
{
  "message": "Invalid credentials"
}
```

### Example 2: Get Farmer Dashboard
```
REQUEST:
GET /farmer/dashboard
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

RESPONSE (200 OK):
{
  "farmer": {
    "name": "John Farmer",
    "email": "john@example.com",
    "phone": "0712345678",
    "regNo": "REG0001",
    "accountNumber": "1234567890"
  },
  "inventory": [
    {
      "fruitId": "MANGO001",
      "fruitName": "Mango",
      "quantity": 50,
      "totalAmount": 5000,
      "createt_at": "2024-01-15T10:30:00.000Z"
    }
  ],
  "summary": {
    "totalAmount": "5000.00",
    "totalPaid": "3000.00",
    "balance": "2000.00",
    "paymentMode": "CASH"
  },
  "payments": [...]
}
```

### Example 3: Record Payment
```
REQUEST:
POST /admin/make-payment
Authorization: Bearer [admin-token]
Content-Type: application/json

{
  "regNo": "REG0001",
  "amount": 1000,
  "paymentMode": "CASH"
}

RESPONSE (200 OK):
{
  "message": "Payment recorded successfully"
}
```

---

## 📋 Database Query Examples

### Get Farmer with Inventory
```sql
SELECT u.*, 
       i.fruitId, f.fruitName, i.quantity, i.totalAmount
FROM users u
JOIN inventory i ON u.regNo = i.regNo
JOIN fruits f ON i.fruitId = f.fruitId
WHERE u.regNo = 'REG0001'
ORDER BY i.createt_at DESC
```

### Get Payment Summary
```sql
SELECT 
  u.name,
  u.regNo,
  SUM(i.totalAmount) as totalSupplied,
  SUM(p.amount) as totalPaid,
  SUM(i.totalAmount) - SUM(p.amount) as balance
FROM users u
LEFT JOIN inventory i ON u.regNo = i.regNo
LEFT JOIN payments p ON u.regNo = p.regNo
WHERE u.regNo = 'REG0001'
GROUP BY u.regNo
```

### Generate Report by Fruit
```sql
SELECT f.fruitName, 
       SUM(i.quantity) as totalKg, 
       SUM(i.totalAmount) as totalRevenue
FROM inventory i
JOIN fruits f ON i.fruitId = f.fruitId
WHERE DATE(i.createt_at) = '2024-01-15'
GROUP BY f.fruitId, f.fruitName
ORDER BY totalRevenue DESC
```

---

## 🚀 Startup Checklist

```
Before Running Server:
  □ MySQL installed and running
  □ Database 'emali_fruits' created
  □ Tables created from schema.sql
  □ Dependencies installed (npm install)
  □ Check database credentials in db.js
  □ Verify frontend files exist in FRONTEND/

Running the Application:
  □ cd well/backend
  □ npm start
  □ See "✅ MySQL Pool Connected" message
  □ See "🚀 Server running on http://localhost:5000"
  □ Open browser to http://localhost:5000

Testing Login:
  □ Select user role (Farmer/Staff/Admin)
  □ Enter credentials
  □ Should see appropriate dashboard
  □ Check browser console for errors (F12)
  □ Check terminal for backend errors

First Admin Account:
  □ Insert manually into MySQL:
    INSERT INTO admins (username, password, role) 
    VALUES ('admin', '$2a$10$...', 'admin');
    (Or use registration endpoint)
```

---

## 📞 Quick Fixes

| Problem | Solution |
|---------|----------|
| Connection refused | Start MySQL, check host/port |
| Unknown database | Run schema.sql in MySQL |
| Module not found | Run npm install |
| Port 5000 in use | Use PORT=5001 or kill process |
| Can't POST /login | Check server is running |
| Token expired | Log in again (1 hour limit) |
| CORS error | Verify CORS enabled in server |
| Can't see frontend | Check FRONTEND folder path |

---

**Status**: ✅ Complete - All systems connected and documented

**Ready to Use**: Yes - Follow QUICK_START.md

**Created**: January 17, 2026
