# Frera Safaris (U) LTD - Website

Welcome to the Frera Safaris website repository! This is a comprehensive, multi-language adventure and wellness tourism website for Uganda's premier safari and wellness operator.

## 🌍 Website Overview

**Frera Safaris (U) LTD** is a sustainable tourism operator offering:
- Adventure safari tours (Murchison Falls, Queen Elizabeth, Bwindi, Lake Mburo, Jinja)
- Hiking expeditions (Rwenzori Mountains)
- Wellness tourism programs (yoga, spa, nutrition, mindfulness)
- Community-based tourism experiences
- Professional booking system with database integration

## 🌐 Supported Languages

The website is fully translated into 12 languages:
1. English
2. Portuguese (Português)
3. Spanish (Español)
4. Dutch (Nederlands)
5. Swedish (Svenska)
6. Italian (Italiano)
7. German (Deutsch)
8. French (Français)
9. Chinese (中文)
10. Arabic (العربية)
11. Korean (한국어)
12. Japanese (日本語)

Users can switch languages using the language selector in the navigation bar.

## 📁 Project Structure

```
Frera Safaris/
├── index.html              # Homepage
├── tours.html              # Tour packages page
├── about.html              # About us & team members
├── wellness.html           # Wellness tourism programs
├── booking.html            # Booking form page
├── css/
│   ├── style.css           # Main stylesheet
│   └── responsive.css      # Responsive design rules
├── js/
│   ├── script.js           # Main JavaScript functionality
│   └── translations.js     # Multi-language support
├── backend/
│   ├── server.js           # Node.js/Express server
│   ├── package.json        # Backend dependencies
│   └── .env.example        # Environment variables template
├── images/                 # Image assets folder
└── assets/                 # Other assets (videos, etc.)
```

## 🎯 Key Features

### 1. **Multi-Language Support**
- 12 fully translated languages
- Language switcher in navigation
- Saved user language preference

### 2. **Professional Typography**
- All pages use **Product Sans** font family
- Clean, modern, professional appearance
- Excellent readability across all devices

### 3. **Tour Packages**
- **Murchison Falls**: 3-4 days safari with game drives and boat cruises
- **Queen Elizabeth National Park**: 3-4 days with tree-climbing lion safaris
- **Bwindi Impenetrable Forest**: 3-4 days gorilla trekking
- **Lake Mburo**: 2-3 days accessible safari
- **Jinja Adventure**: 2-3 days water activities (rafting, bungee, kayaking)
- **Rwenzori Mountains Hiking**: 5-6 days mountain trekking

### 3. **Tour Details Include**
- Detailed descriptions with engaging writing
- What's included: transport, meals, accommodation, activities
- Customized activities for each location:
  - Game drives, boat cruises, nature walks
  - Gorilla trekking, lion tracking, chimp tracking
  - Water activities, hiking, photography
- Pricing information
- Direct booking functionality

### 4. **Wellness Tourism**
- Yoga & Meditation retreats
- Spa & Relaxation programs
- Nutrition & Detox retreats
- Mindfulness & Nature connection
- Ayurvedic wellness programs
- Adventure & Wellness combo packages
- Community-based wellness programs (expandable)

### 5. **About Page**
- Company story and mission
- Vision and values
- **Team Members Section** (6 member template):
  - Josephine Mukasa - CEO
  - David Kasirye - Head of Safari Guides
  - Angela Namutebi - Director of Operations
  - Dr. Richard Okonkwo - Conservation Officer
  - Sarah Okoth - Marketing Director
  - Moses Luganda - Wellness Director
- Awards and recognition
- Community impact statistics

### 6. **Stakeholder Logos**
- Uganda Tourism Board
- Uganda Wildlife Authority
- TripAdvisor certification
- URSB (Uganda Revenue Authority)
- Association of Uganda Tour Operators

### 7. **Booking System**
- Comprehensive booking form
- Personal information collection
- Tour/package selection
- Date and participant selection
- Special requests and dietary requirements
- Real-time booking summary with pricing
- Form validation
- Backend database storage
- Email confirmations

### 8. **TripAdvisor Ratings**
- Featured traveler reviews
- Star ratings display
- Authentic customer testimonials
- Top-rated operator badge

### 9. **Sustainability Focus**
- Conservation commitment section
- Community support initiatives
- Eco-friendly practices
- Environmental education programs

### 10. **Responsive Design**
- Mobile-first approach
- Fully responsive for all devices
- Desktop, tablet, and mobile optimized
- Touch-friendly navigation

