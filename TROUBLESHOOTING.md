# Troubleshooting Guide - Database Connection Issues

## Common Issues & Solutions

### ❌ Error: "Cannot find module 'mysql2'"

**Problem**: When running `npm start`, you get:
```
Cannot find module 'mysql2'
```

**Solution**:
```bash
cd well/backend
npm install
```

Make sure you're in the correct directory and `npm install` completes successfully.

---

### ❌ Error: "Connection refused: 127.0.0.1:3306"

**Problem**: Backend can't connect to MySQL database:
```
Error: connect ECONNREFUSED 127.0.0.1:3306
```

**Solution**:
1. **Start MySQL service** (Windows):
   ```powershell
   # If using MySQL installer
   net start MySQL80
   # Or use MySQL command line
   ```

2. **Verify MySQL is running**:
   ```bash
   netstat -an | findstr 3306
   ```

3. **Check credentials** in `well/backend/db.js`:
   ```javascript
   const pool = mysql.createPool({
       host: "localhost",      // Change if needed
       user: "root",           // Verify username
       password: "bahati32901373#",  // Verify password
       database: "emali_fruits" // Database must exist
   });
   ```

---

### ❌ Error: "Unknown database 'emali_fruits'"

**Problem**: MySQL server is running but database doesn't exist:
```
Error: ER_BAD_DB_ERROR: Unknown database 'emali_fruits'
```

**Solution**:
```bash
# Connect to MySQL
mysql -u root -p
# Enter password: bahati32901373#

# Create database
mysql> CREATE DATABASE IF NOT EXISTS emali_fruits;
mysql> USE emali_fruits;

# Create tables (run the schema)
mysql> SOURCE well/backend/fullstack-app/database/schema.sql;

# Verify
mysql> SHOW TABLES;
mysql> EXIT;
```

---

### ❌ Error: "Access denied for user 'root'@'localhost'"

**Problem**: Wrong MySQL password:
```
Error: ER_ACCESS_DENIED_FOR_USER: Access denied for user 'root'@'localhost' (using password: YES)
```

**Solution**:
1. **Find your actual MySQL password** (check installation notes or reset it)

2. **Update credentials** in `well/backend/db.js`:
   ```javascript
   password: "YOUR_ACTUAL_PASSWORD"  // ← Update this
   ```

3. **Or reset MySQL password** (Windows):
   ```bash
   # This will prompt you to set new password
   mysql -u root
   # Then set password:
   mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY 'bahati32901373#';
   mysql> EXIT;
   ```

---

### ❌ Error: "Cannot GET /" 

**Problem**: Server is running but frontend not loading:
```
Error: Cannot GET / (when visiting http://localhost:5000)
```

**Solution**:
1. **Check frontend path** in `well/backend/server.js`:
   ```javascript
   // Line should exist:
   app.use(express.static(path.join(__dirname, "../FRONTEND")));
   
   app.get("/", (req, res) => {
       res.sendFile(path.join(__dirname, "../FRONTEND/login.html"));
   });
   ```

2. **Verify files exist**:
   - `well/FRONTEND/login.html` ✓
   - `well/FRONTEND/style.css` ✓

3. **Check path separators** (Windows uses backslashes):
   ```javascript
   // Should auto-work with path.join()
   path.join(__dirname, "../FRONTEND/login.html")
   ```

---

### ❌ Error: "Login fails with 'Cannot POST /login'"

**Problem**: Frontend tries to log in but gets 404:
```
POST /login - 404 Not Found
```

**Solution**:
1. **Verify endpoint exists** in `well/backend/server.js`:
   ```javascript
   app.post("/login", (req, res) => {
       // Should be present
   });
   ```

2. **Check server is running**:
   ```bash
   npm start
   # Output should show:
   # 🚀 Server running on http://localhost:5000
   ```

3. **Check frontend fetch URL** in `well/FRONTEND/login.html`:
   ```javascript
   // Should match:
   let url = "/login";  // For admin/staff
   let url = "/userlogin";  // For farmer
   ```

---

### ❌ Error: "InvalidCharset name 'utf8mb4'"

**Problem**: Character encoding issue with MySQL:
```
Error: InvalidCharset name 'utf8mb4' in charset index -1
```

**Solution**:
1. **Update MySQL connection** in `well/backend/db.js`:
   ```javascript
   const pool = mysql.createPool({
       host: "localhost",
       user: "root",
       password: "bahati32901373#",
       database: "emali_fruits",
       charset: "utf8mb4",  // ← Add this
       waitForConnections: true,
       connectionLimit: 10,
       queueLimit: 0
   });
   ```

2. **Or downgrade to utf8**:
   ```javascript
   charset: "utf8"  // More compatible
   ```

---

### ❌ Error: "Database connection pool is closed"

**Problem**: After some time, connections stop working:
```
Error: Database connection pool is closed
```

**Solution**:
1. **Don't pool.close()** - Keep pool open for entire app lifetime
2. **Restart server**:
   ```bash
   # Stop: Ctrl+C
   npm start
   ```

3. **Check for memory leaks** in route handlers:
   ```javascript
   // Good practice:
   db.query(sql, params, (err, results) => {
       if (err) return res.status(500).json(err);
       res.json(results);  // Always respond
   });
   ```

---

### ❌ Error: "Login token is invalid or expired"

**Problem**: After login, getting "Invalid token" errors:
```
Error: Invalid token
```

