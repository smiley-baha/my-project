# EMALI System - Quick Feature Guide

## 🖨️ Farmer Dashboard - Print Registration

### How to Use:
1. Go to Farmer Registration page
2. Fill in all required fields (Name, Email, Phone, Password, etc.)
3. Click the green **🖨 Print** button in the top right
4. A new window will open with formatted registration details
5. Use Ctrl+P or click Print to print the document
6. Then click **Register Now** to complete registration

### What Gets Printed:
- EMALI System header and branding
- All registration details entered
- Formatted for professional printing
- Timestamp of when printed

---

## 📊 Admin Dashboard - System Overview

### Admin Users See:
When an admin logs in, the main dashboard shows:
- **Total Farmers**: Count of all registered farmers in the system
- **Total Inventory Items**: Number of inventory records entered
- **Total Volume**: Sum of all quantities in Kg
- **Total Revenue**: Sum of all sales amounts in Ksh

### How It Works:
- Stats automatically load when admin logs in
- Stats refresh when navigating back to dashboard section
- All stats calculated from the database in real-time

---

## 📅 Inventory - Date Tracking

### What's New:
- Inventory Logs table now shows **Date** as the first column
- Every inventory entry displays when it was recorded
- Date format: Day Month Year (e.g., "15 Jan 2026")

### Why It Matters:
- Track when products were recorded
- See inventory history over time
- Better audit trails for management

---

## 📈 Reports - Staff Activities by Date

### Where to Find:
1. Click **Reports** in the sidebar
2. Look for the **"Staff Activities by Date"** table

### What It Shows:
| Column | Shows |
|--------|-------|
| Date | When the activity occurred |
| Staff Member | Username of who recorded it |
| Farmer Reg No | Which farmer the entry is for |
| Fruit | What fruit was recorded |
| Quantity (Kg) | How much was recorded |
| Amount (Ksh) | The value/price |

### How to Filter:
1. Use the filter boxes at the top of Reports page:
   - **Farmer Reg No** - Show only specific farmer's entries
   - **Fruit ID** - Show only specific fruit entries
   - **Staff Username** - Show only entries by specific staff member
   - **Date Range** - Show only entries from specific date
2. Click **Apply Filters** to see results
3. Click **Reset** to clear all filters

---

## 👥 Reports - Farmers Registered Each Day

### Where to Find:
1. Click **Reports** in the sidebar
2. Look for the **"Farmers Registered Each Day"** table

### What It Shows:
| Column | Shows |
|--------|-------|
| Date | When farmer was registered |
| Farmer Reg No | Registration number assigned |
| Farmer Name | Full name of the farmer |
| Email | Email address |
| Phone | Phone number |
| Registered By | Which staff member registered them |

### Use Cases:
- See how many farmers registered on a specific day
- Track which staff member registered specific farmers
- Monitor farmer acquisition trends
- Verify staff performance in farmer registration

---

## 🎯 Staff Dashboard - Personal Performance

### Staff Users See:
When a staff member logs in, the main dashboard shows:
- **Items Recorded**: How many inventory entries they've made
- **Total Volume**: Total Kg they've recorded
- **Total Revenue**: Total value of their recorded sales

### Additional Section:
- **My Performance** page shows detailed statistics
- Check specific farmer payment status
- View personal recording history

---

## 📋 Reports - Sales by Fruit

### Summary Cards at Top:
- **Total Revenue**: All sales combined
- **Total Volume**: All quantities combined
- **Total Farmers**: How many unique farmers supplied

### Sales by Fruit Table:
Shows aggregated data for each fruit type:
- Fruit Name
- Total Quantity (Kg)
- Total Revenue (Ksh)

### Filtering:
All filters work on this table:
- Filter by specific farmer
- Filter by specific fruit
- Filter by staff member
- Filter by date

---

## 🖨️ Printing Reports

### How to Print:
1. Navigate to the section you want to print
2. Scroll to see the **Print Report** button (green button)
3. Click **Print Report**
4. In the print dialog, choose your printer
5. Adjust settings as needed (page orientation, margins, etc.)
6. Click Print

### What Gets Printed:
- All three report tables:
  - Staff Activities by Date
  - Farmers Registered Each Day
  - Sales by Fruit
- Summary cards with totals
- Professional formatting with borders
- Date/time information

---

## 🔐 Access Control

### Admin Can:
✅ View all farmer data
✅ Manage fruit prices
✅ Process payments
✅ Register staff members
✅ View complete system statistics
✅ Access all reports and data

### Staff Can:
✅ Register new farmers
✅ Record inventory
✅ View their own performance stats
✅ Check farmer payment status
✅ View reports (filtered)
✅ Cannot modify prices
✅ Cannot process payments

---

## 📝 Tips & Best Practices

### For Better Data Tracking:
1. **Always record the date** - It's automatic when adding inventory
2. **Use consistent staff usernames** - Makes reporting easier
3. **Record timely entries** - Don't wait to add inventory records
4. **Review reports regularly** - Catch errors early

### For Better Reports:
1. Use **date filters** to focus on specific periods
2. Use **staff filters** to evaluate individual performance
3. Use **farmer filters** to track specific farmers
4. Export/print reports for documentation

### For System Maintenance:
1. Check **Staff Activities** table regularly for audit
2. Review **Farmers Registered** to confirm all data is correct
3. Monitor **Sales by Fruit** to see which products are popular
4. Check admin stats dashboard for system health overview

---

## ❓ Troubleshooting

### Stats Not Showing:
- Refresh the page (F5)
- Log out and log back in
- Check internet connection to backend server

### Print Not Working:
- Check browser print settings
- Try a different printer
- Ensure pop-ups are allowed for the site

### Filters Not Working:
- Clear filters and try again
- Check that filter values are correct
- Refresh page if data seems outdated

### Missing Dates on Inventory:
- Dates should appear automatically
- If missing, it may be old data entered before this update
- New inventory entries will show dates

---

## 🚀 Getting Started

### First Time Setup:
1. **Admin** logs in with admin credentials
2. Check **Dashboard** to see system overview
3. Review **Reports** to understand data
4. Add staff members if needed
5. Set up fruit prices
6. Register farmers as they come

### Daily Workflow:
1. **Staff** logs in
2. Check **Dashboard** for personal stats
3. **Register** new farmers if needed
4. Record **Inventory** for each farmer delivery
5. Check **Reports** for daily summary

### Regular Check-ups:
1. **Admin** reviews **Dashboard** stats weekly
2. Check **Reports** for trends
3. Verify **Staff Activities** for accuracy
4. Print reports for documentation

---

## 📞 Support

For issues or questions:
1. Check that backend server is running: `http://localhost:5000`
2. Check database connection is working
3. Verify user role and permissions
4. Check browser console for error messages (F12)
5. Check server logs for backend errors

---

**Last Updated:** January 15, 2026
**System Version:** Enhanced Edition with Date Tracking & Reporting
**Status:** ✅ Ready for Production Use