### 11. **Admin Management Interface**
- Complete booking management dashboard
- Newsletter subscriber tracking
- Booking analytics and revenue reports
- Login authentication system
- Settings configuration panel

## 🚀 Getting Started

### Frontend Setup

1. **Clone or download the repository**
   ```bash
   cd "Frera Safaris"
   ```

2. **Open in a web server** (for local testing)
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js (http-server)
   npx http-server
   ```

3. **Open in browser**
   ```
   http://localhost:8000
   ```

### Admin Dashboard Access

1. **Navigate to Admin Login**
   ```
   http://localhost:8000/admin-login.html
   ```

2. **Use Demo Credentials**
   - Username: `admin`
   - Password: `frerasafaris123`
   - **⚠️ Change these in production!**

### Backend Setup (Optional - for booking functionality)

1. **Navigate to backend folder**
   ```bash
   cd backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   ```bash
   # Copy .env.example to .env
   cp .env.example .env
   
   # Edit .env with your settings:
   # - MongoDB connection string
   # - Email credentials
   # - Admin email
   # - Port (default: 5000)
   ```

4. **Install MongoDB** (if not already installed)
   - Download from https://www.mongodb.com/try/download/community
   - Install and start MongoDB service

5. **Start the server**
   ```bash
   npm start          # Production
   npm run dev        # Development with auto-reload
   ```

6. **Update booking form in booking.html**
   Change the fetch URL from `/api/bookings` to your server URL:
   ```javascript
   fetch('http://localhost:5000/api/bookings', {
   ```

## 📋 Tour Packages Details

### Murchison Falls (3-4 Days) - $1,299/person
**Includes:**
- 4x4 safari vehicle with open roof
- All meals and refreshments
- Mid-range lodge accommodation
- National park entry fees and guides

**Activities:**
- Early morning & afternoon game drives
- Nile river boat cruise below the falls
- Nature walks
- Photography sessions
- Witness dramatic waterfall cascade
- 450+ bird species viewing
- Wildlife: lions, elephants, buffalo, giraffes

### Queen Elizabeth National Park (3-4 Days) - $1,199/person
**Includes:**
- 4x4 safari vehicle
- Full board meals
- Mid-range/luxury lodge options
- All park permits and guide services

**Activities:**
- Game drives in Kasenyi Plains
- Ishasha sector (tree-climbing lions)
- Kazinga Channel boat cruise
- Crater lake walks
- 95+ mammal species
- 600+ bird species

### Bwindi Impenetrable Forest (3-4 Days) - $1,599/person
**Includes:**
- 4x4 vehicle transfers
- Porter services for trekking
- Eco-lodge accommodation
- Gorilla trekking permit ($700)
- Expert guide services

**Activities:**
- Gorilla trekking
- Nature walks
- Forest exploration
- Wildlife photography
- Face-to-face mountain gorilla encounters
- 50% of world's mountain gorillas

### Lake Mburo National Park (2-3 Days) - $799/person
**Includes:**
- 4x4 safari vehicle
- Breakfast, lunch, dinner
- Comfortable lodge with views
- Park entry and guide fees

**Activities:**
- Morning & evening game drives
- Lake Mburo scenic cruise
- Walking safaris
- Optional fishing experience
- Zebras, impalas, buffalo, hippos
- 350+ bird species

### Jinja Adventure (2-3 Days) - $899/person
**Includes:**
- Kampala to Jinja transfer
- Activity transportation and equipment
- Riverside lodge accommodation
- All meals and refreshments

**Activities:**
- White-water rafting on Nile rapids
- Bungee jumping from Jinja Bridge
- Kayaking and canoeing
- Zipline over Nile gorge
- Professional guides and safety equipment

### Rwenzori Mountains Hiking (5-6 Days) - $1,799/person
**Includes:**
- Vehicle transfers
- Porter and guide services
- Mountain huts and camping equipment
- High-altitude meals and hot beverages
- Permit and equipment rental

**Activities:**
- Multi-day mountain trek
- Margherita Peak summit attempt (5,109m)
- Alpine ecosystem exploration
- Glacial lakes viewing
- Mountain photography
- Diverse flora and fauna observation

## 🏨 Wellness Programs

### Yoga & Meditation Retreat (5-7 Days) - $1,299/person
- Daily yoga classes
- Guided meditation
- Breathwork training
- Nature walks
- Wellness consultations

### Spa & Relaxation Retreat (3-5 Days) - $899/person
- Traditional massages
- Herbal remedies
- Hot springs experience
- Sauna and steam baths
- Holistic wellness

