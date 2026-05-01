# Admin Interface Architecture

## System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    FRERA SAFARIS WEBSITE                     │
│                   ADMIN MANAGEMENT SYSTEM                    │
└─────────────────────────────────────────────────────────────┘

                            ┌──────────────┐
                            │   Browser    │
                            └──────────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    │                             │
            ┌──────▼────────┐           ┌──────▼────────┐
            │ admin-login   │           │  admin.html   │
            │   (/.html     │           │   (Protected) │
            └───────────────┘           └───────────────┘
                    │                           │
                    │ Authenticates            │ Loads Session
                    │                           │
            ┌───────▼──────────────────────────▼───┐
            │   Local Session Storage              │
            │  (adminSession localStorage)         │
            └───────────────────────────────────────┘
                    │
        ┌───────────┼───────────┬──────────────┐
        │           │           │              │
   ┌────▼────┐ ┌────▼────┐ ┌───▼────┐ ┌─────▼──┐
   │Dashboard │ │Bookings │ │Newsletter Analytics│ Settings
   │          │ │         │ │         │
   └────┬─────┘ └────┬────┘ └───┬────┘ └─────┬──┘
        │            │           │            │
        │  API Calls │           │            │
        │            │           │            │
        └────┬───────┴───────────┴────────────┘
             │
             │ REST API Requests
             │
        ┌────▼──────────────────────────────┐
        │   Backend Node.js / Express.js    │
        │   (server.js - Port 5000)         │
        └────┬──────────────────────────────┘
             │
    ┌────────┼────────────────┐
    │        │                │
┌───▼───┐ ┌──▼────┐ ┌────────▼───┐
│ Auth  │ │Routes │ │ Middleware │
└───────┘ └──────┬┘ └────────────┘
              │
    ┌─────────┴──────────────┐
    │                        │
┌───▼────┐          ┌────────▼────┐
│ Booking │          │ Newsletter  │
│Database │          │ Database    │
└─────────┘          └─────────────┘
    │                    │
┌───▼────────────────────▼────────┐
│    MongoDB (Local or Cloud)     │
│  frera-safaris database          │
└────────────────────────────────┘
```

## Component Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    ADMIN.HTML STRUCTURE                      │
└─────────────────────────────────────────────────────────────┘

┌─────────────────┬──────────────────────────────────────────┐
│                 │                                          │
│  SIDEBAR NAV    │          MAIN CONTENT AREA               │
│                 │                                          │
│  Dashboard  ┌───┤  ┌──────────────────────────────────┐   │
│  Bookings   │   │  │ DASHBOARD SECTION                │   │
│  Newsletter │   │  │ ├─ Statistics Cards              │   │
│  Analytics  │   │  │ ├─ Recent Bookings Table         │   │
│  Settings   │   │  └──────────────────────────────────┘   │
│             │   │                                          │
│             ├───┤  ┌──────────────────────────────────┐   │
│             │   │  │ BOOKINGS SECTION                 │   │
│             │   │  │ ├─ Search & Filter Controls      │   │
│             │   │  │ ├─ Bookings Table                │   │
│             │   │  │ ├─ Pagination                    │   │
│             │   │  │ └─ Action Buttons (View/Delete)  │   │
│             │   │  └──────────────────────────────────┘   │
│             │   │                                          │
│             ├───┤  ┌──────────────────────────────────┐   │
│             │   │  │ NEWSLETTER SECTION               │   │
│             │   │  │ ├─ Subscriber Search             │   │
│             │   │  │ ├─ Subscriber Table              │   │
│             │   │  │ └─ Export CSV Button              │   │
│             │   │  └──────────────────────────────────┘   │
│             │   │                                          │
│             ├───┤  ┌──────────────────────────────────┐   │
│             │   │  │ ANALYTICS SECTION                │   │
│             │   │  │ ├─ Financial Metrics             │   │
│             │   │  │ ├─ Tour Popularity               │   │
│             │   │  │ ├─ Monthly Stats                 │   │
│             │   │  │ └─ Report Generation             │   │
│             │   │  └──────────────────────────────────┘   │
│             │   │                                          │
│             ├───┤  ┌──────────────────────────────────┐   │
│             │   │  │ SETTINGS SECTION                 │   │
│             │   │  │ ├─ Admin Email                   │   │
│             │   │  │ ├─ Company Info                  │   │
│             │   │  │ ├─ Email Preferences             │   │
│             │   │  │ └─ Save Button                   │   │
│             │   │  └──────────────────────────────────┘   │
│             │   │                                          │
└─────────────┴───┴──────────────────────────────────────────┘

MODALS (Overlays):
┌─────────────────────────────────────┐
│   BOOKING DETAILS MODAL             │
│  ┌────────────────────────────────┐ │
│  │ Guest Information              │ │
│  │ Tour Details                   │ │
│  │ Status Selector                │ │
│  │ Internal Notes                 │ │
│  │ [Close]  [Save Changes]        │ │
│  └────────────────────────────────┘ │
└─────────────────────────────────────┘
```

## Data Flow Diagram

```
USER INTERACTIONS
    │
    ├─ Click "Dashboard" ─────────────────┐
    │                                     │
    ├─ Click "View" on booking ──┐       │
    │                            │       │
    ├─ Search for booking ───┐   │       │
    │                        │   │       │
    ├─ Filter by status ─┐   │   │       │
    │                    │   │   │       │
    └─ Filter by tour ───┼───┼───┼──┐    │
                         │   │   │  │    │
                         ▼   ▼   ▼  ▼    ▼
                    ┌──────────────────────────────┐
                    │  JavaScript Event Handlers   │
                    │  ├─ onclick listeners        │
                    │  ├─ form submissions         │
                    │  ├─ API calls                │
                    │  └─ DOM updates              │
                    └────────┬─────────────────────┘
                             │
                    ┌────────▼──────────────┐
                    │  Fetch API Requests   │
                    │  GET /api/bookings    │
                    │  POST /api/bookings   │
                    │  PUT /api/bookings/:id│
                    │  DELETE /api/bookings │
                    │  GET /api/newsletter  │
                    │  DELETE /api/newsletter│
                    └────────┬──────────────┘
                             │
                    ┌────────▼──────────────┐
                    │  Express API Routes   │
                    └────────┬──────────────┘
                             │
                    ┌────────▼──────────────┐
                    │  MongoDB Operations   │
                    │  find(), findById()   │
                    │  save(), updateOne()  │
                    │  deleteOne()          │
                    └────────┬──────────────┘
                             │
                    ┌────────▼──────────────┐
                    │  Database Response    │
                    │  (JSON Data)          │
                    └────────┬──────────────┘
                             │
                    ┌────────▼──────────────┐
                    │  UI Updates           │
                    │  Display/modify tables│
                    │  Show success/errors  │
                    │  Refresh stats        │
                    └───────────────────────┘
```

## Authentication Flow

```
ADMIN LOGIN PAGE (/admin-login.html)
    │
    │ User enters credentials
    │
    ▼
┌─────────────────────────────┐
│ Form Submission Handler     │
│ ├─ Validate fields          │
│ ├─ Check against credentials│
│ └─ Simulate API call (1s)   │
└────────┬────────────────────┘
         │
    ┌────▼────┐
    │ Valid?  │
    └────┬────┘
         │
    ┌────┴────┐
    │          │
  ✓ YES      ✗ NO
    │          │
    ▼          ▼
┌──────────────────────────────┐  ┌──────────────────┐
│ CREATE SESSION               │  │ SHOW ERROR MSG   │
│ ├─ Generate token            │  │ ├─ Invalid creds │
│ ├─ Set timestamp             │  │ ├─ Clear form    │
│ ├─ Store in localStorage     │  │ └─ Clear password│
│ └─ adminSession JSON         │  └──────────────────┘
└────────┬─────────────────────┘
         │
         ▼
    ┌─────────────────┐
    │ REDIRECT TO     │
    │ /admin.html     │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────────────────┐
    │ ADMIN.HTML LOADS            │
    │ ├─ Check localStorage       │
    │ │  for adminSession         │
    │ ├─ If missing → Redirect    │
    │ │  to login                 │
    │ └─ If found → Load dashboard│
    └────────┬────────────────────┘
             │
             ▼
    ┌─────────────────────────────┐
    │ FETCH DATA FROM API         │
    │ ├─ GET /api/bookings        │
    │ ├─ GET /api/newsletter      │
    │ └─ GET /api/statistics      │
    └────────┬────────────────────┘
             │
             ▼
    ┌─────────────────────────────┐
    │ DISPLAY DASHBOARD           │
    │ ├─ Load statistics          │
    │ ├─ Populate tables          │
    │ └─ Ready for interactions   │
    └─────────────────────────────┘
```

## REST API Endpoints

```
┌─────────────────────────────────────────────────────┐
│              API ENDPOINT MAP                       │
└─────────────────────────────────────────────────────┘

BOOKINGS ENDPOINTS:
  POST   /api/bookings              Create new booking
  GET    /api/bookings              Get all bookings (Admin)
  GET    /api/bookings/:id          Get single booking
  PUT    /api/bookings/:id          Update booking status/notes
  DELETE /api/bookings/:id          Delete/cancel booking

NEWSLETTER ENDPOINTS:
  POST   /api/newsletter            Subscribe to newsletter
  GET    /api/newsletter            Get all subscribers (Admin)
  GET    /api/newsletter/stats      Get subscriber count
  DELETE /api/newsletter/:id        Remove subscriber

STATISTICS ENDPOINTS:
  GET    /api/statistics/bookings   Get booking stats
  GET    /api/health                Server health check

┌─────────────────────────────────────┐
│    EXAMPLE API REQUEST              │
└─────────────────────────────────────┘

Request:
  PUT /api/bookings/507f1f77bcf86cd799439011
  Content-Type: application/json

  {
    "bookingStatus": "confirmed",
    "internalNotes": "Customer confirmed payment"
  }

Response:
  {
    "success": true,
    "message": "Booking updated",
    "data": {
      "_id": "507f1f77bcf86cd799439011",
      "firstName": "John",
      "lastName": "Doe",
      "email": "john@example.com",
      "bookingStatus": "confirmed",
      "totalPrice": 1299,
      "startDate": "2026-03-15"
    }
  }
```

## Database Structure

```
┌──────────────────────────────────────────────────┐
│         MongoDB Database: frera-safaris          │
└──────────────────────────────────────────────────┘

COLLECTION: bookings
├─ _id: ObjectId
├─ firstName: String
├─ lastName: String
├─ email: String
├─ phone: String
├─ country: String
├─ nationality: String
├─ packageType: String
├─ tourOption: String
├─ startDate: Date
├─ duration: Number
├─ participants: Number
├─ accommodationType: String
├─ dietaryRequirements: String
├─ specialActivities: String
├─ additionalNotes: String
├─ bookingStatus: String (pending/confirmed/completed)
├─ internalNotes: String (Admin notes)
├─ totalPrice: Number
└─ timestamp: Date

COLLECTION: newsletter
├─ _id: ObjectId
├─ email: String (unique)
└─ subscribedAt: Date
```

## File Dependencies

```
admin.html
├─ Requires: ../js/translations.js
├─ Loads: ../css/style.css (via external link)
├─ Loads: ../css/responsive.css (via external link)
├─ Loads: Font Awesome 6.4.0 (CDN)
└─ Makes API calls to: /api/bookings, /api/newsletter, /api/statistics

admin-login.html
├─ Requires: localStorage (browser API)
├─ Loads: Google Fonts (Product Sans)
├─ Loads: Font Awesome 6.4.0 (CDN)
└─ No external dependencies

backend/server.js
├─ Requires: express, mongoose, cors, nodemailer, dotenv
├─ Connects to: MongoDB
├─ Sends emails: via nodemailer
└─ Serves: Static files from parent directory

css/style.css
├─ Loads: Google Fonts (Product Sans)
├─ Used by: All HTML pages
└─ Defines: Global styles, variables, and animations

js/translations.js
├─ No dependencies
├─ Used by: All HTML pages for i18n
└─ Provides: Language switching functionality
```

---

**Visual Documentation Created**: February 2026  
**For**: Frera Safaris Admin System v2.0