**Solution**:
1. **JWT expires after 1 hour**:
   ```javascript
   // In server.js
   jwt.sign(payload, SECRET, { expiresIn: "1h" })  // Expires in 1 hour
   ```
   - Solution: Log in again

2. **Verify token is sent in request**:
   ```javascript
   // Frontend should send:
   fetch('/admin/staff-list', {
       headers: {
           'Authorization': 'Bearer ' + token  // Bearer + space + token
       }
   })
   ```

3. **Check SECRET key** matches in both places:
   ```javascript
   // both must match:
   const SECRET = "emali_secret_key";
   ```

---

### ❌ Error: "CORS policy: No 'Access-Control-Allow-Origin' header"

**Problem**: Cross-Origin Request Blocked:
```
Access to fetch has been blocked by CORS policy
```

**Solution**:
1. **Verify CORS is enabled** in `well/backend/server.js`:
   ```javascript
   const cors = require('cors');
   app.use(cors());  // Should be there
   ```

2. **If still having issues**, configure CORS explicitly:
   ```javascript
   app.use(cors({
       origin: "*",
       credentials: true,
       methods: ["GET", "POST", "PUT", "DELETE"]
   }));
   ```

3. **Restart server** after changes:
   ```bash
   # Ctrl+C then:
   npm start
   ```

---

### ❌ Error: "TypeError: Cannot read property 'results' of undefined"

**Problem**: Frontend tries to access non-existent response property:
```
TypeError: Cannot read property 'results' of undefined
```

**Solution**:
1. **Check API response format**:
   ```javascript
   // Backend sends JSON, e.g.:
   res.json({ token: "...", username: "..." })
   
   // Frontend should access:
   const data = await res.json();
   console.log(data.token);  // Not data.results
   ```

2. **Log response in frontend** to debug:
   ```javascript
   const data = await res.json();
   console.log('Full response:', data);  // See what's returned
   ```

---

### ❌ Error: "ER_DUP_ENTRY: Duplicate entry"

**Problem**: Trying to insert duplicate value in unique column:
```
ER_DUP_ENTRY: Duplicate entry 'email@example.com' for key 'email'
```

**Solution**:
1. **Check unique constraints** in schema:
   ```sql
   -- These are unique:
   username UNIQUE
   email UNIQUE
   phone UNIQUE
   regNo UNIQUE
   fruitId UNIQUE
   ```

2. **Solution depends on operation**:
   ```javascript
   // If registering farmer with same email:
   // Clear email or use different one
   
   // If email already exists:
   db.query("SELECT * FROM users WHERE email = ?", [email], (err, results) => {
       if (results.length > 0) {
           // Email already registered - show error
       }
   });
   ```

---

### ❌ Error: Tables don't exist after schema import

**Problem**: Schema ran but tables not created:
```
Error: ER_NO_SUCH_TABLE: Table 'emali_fruits.users' doesn't exist
```

**Solution**:
1. **Verify database selected**:
   ```bash
   mysql -u root -p emali_fruits  # ← Include database name
   mysql> SHOW TABLES;  # Should list all tables
   ```

2. **Re-run schema**:
   ```bash
   mysql -u root -p emali_fruits < well/backend/fullstack-app/database/schema.sql
   ```

3. **Check for schema errors**:
   ```bash
   # Run schema with verbose output
   mysql -u root -p -v -v -v emali_fruits < schema.sql
   ```

---

### ❌ Error: "PORT 5000 already in use"

**Problem**: Another process using port 5000:
```
Error: listen EADDRINUSE: address already in use :::5000
```

**Solution**:
1. **Find process using port 5000** (Windows PowerShell):
   ```powershell
   Get-Process | Where-Object { $_.ID -eq (Get-NetTCPConnection -LocalPort 5000).OwningProcess }
   ```

2. **Kill the process**:
   ```powershell
   Stop-Process -Id [PID] -Force
   ```

3. **Or use different port** in `server.js`:
   ```javascript
   const PORT = process.env.PORT || 5001;  // Changed from 5000 to 5001
   ```

4. **Then access at new port**:
   ```
   http://localhost:5001
   ```

---

### ✅ Verify Everything is Working

Run this test to confirm database connection:

```bash
cd well/backend
node -e "
const db = require('./db');
db.getConnection((err, connection) => {
    if (err) {
        console.error('❌ Database connection failed:', err.message);
    } else {
        console.log('✅ Database connection successful!');
        
        // Test query
        connection.query('SHOW TABLES;', (err, results) => {
            if (err) {
                console.error('❌ Query failed:', err.message);
            } else {
                console.log('✅ Tables found:', results.length);
            }
            connection.release();
        });
    }
});
"
```

---

### 🆘 Still Having Issues?

1. **Check logs carefully** - Error messages usually indicate the problem
2. **Restart everything**:
   ```bash
   # Stop server: Ctrl+C
   # Restart MySQL service
   # Run again: npm start
   ```

3. **Clear browser cache**:
   - Open DevTools (F12)
   - Right-click refresh button → Empty cache and hard refresh
   - Or press Ctrl+Shift+Delete

4. **Check console logs**:
   - **Backend**: Watch terminal output for errors
   - **Frontend**: Press F12 → Console tab → Look for errors

5. **Compare with working version**:
   - Check all file paths match exactly
   - Verify database credentials
   - Ensure all dependencies installed

---
**Last Updated**: January 17, 2026
**Status**: ✅ Database Connection Complete