### Nutrition & Detox Retreat (5-7 Days) - $1,099/person
- Personalized nutrition assessment
- Organic juice cleanses
- Cooking classes
- Nutritionist consultations
- Wellness workshops

### Mindfulness & Nature Connection (4-6 Days) - $899/person
- Forest bathing (Shinrin-yoku)
- Guided nature walks
- Mindfulness workshops
- Outdoor meditation
- Environmental education

### Ayurvedic Wellness Retreat (5-7 Days) - $1,399/person
- Dosha assessment
- Oil massage treatments
- Herbal remedies
- Dietary guidance
- Pranayama and yoga

### Adventure & Wellness Combo (5-8 Days) - $1,699/person
- Safari or hiking adventures
- Daily yoga and meditation
- Spa treatments
- Wellness meals
- Recovery activities

## 👨‍💼 Admin Dashboard

### Accessing the Admin Interface

1. **Login Page**: Navigate to `/admin-login.html`
2. **Demo Credentials** (for testing):
   - Username: `admin`
   - Password: `frerasafaris123`
   - **Important**: Change these credentials in production!

### Admin Features

The admin dashboard provides complete management of bookings and customer data:

#### 1. **Dashboard Overview**
   - Total bookings count
   - Pending bookings count
   - Confirmed bookings count
   - Completed bookings count
   - Recent bookings table
   - Quick statistics overview

#### 2. **Bookings Management**
   - **View All Bookings**: Table with sortable columns
   - **Search Functionality**: Search by guest name, email, or tour name
   - **Filter Options**:
     - Filter by status (Pending, Confirmed, Completed)
     - Filter by tour type
     - Clear all filters
   - **Actions**:
     - View detailed booking information
     - Update booking status
     - Add internal notes
     - Delete bookings

   **Booking Details Include**:
   - Guest personal information (name, email, phone, country, nationality)
   - Tour selection and dates
   - Number of participants
   - Accommodation type
   - Dietary requirements and special requests
   - Booking status and total price
   - Timestamps

#### 3. **Newsletter Management**
   - **View All Subscribers**: Complete list of email subscribers
   - **Search Subscribers**: Quick search by email address
   - **Export Functionality**: Download subscriber list as CSV file
   - **Remove Subscribers**: Delete subscribers from mailing list

#### 4. **Analytics & Reports**
   - **Financial Metrics**:
     - Total revenue from all bookings
     - Average booking price
     - Total participants across all bookings
     - Newsletter subscriber count
   
   - **Tour Popularity Analysis**:
     - Number of bookings per tour
     - Tour-by-tour breakdown
   
   - **Monthly Statistics**:
     - Booking trends over time
     - Peak booking periods

   - **Report Generation**:
     - Generate comprehensive PDF reports (feature ready)

#### 5. **Settings**
   - **Admin Configuration**:
     - Admin email address
     - Website/company name
     - Company phone number
     - Company address
   - **Email Notification Preferences**:
     - All booking notifications
     - Only pending bookings
     - Disable notifications
   - Settings are saved locally in browser storage

### Admin Interface Navigation

**Sidebar Menu**:
- 📊 Dashboard - Overview and recent activity
- 📅 Bookings - Full booking management
- 📧 Newsletter - Subscriber management
- 📈 Analytics - Reports and statistics
- ⚙️ Settings - Admin preferences

### Security Features

1. **Login Authentication**: Demo credentials with session storage
2. **Session Management**: Automatic session validation on admin.html
3. **Auto-Logout**: Logout button clears session and redirects to login
4. **Protected Dashboard**: Admin page requires active session

### Using the Admin Dashboard

**Step 1: Login**
```
Navigate to: /admin-login.html
Enter credentials:
  Username: admin
  Password: frerasafaris123
Check "Remember me" to save username for next time
```

**Step 2: Dashboard Overview**
- View key metrics and recent bookings
- Monitor booking activity at a glance

**Step 3: Manage Bookings**
- Search or filter bookings as needed
- Click "View" to see full booking details
- Update status from pending → confirmed → completed
- Add internal notes for follow-up
- Delete bookings if needed

**Step 4: Monitor Newsletter**
- Track email subscribers
- Remove unsubscribers
- Export subscriber list for marketing campaigns

**Step 5: Review Analytics**
- Monitor revenue and popular tours
- Track booking trends
- Identify business opportunities

**Step 6: Configure Settings**
- Update company information
- Set email notification preferences
- Save preferences for future sessions

## 💾 Database Schema (MongoDB)

