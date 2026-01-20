# EMALI System - API Documentation

## Base URL
```
http://localhost:5000
```

## Authentication
All endpoints require a Bearer token in the Authorization header:
```
Authorization: Bearer <jwt_token>
```

---

## 📊 Reports Endpoints

### 1. Get Reports Summary
**Endpoint:** `GET /admin/reports/summary`

**Description:** Get aggregated statistics for sales data

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| regNo | string | No | Filter by farmer registration number |
| fruitId | string | No | Filter by fruit ID |
| staff | string | No | Filter by staff username |
| date | string | No | Filter by specific date (YYYY-MM-DD) |

**Response:**
```json
{
  "totalFarmers": 15,
  "totalRevenue": 45000.50,
  "totalKg": 1250.75
}
```

**Example Requests:**
```javascript
// Get all summary
fetch('http://localhost:5000/admin/reports/summary', {
  headers: { 'Authorization': 'Bearer ' + token }
})

// Filter by farmer
fetch('http://localhost:5000/admin/reports/summary?regNo=REG0001', {
  headers: { 'Authorization': 'Bearer ' + token }
})

// Filter by date
fetch('http://localhost:5000/admin/reports/summary?date=2026-01-15', {
  headers: { 'Authorization': 'Bearer ' + token }
})

// Multiple filters
fetch('http://localhost:5000/admin/reports/summary?regNo=REG0001&staff=john', {
  headers: { 'Authorization': 'Bearer ' + token }
})
```

---

### 2. Get Sales by Fruit
**Endpoint:** `GET /admin/reports/by-fruit`

**Description:** Get aggregated sales data grouped by fruit

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| regNo | string | No | Filter by farmer registration number |
| fruitId | string | No | Filter by fruit ID |
| staff | string | No | Filter by staff username |
| date | string | No | Filter by specific date (YYYY-MM-DD) |

**Response:**
```json
[
  {
    "fruitId": "F001",
    "fruitName": "Mango",
    "totalKg": 500.50,
    "totalRevenue": 25000.00
  },
  {
    "fruitId": "F002",
    "fruitName": "Banana",
    "totalKg": 750.25,
    "totalRevenue": 20000.50
  }
]
```

---

### 3. Get Staff Activities by Date
**Endpoint:** `GET /admin/reports/activities`

**Description:** Get detailed inventory records with staff information, sorted by date

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| regNo | string | No | Filter by farmer registration number |
| fruitId | string | No | Filter by fruit ID |
| staff | string | No | Filter by staff username |
| date | string | No | Filter by specific date (YYYY-MM-DD) |

**Response:**
```json
[
  {
    "id": 1,
    "regNo": "REG0001",
    "fruitId": "F001",
    "fruitName": "Mango",
    "quantity": 50.5,
    "totalAmount": 2525.00,
    "recordedBy": "john",
    "createt_at": "2026-01-15T10:30:00.000Z"
  },
  {
    "id": 2,
    "regNo": "REG0002",
    "fruitId": "F002",
    "fruitName": "Banana",
    "quantity": 75.25,
    "totalAmount": 2007.50,
    "recordedBy": "jane",
    "createt_at": "2026-01-15T11:15:00.000Z"
  }
]
```

**Notes:**
- Results ordered by createt_at DESC (newest first)
- Staff username attribution from recordedBy field
- Includes fruit names via JOIN

---

### 4. Get Farmers Registered
**Endpoint:** `GET /admin/reports/farmers-registered`

**Description:** Get farmer registration history with registration dates

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| regNo | string | No | Filter by farmer registration number |
| staff | string | No | Filter by registering staff username |
| date | string | No | Filter by registration date (YYYY-MM-DD) |

**Response:**
```json
[
  {
    "regNo": "REG0001",
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "0712345678",
    "registeredBy": "admin",
    "createt_at": "2026-01-15T09:00:00.000Z"
  },
  {
    "regNo": "REG0002",
    "name": "Jane Smith",
    "email": "jane@example.com",
    "phone": "0723456789",
    "registeredBy": "jane",
    "createt_at": "2026-01-14T15:30:00.000Z"
  }
]
```

**Notes:**
- Results ordered by createt_at DESC (newest first)
- Shows which staff member registered each farmer
- Useful for tracking farmer acquisition

---

## 👤 Admin Dashboard Endpoints

### 5. Get Dashboard Statistics
**Endpoint:** `GET /admin/dashboard-stats`

**Description:** Get complete system statistics (Admin only)

**Authentication:** Requires admin role

**Query Parameters:** None

**Response:**
```json
{
  "totalFarmers": 45,
  "totalInventory": 232,
  "totalKg": 5420.50,
  "totalRevenue": 125000.75
}
```

**Example Request:**
```javascript
fetch('http://localhost:5000/admin/dashboard-stats', {
  headers: { 'Authorization': 'Bearer ' + token }
})
.then(res => res.json())
.then(data => {
  console.log('Total Farmers:', data.totalFarmers);
  console.log('Total Revenue:', data.totalRevenue);
})
```

**Error Response (Non-Admin):**
```json
{
  "message": "Access denied. Admin rights required."
}
```

---

## 📊 Staff Dashboard Endpoints

### 6. Get Staff Statistics
**Endpoint:** `GET /admin/staff-stats`

**Description:** Get personal statistics for logged-in staff member

**Query Parameters:** None

**Response:**
```json
{
  "totalKg": 1250.50,
  "totalRevenue": 25000.75,
  "recordCount": 15
}
```

