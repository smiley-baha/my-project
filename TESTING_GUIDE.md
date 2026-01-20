## 🧪 Testing Guide - Admin Permissions & Farmers List

### Issue #1: Admin Permissions Not Working

**What was fixed:**
- Added better error logging for API calls
- Verified role is stored in localStorage after login
- Permissions are checked on dashboard load

**How to test:**
1. Open browser DevTools (F12) → Console tab
2. Login with **admin** credentials:
   - Username: `admin`
   - Password: `1234`
3. Check console for messages like:
   - `[DEBUG] Logged in as: admin, Detected Role: admin`
   - Look for permission-related messages
4. Verify in Admin Dashboard:
   - ✅ "Staff Management" menu appears (admin-only)
   - ✅ "Payments" menu appears (admin-only)
   - ✅ "Add Fruit" button is visible and enabled
   - ✅ Edit price buttons on fruits table are visible
   - ✅ Welcome message says "Administrator"

**For Staff user:**
1. Login with staff credentials:
   - Username: `staff` (or create one via admin)
   - Password: `1234` (or set during creation)
2. Verify in Admin Dashboard:
   - ✅ "Staff Management" menu is HIDDEN
   - ✅ "Payments" menu is HIDDEN
   - ✅ "Add Fruit" button is HIDDEN
   - ✅ Edit price buttons are HIDDEN
   - ✅ Welcome message says "Staff Member"
   - ✅ Can still see inventory, reports, farmers list, register farmers

---

### Issue #2: Farmers List Not Auto-Refreshing on Registration

**What was fixed:**
- Added explicit refresh call after successful registration
- Added better error logging
- Auto-switch to Farmers List view after registration
- List refreshes every 3 seconds when viewing that section

**How to test:**
1. Login as Admin or Staff
2. Go to "Register New" section
3. Fill in farmer details:
   - Name: Test Farmer
   - Email: test@example.com
   - Phone: 07XXXXXXXX
   - Account: (optional)
   - Password: test123
4. Click "Register Farmer"
5. **Expected behavior:**
   - ✅ Success message appears with registration number (REG0XXX)
   - ✅ After 1.5 seconds, automatically switches to "Farmers List"
   - ✅ New farmer appears at the top/bottom of the list
   - ✅ List continues to refresh every 3 seconds (show latest data)
6. Check browser console (F12) for logs:
   - `✅ Registration successful, refreshing farmers list...`
   - `📋 Farmers list refreshed`
   - `✅ Loaded [number] farmers`

---

### 📊 View All Data Page

A new page has been created to display all farmers and fruits together:

**URL:** `http://localhost:5000/well/FRONTEND/view-data.html`

**Features:**
- ✅ Shows all registered farmers with search
- ✅ Shows all available fruits with search
- ✅ Live search/filter functionality
- ✅ Displays fruit prices in KES
- ✅ Shows farmer contact details

---

### 🔍 Troubleshooting

**If permissions still not showing:**
1. Clear browser cache (Ctrl+Shift+Delete)
2. Close all tabs to the dashboard
3. Login again fresh
4. Check DevTools Console for errors

**If farmers list doesn't auto-refresh:**
1. Check browser Console (F12) for errors
2. Verify you're logged in (token exists)
3. Try manually clicking "Farmers List" after registration
4. Check backend is running (should see green checkmark messages)

**If you get "Access denied" errors:**
1. Make sure you're using the correct role for login
2. Admin has full access to everything
3. Staff can do everything EXCEPT add fruits, edit prices, and process payments
4. Check the [server.js](../well/backend/server.js) permissions logic

---

### 📝 Quick Credentials

| Role | Username | Password |
|------|----------|----------|
| Admin | admin | 1234 |
| Staff | (create via Admin panel) | (set during creation) |
| Farmer | (register via registration page) | (set during registration) |

---

### ✅ All Tests Passed Checklist

- [ ] Admin can see Staff Management menu
- [ ] Admin can see Payments menu  
- [ ] Admin can add fruits
- [ ] Admin can edit fruit prices
- [ ] Staff cannot see Staff Management menu
- [ ] Staff cannot see Payments menu
- [ ] Staff cannot add/edit fruits
- [ ] Staff can register farmers
- [ ] Staff can view inventory
- [ ] Staff can view reports
- [ ] New farmers appear in list after registration
- [ ] Farmers list auto-refreshes every 3 seconds
- [ ] Console shows success messages
- [ ] View All Data page loads correctly
- [ ] Search functionality works on both tables
