# Google OAuth Configuration for Admin Panel

## Setup Instructions

### Step 1: Create Google Cloud Project

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project (Name: "Frera Safaris Admin")
3. Enable "Google+ API" (or "Identity and Access Management API")

### Step 2: Create OAuth 2.0 Credentials

1. Go to "Credentials" in the left sidebar
2. Click "Create Credentials" → "OAuth client ID"
3. Choose "Web application"
4. Add authorized redirect URIs:
   - `http://localhost:8000` (development)
   - `http://localhost:5000` (backend)
   - `https://yourdomain.com` (production)
5. Click "Create" and copy the **Client ID**

### Step 3: Configure in Frontend

Replace `YOUR_GOOGLE_CLIENT_ID` in `admin-login.html` with your actual Client ID:

```html
<script src="https://accounts.google.com/gsi/client" async defer></script>
<script>
    window.googleClientId = 'YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com';
</script>
```

### Step 4: Whitelist Admin Users

Edit `backend/config/admin-users.json` and add authorized admin emails:

```json
{
  "authorizedAdmins": [
    "admin@frerasafaris.com",
    "manager@frerasafaris.com",
    "your-email@gmail.com"
  ]
}
```

### Step 5: Backend Configuration

Update `backend/.env`:

```
GOOGLE_CLIENT_ID=YOUR_CLIENT_ID
GOOGLE_CLIENT_SECRET=YOUR_CLIENT_SECRET
GOOGLE_REDIRECT_URI=http://localhost:5000/api/auth/google/callback
JWT_SECRET=your-secret-key-here
```

---

## How It Works

1. **User clicks "Sign in with Google"**
2. Google authentication window opens
3. User authenticates with Google account
4. Backend verifies token with Google
5. Backend checks if email is in authorized admins list
6. If authorized → JWT token issued → Dashboard access
7. If not authorized → Access denied message

---

## Security Features

✅ Google OAuth 2.0 (industry standard)
✅ JWT token-based sessions
✅ Email whitelist authorization
✅ Token expiration (1 hour default)
✅ No passwords stored locally
✅ Secure backend verification
✅ HTTPS recommended for production

---

## Testing

**Test Authorized User:**
- Use an email from `admin-users.json`
- Should login successfully

**Test Unauthorized User:**
- Use any other Google account
- Should see "Access Denied" message

---

## Next Steps

1. Get Google Client ID from Google Cloud Console
2. Replace placeholder in admin-login.html
3. Add authorized admin emails to admin-users.json
4. Run backend server with environment variables configured
5. Test login flow