### Booking Schema
```javascript
{
  _id: ObjectId,
  firstName: String,
  lastName: String,
  email: String,
  phone: String,
  country: String,
  nationality: String,
  packageType: String,
  tourOption: String,
  startDate: Date,
  duration: Number,
  participants: Number,
  accommodationType: String,
  dietaryRequirements: String,
  specialActivities: String,
  additionalNotes: String,
  bookingStatus: String, // "pending", "confirmed", "completed"
  totalPrice: Number,
  timestamp: Date
}
```

### Newsletter Schema
```javascript
{
  _id: ObjectId,
  email: String (unique),
  subscribedAt: Date
}
```

## 🔧 Backend API Endpoints

### Bookings
- `POST /api/bookings` - Create new booking
- `GET /api/bookings` - Get all bookings (admin)
- `GET /api/bookings/:id` - Get specific booking
- `PUT /api/bookings/:id` - Update booking status
- `DELETE /api/bookings/:id` - Cancel booking

### Newsletter
- `POST /api/newsletter` - Subscribe to newsletter
- `GET /api/newsletter/stats` - Get subscriber count

### Statistics
- `GET /api/statistics/bookings` - Get booking statistics
- `GET /api/health` - Health check

## 🎨 Customization

### Updating Images
Place your images in the `/images` folder and update paths in HTML files:
```html
<img src="images/image-name.jpg" alt="Description">
```

### Updating Team Members
Edit the team member cards in `about.html` to add/remove team members. Template supports 6 members.

### Modifying Tours
Edit tour details in `tours.html` - each tour is a separate `<article class="tour-package">` section.

### Changing Prices
Update prices in tour sections and in the `tourOptions` object in `booking.html`.

### Updating Contact Information
Update footer contact details in all HTML files:
```html
<p>Email: your-email@frerasafaris.com</p>
<p>Phone: +256 XXX XXX XXX</p>
<p>Address: Your Address, Uganda</p>
```

## 🔐 Security Considerations

1. **Backend Security**
   - Use environment variables for sensitive data
   - Implement rate limiting
   - Add input validation
   - Use HTTPS in production
   - Add helmet middleware for security headers

2. **Database Security**
   - Use strong MongoDB credentials
   - Enable authentication
   - Regular backups
   - Restrict database access

3. **Email Security**
   - Use Gmail app passwords (not regular password)
   - Enable 2FA on email account
   - Consider SendGrid or similar service for production

## 📱 Mobile Optimization

- Mobile-first responsive design
- Touch-friendly navigation and buttons
- Optimized images for mobile
- Fast loading times
- Accessible color contrasts

## ♿ Accessibility Features

- Semantic HTML structure
- ARIA labels for screen readers
- Keyboard navigation support
- Color contrast compliance
- Alt text for all images
- Proper heading hierarchy

## 🚀 Deployment

### Frontend Deployment (Static Site)
- Deploy to Netlify, Vercel, or similar
- Or host on traditional web server
- No build process required

### Backend Deployment
- Deploy Node.js server to Heroku, AWS, or VPS
- Update MongoDB connection string for production
- Configure environment variables
- Set up SSL/HTTPS

## 🤝 Contributing

To add new features or improve the website:
1. Create a backup of current files
2. Make changes to feature branches
3. Test thoroughly on mobile and desktop
4. Verify all languages work correctly
5. Test booking functionality with test data

## 📞 Support & Contact

For support with this website:
- Email: info@frerasafaris.com
- Phone: +256 XXX XXX XXX
- Location: Kampala, Uganda

## 📜 License

This website is proprietary to Frera Safaris (U) LTD. All rights reserved.

## 🎓 Technologies Used

### Frontend
- HTML5
- CSS3 (with Grid and Flexbox)
- Vanilla JavaScript (no frameworks)
- Font Awesome icons
- Responsive design

### Backend (Optional)
- Node.js
- Express.js
- MongoDB
- Mongoose ODM
- Nodemailer

### Tools
- Git for version control
- VS Code for development

## 📝 Notes

- Images in the `/images` folder need to be added by you
- Replace placeholder contact information with actual details
- Configure email settings for booking confirmations
- Test booking functionality thoroughly before going live
- Ensure all payment processing is properly configured

## 🌱 Sustainability

Frera Safaris is committed to:
- Environmental conservation
- Community empowerment
- Sustainable tourism practices
- Wildlife protection
- Cultural respect and preservation

---

**Version:** 1.0.0  
**Last Updated:** February 2026  
**Maintained by:** Frera Safaris Development Team
