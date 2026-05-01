# Admin Dashboard - Quick Start Guide

## 🚀 Getting Started (5 Minutes)

### Step 1: Open Admin Login
Navigate to your website and go to the admin login page:
```
http://yourwebsite.com/admin-login.html
```

### Step 2: Enter Credentials
**Demo Credentials** (Change in production!):
- **Username**: `admin`
- **Password**: `frerasafaris123`

### Step 3: Access Dashboard
Click "Sign In" to enter the admin dashboard

## 📊 Dashboard Sections

### 1️⃣ Dashboard Overview
Your first view when logging in:
- **Total Bookings** - All bookings received
- **Pending** - Awaiting confirmation
- **Confirmed** - Customer confirmed
- **Completed** - Tour completed
- **Recent Bookings** - Last 5 bookings

**What to do**: Monitor real-time booking activity

### 2️⃣ Manage Bookings
Click on "Bookings" in the sidebar to access full management:

**Search & Filter**:
- Type guest name, email, or tour name to search
- Click "All Status" dropdown to filter by status
- Click "All Tours" dropdown to filter by tour type
- Click "Clear Filters" to reset

**View Booking Details**:
- Click "View" button on any booking
- See all customer information
- Change booking status (Pending → Confirmed → Completed)
- Add internal notes for your team
- Click "Save Changes" to update

**Delete Bookings**:
- Click "Delete" to remove a booking
- Confirm the deletion

### 3️⃣ Newsletter Management
Click on "Newsletter" in the sidebar:

**View Subscribers**:
- See all email subscribers
- Search by email address
- Remove individual subscribers

**Export List**:
- Click "Export CSV" to download subscriber list
- Use for email campaigns or analysis

### 4️⃣ Analytics & Reports
Click on "Analytics" in the sidebar to view:

**Financial Overview**:
- **Total Revenue** - Sum of all booking prices
- **Avg Booking Price** - Average price per booking
- **Total Participants** - Sum of all participants
- **Newsletter Subscribers** - Total email subscribers

**Tour Popularity**:
- Which tours are most booked
- Number of bookings per tour
- Identify popular vs. slow tours

**Monthly Statistics**:
- Booking trends over time
- Peak seasons

**Generate Report**:
- Click "Generate Full Report" button
- (Feature ready for implementation)

### 5️⃣ Settings
Click on "Settings" in the sidebar to configure:

**Company Information**:
- Admin email address
- Website/company name
- Company phone number
- Company address

**Email Notifications**:
- Receive all booking notifications
- Receive only pending bookings
- Disable notifications

**Save Settings**:
- Click "Save Settings" button
- Settings are stored locally

## 🎯 Common Tasks

### Task: Check New Bookings
1. Go to Dashboard
2. View "Recent Bookings" table
3. Click "Bookings" for full list
4. See all pending bookings

### Task: Confirm a Booking
1. Go to Bookings
2. Find the booking
3. Click "View"
4. Change status to "Confirmed"
5. Add any notes
6. Click "Save Changes"

### Task: Track Revenue
1. Go to Analytics
2. See "Total Revenue" card
3. See "Avg Booking Price"
4. See "Total Participants"

### Task: Manage Email List
1. Go to Newsletter
2. Search subscribers if needed
3. Remove unsubscribed emails
4. Click "Export CSV" for your records

### Task: Check Tour Popularity
1. Go to Analytics
2. Scroll to "Tour Popularity"
3. See bookings by tour
4. Use to identify popular tours

## 📱 Mobile Access

The admin dashboard works on tablets and phones:
- Use the hamburger menu (≡) on small screens
- All features are fully responsive
- Tap to interact with tables and forms

## 🔒 Security Tips

1. **Change Demo Credentials**: Never leave default credentials
2. **Use Strong Passwords**: Make it difficult to guess
3. **Logout When Done**: Click "Logout" when finished
4. **Don't Share Credentials**: Keep login info private
5. **Regular Backups**: Backup your booking database regularly

## ⚙️ Changing Login Credentials

**For Development/Testing**:
1. Open `admin-login.html` in code editor
2. Find the `VALID_CREDENTIALS` object
3. Change username and password
4. Save the file

**For Production**:
1. Implement backend authentication (recommended)
2. Use secure password storage
3. Add JWT tokens or similar
4. Implement session timeout
5. Add two-factor authentication

## 🆘 Troubleshooting

### Problem: "Error loading bookings"
**Solution**: 
- Make sure backend server is running
- Check MongoDB connection
- Verify API endpoints are working

### Problem: Bookings not updating
**Solution**:
- Refresh the page
- Check browser console for errors
- Verify backend server is running

### Problem: Can't login
**Solution**:
- Check username and password are correct
- Clear browser cookies/cache
- Try incognito/private browsing mode

### Problem: Missing customer data
**Solution**:
- Verify booking form is working
- Check backend is receiving data
- Verify MongoDB database is storing data

## 📞 Support

For technical issues or feature requests:
- Email: admin@frerasafaris.com
- Check backend logs for errors
- Verify API endpoints with Postman or similar tool

## 📚 Additional Resources

- **Main Website**: `/index.html`
- **Booking Form**: `/booking.html`
- **Backend API**: See `backend/server.js` for endpoints
- **Database Schema**: See `README.md` for MongoDB schema

---

**Remember**: Always logout when you're done using the admin dashboard!

**Last Updated**: February 2026