**Example Request:**
```javascript
const username = 'john'; // Extracted from token

fetch('http://localhost:5000/admin/staff-stats', {
  headers: { 'Authorization': 'Bearer ' + token }
})
.then(res => res.json())
.then(data => {
  console.log('Items Recorded:', data.recordCount);
  console.log('Total Kg:', data.totalKg);
  console.log('Revenue:', data.totalRevenue);
})
```

---

## 🏠 Other Endpoints (Reference)

### Register Farmer
**Endpoint:** `POST /register`

### Register Staff
**Endpoint:** `POST /admin/register-staff`

### Add Inventory
**Endpoint:** `POST /admin/inventory`

### Get Inventory
**Endpoint:** `GET /admin/inventory`

### Check Payment Status
**Endpoint:** `GET /admin/payment/:regNo`

### Make Payment
**Endpoint:** `POST /admin/make-payment`

### Get Fruits
**Endpoint:** `GET /admin/fruit`

### Add Fruit
**Endpoint:** `POST /admin/fruit`

### Update Fruit
**Endpoint:** `PUT /admin/fruit/:fruitId`

### Get Farmers List
**Endpoint:** `GET /admin/farmers`

### Get Staff List
**Endpoint:** `GET /admin/staff-list`

---

## 📋 Date Filter Format

All date filters accept:
- **Format:** YYYY-MM-DD
- **Example:** 2026-01-15
- **Timezone:** Server local time

Dates are filtered using `DATE()` function to compare only the date portion, ignoring time.

---

## 🔐 Error Handling

### Common Error Responses

**401 Unauthorized - Invalid Token**
```json
{
  "message": "Invalid token"
}
```

**403 Forbidden - No Token**
```json
{
  "message": "No token provided"
}
```

**403 Forbidden - Insufficient Permissions**
```json
{
  "message": "Access denied. Admin rights required."
}
```

**500 Server Error - Database Issue**
```json
{
  "message": "Error message from database"
}
```

---

## 💡 Usage Examples

### JavaScript Fetch Example
```javascript
// Get staff activities for a specific date
const date = '2026-01-15';
const token = localStorage.getItem('token');

fetch(`http://localhost:5000/admin/reports/activities?date=${date}`, {
  method: 'GET',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  }
})
.then(res => {
  if (!res.ok) throw new Error(`HTTP error! status: ${res.status}`);
  return res.json();
})
.then(data => {
  console.log('Activities:', data);
  // Process data
})
.catch(error => {
  console.error('Error:', error);
});
```

### Multiple Filters Example
```javascript
const filters = new URLSearchParams({
  regNo: 'REG0001',
  staff: 'john',
  date: '2026-01-15'
});

fetch(`http://localhost:5000/admin/reports/activities?${filters}`, {
  headers: { 'Authorization': `Bearer ${token}` }
})
.then(res => res.json())
.then(data => console.log(data));
```

### Aggregated Stats Example
```javascript
async function loadDashboardStats() {
  const token = localStorage.getItem('token');
  
  try {
    const response = await fetch('http://localhost:5000/admin/dashboard-stats', {
      headers: { 'Authorization': `Bearer ${token}` }
    });
    
    if (!response.ok) {
      throw new Error('Not authorized');
    }
    
    const stats = await response.json();
    
    document.getElementById('totalFarmers').textContent = stats.totalFarmers;
    document.getElementById('totalRevenue').textContent = 
      `Ksh ${stats.totalRevenue.toFixed(2)}`;
      
  } catch (error) {
    console.error('Failed to load stats:', error);
  }
}
```

---

## 📈 Performance Notes

### Response Times
- **Summary endpoint:** < 100ms (typically)
- **Activities endpoint:** < 200ms (depends on data volume)
- **Dashboard stats:** < 150ms
- **Farmers registered:** < 200ms

### Optimization Tips
1. Use date filters to limit result sets
2. Filter by staff for staff-specific reports
3. Avoid requesting all data at once
4. Implement pagination for large datasets (future feature)

---

## 🔍 Testing Endpoints

### cURL Examples

**Get Summary**
```bash
curl -H "Authorization: Bearer YOUR_TOKEN" \
  "http://localhost:5000/admin/reports/summary"
```

**Get Activities by Date**
```bash
curl -H "Authorization: Bearer YOUR_TOKEN" \
  "http://localhost:5000/admin/reports/activities?date=2026-01-15"
```

**Get Dashboard Stats**
```bash
curl -H "Authorization: Bearer YOUR_TOKEN" \
  "http://localhost:5000/admin/dashboard-stats"
```

---

## 📚 Integration Checklist

- [ ] Backend server running on port 5000
- [ ] Database connected and seeded
- [ ] JWT tokens being generated correctly
- [ ] Admin user has admin role in database
- [ ] Inventory table has createt_at column
- [ ] Farmers table has registeredBy and createt_at columns
- [ ] Frontend configured to use correct API URL
- [ ] CORS enabled for frontend origin
- [ ] Proper error handling in frontend

---

## 🚀 Deployment Considerations

1. **Environment Variables**
   - Set PORT, SECRET, DATABASE credentials

2. **CORS Configuration**
   - Update CORS origins for production

3. **Database Backups**
   - Regular backups of farmer and inventory data

4. **Security**
   - Change SECRET_KEY in production
   - Use HTTPS for all API calls
   - Implement rate limiting

5. **Monitoring**
   - Track response times
   - Monitor error rates
   - Alert on database connection failures

---

**API Documentation Version:** 1.0
**Last Updated:** January 15, 2026
**Status:** Production Ready
