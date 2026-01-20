# Quick Start - Database Connected ✅

## Current Status
Your application is **fully database-connected** with MySQL. All components are properly configured to work together.

## Start the Application

### 1️⃣ Install Dependencies
```powershell
cd well/backend
npm install
```

### 2️⃣ Set Up Database (First Time Only)
```powershell
# Make sure MySQL is running, then:
mysql -u root -p
# Enter password: bahati32901373#

# In MySQL shell:
mysql> CREATE DATABASE IF NOT EXISTS emali_fruits;
mysql> USE emali_fruits;
mysql> source fullstack-app/database/schema.sql;
mysql> exit;
```

### 3️⃣ Start the Backend Server
```powershell
npm start
```

Output should show:
```
✅ MySQL Pool Connected
🚀 Server running on http://localhost:5000
```

### 4️⃣ Access the Application
Open your browser and go to:
```
http://localhost:5000
```

## Test Logins

### Admin Account
- **Username**: admin
- **Password**: admin123

### Create a Test Farmer (as Admin)
1. Log in as Admin
2. Go to "Register Farmer"
3. Fill in farmer details
4. Farmer will get a Registration Number (REG0001, etc.)

### Farmer Login
- Use the phone number or email registered
- Use the password set during registration

## Database Structure

```
emali_fruits (Database)
├── admins (Staff & Admin users)
├── users (Farmer accounts)
├── fruits (Fruit types)
├── inventory (Produce records)
├── payments (Payment transactions)
└── items (Legacy table)
```

## Key Files

| File | Purpose |
|------|---------|
| `well/backend/server.js` | Main backend server with all API endpoints |
| `well/backend/db.js` | MySQL connection pool configuration |
| `well/FRONTEND/login.html` | Login page (starts here) |
| `well/FRONTEND/farmerview.html` → `farmdashboard.html` | Farmer dashboard |
| `well/FRONTEND/Admindashboard.html` | Admin/Staff dashboard |
| `well/backend/fullstack-app/database/schema.sql` | Database schema |

## What's Connected

✅ **Frontend** → Makes API calls to backend  
✅ **Backend** → Connects to MySQL database  
✅ **Database** → Stores all application data  
✅ **Authentication** → JWT-based login system  
✅ **Roles** → Admin, Staff, Farmer access control  

## Troubleshooting

**Problem**: "Connection refused" error
- **Solution**: Make sure MySQL is running and database exists

**Problem**: "Cannot find module 'mysql2'"
- **Solution**: Run `npm install` in `well/backend` folder

**Problem**: Login not working
- **Solution**: Check browser console (F12) for error messages

## Next Steps

1. Start the server (`npm start`)
2. Create admin account if needed
3. Register farmers
4. Record inventory and payments
5. View reports and analytics

---
**For detailed API documentation**: See `DATABASE_CONNECTION_GUIDE.md`
