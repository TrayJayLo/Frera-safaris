# Quick Reference - Google OAuth Setup

## 🚀 Quick Start (5 Steps)

### 1️⃣ Get Google Credentials
- Visit: https://console.cloud.google.com/
- Create project → Enable Google+ API → Create OAuth credentials
- Copy: **Client ID** and **Client Secret**

### 2️⃣ Update .env
```bash
GOOGLE_CLIENT_ID=your_client_id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your_secret_here
JWT_SECRET=your_random_secret_here
```

### 3️⃣ Update admin-login.html
Find line ~35 with `YOUR_GOOGLE_CLIENT_ID` and replace with your actual Client ID

### 4️⃣ Install & Start
```bash
cd backend
npm install
npm start
```

### 5️⃣ Add Admin Users
Edit `backend/config/admin-users.json`:
```json
{
  "authorizedAdmins": [
    "your-email@gmail.com",
    "admin@frerasafaris.com"
  ]
}
```

## 🔗 Key Files

| File | Purpose |
|------|---------|
| `admin-login.html` | Google OAuth login page |
| `admin.html` | Admin dashboard (JWT validated) |
| `backend/.env` | Configuration (credentials) |
| `backend/config/admin-users.json` | Authorized admins list |
| `backend/server.js` | OAuth API endpoints |
| `IMPLEMENTATION_COMPLETE.md` | Full setup guide |

## 📝 Environment Variables

```env
# Google OAuth
GOOGLE_CLIENT_ID=xxxxx.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your_secret

# JWT
JWT_SECRET=random_string_here

# Database
MONGODB_URI=mongodb://localhost:27017/frera-safaris

# Email
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=app_password_here

# App
APP_URL=http://localhost:8000
PORT=5000
```

## 🔐 How It Works

```
User → Google Sign-In → Backend Verifies → Check admin-users.json
                                              ↓
                                          ✅ Authorized → JWT Token → Admin Dashboard
                                          ❌ Not Authorized → Access Denied
```

## ✅ What's Included

- ✅ Google OAuth 2.0 authentication
- ✅ Email whitelist authorization
- ✅ JWT token session management (1 hour expiry)
- ✅ Magic link fallback authentication
- ✅ Token expiry validation on admin page
- ✅ Automatic redirect for unauthorized users
- ✅ 4 new backend API endpoints

## 🧪 Test It

1. Open: `http://localhost:8000/admin-login.html`
2. Click: "Sign in with Google"
3. Use: Email from `admin-users.json`
4. See: Admin dashboard loads
5. Verify: Token expires after 1 hour

## ⚠️ Common Issues

| Issue | Solution |
|-------|----------|
| "Google button not showing" | Check GOOGLE_CLIENT_ID in admin-login.html |
| "Access denied" | Add email to admin-users.json, restart backend |
| "Token invalid" | Make sure GOOGLE_CLIENT_ID in .env matches |
| "Email not sending" | Use Gmail app password, not regular password |

## 📞 Need Help?

See **IMPLEMENTATION_COMPLETE.md** for detailed troubleshooting and deployment guide.

---

**Your admin panel is now secure!** Only authorized users can access it. 🎉
