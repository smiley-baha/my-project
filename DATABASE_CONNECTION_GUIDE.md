# Database Connection Setup Guide

## Overview
The application is fully connected with a MySQL database. The backend server (`server.js`) communicates with the MySQL database to handle:
- User authentication (farmers, staff, admin)
- Inventory management
- Payment tracking
- Fruit management
- Reports and analytics

## Database Configuration

### Database Credentials
- **Host**: localhost
- **User**: root
- **Password**: bahati32901373#
- **Database**: emali_fruits

### Database Tables
The following tables are created in the `emali_fruits` database:

1. **admins** - Staff and admin user accounts
2. **users** - Farmer accounts
3. **fruits** - Fruit types and pricing
4. **inventory** - Farmer produce inventory records
5. **payments** - Payment transactions
6. **items** - Legacy items table for compatibility

## Backend Architecture

### Main Backend Server
**Location**: `well/backend/server.js`
- Runs on port 5000
- Uses MySQL connection pool for database operations
- Implements JWT authentication
- Provides REST API endpoints for:
  - User login and registration
  - Admin/staff management
  - Inventory tracking
  - Payment processing
  - Reporting and analytics

### Database Connection File
**Location**: `well/backend/db.js`
```javascript
const mysql = require("mysql2");
const pool = mysql.createPool({
    host: "localhost",
    user: "root",
    password: "bahati32901373#",
    database: "emali_fruits",
    waitForConnections: true,
    connectionLimit: 10,
    queueLimit: 0
});
```

## API Endpoints

### Authentication
- `POST /login` - Admin/Staff login
- `POST /userlogin` - Farmer login
- `POST /register` - Farmer self-registration

### Admin Functions
- `GET /admin/staff-list` - View staff members
- `POST /admin/register-staff` - Register new staff
- `DELETE /admin/staff/:username` - Remove staff
- `GET /admin/farmers` - View all farmers
- `POST /admin/fruit` - Add fruit type
- `PUT /admin/fruit/:fruitId` - Update fruit
- `GET /admin/fruits` - List fruits
- `POST /admin/inventory` - Add inventory
- `GET /admin/inventory` - View inventory
- `GET /admin/payment/:regNo` - View farmer payments
- `POST /admin/make-payment` - Record payment

### Farmer Functions
- `GET /farmer/dashboard` - Get farmer dashboard data

### Reports
- `GET /admin/reports/summary` - Summary report
- `GET /admin/reports/by-fruit` - Report by fruit type
- `GET /admin/reports/activities` - Activity log
- `GET /admin/reports/farmers-registered` - Farmer registrations

### Stats
- `GET /admin/staff-stats` - Staff member statistics
- `GET /admin/dashboard-stats` - Admin dashboard statistics

## Frontend Files

### Login Interface
**Location**: `well/FRONTEND/login.html`
- Provides role-based login (Farmer, Staff, Admin)
- Sends credentials to `/login` (admin/staff) or `/userlogin` (farmers)
- Stores JWT token and user info in localStorage

### Dashboards
- `farmdashboard.html` - Farmer dashboard (redirects from `farmerview.html`)
- `Admindashboard.html` - Admin/Staff dashboard
- `style.css` - Styling for all pages

## How to Connect/Run

### Prerequisites
1. MySQL server running on localhost
2. Database `emali_fruits` created
3. Node.js installed

### Step 1: Create Database and Tables
```bash
mysql -u root -p < well/backend/fullstack-app/database/schema.sql
```

### Step 2: Install Dependencies
```bash
cd well/backend
npm install
```

### Step 3: Start the Server
```bash
npm start
# or for development with auto-reload
npm install -g nodemon
nodemon server.js
```

The server will:
- Connect to MySQL database
- Test connection pool
- Listen on http://localhost:5000
- Serve the frontend from `FRONTEND/` folder

### Step 4: Access the Application
Open your browser and navigate to:
```
http://localhost:5000
```

## Testing Database Connection

Run the test file to verify database connectivity:
```bash
cd well/backend
node test_validation.js
```

## Security Notes
- Passwords are hashed using bcryptjs before storage
- JWT tokens expire after 1 hour
- Role-based access control (RBAC) implemented
- CORS enabled for cross-origin requests

## Environment Variables (Optional)
You can use a `.env` file to override defaults:
```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=bahati32901373#
DB_NAME=emali_fruits
PORT=5000
SECRET=emali_secret_key
```

## Troubleshooting

### Connection Failed
- Ensure MySQL is running
- Check credentials in `well/backend/db.js`
- Verify database `emali_fruits` exists
- Check port 3306 is accessible

### JWT Errors
- Clear localStorage and log in again
- Check token expiration (1 hour)

### Missing Tables
- Run schema.sql to create tables
- Check database is selected

---
**Status**: ✅ Database fully connected and ready for use
