# 🎓 EventPortal — College Event Registration System

A full-stack **MERN** application for managing college events and student registrations. Admins can create and manage events; students can browse, register, and track their registrations in real time.

![Tech Stack](https://img.shields.io/badge/Stack-MERN-6366f1?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## ✨ Features

### 👨‍💼 Admin
- Dashboard with analytics: charts for registrations by category, events by category, 7-day trend
- Create, edit, and delete events
- View all registrations per event with search/filter
- Cancel any student registration

### 🎒 Student
- Browse all events with search and category filter
- View detailed event info with seat availability progress bar
- Register for events (with duplicate-prevention & deadline/seat checks)
- View and cancel own registrations by email
- Edit profile and change password

### 🔐 Auth & Security
- JWT-based authentication (7-day token)
- Bcrypt password hashing
- Role-based route guards (frontend + backend)
- Persistent login via `localStorage`

---

## 🗂️ Project Structure

```
event/
├── server/                  # Node.js + Express backend
│   ├── models/
│   │   ├── User.js
│   │   ├── Event.js
│   │   └── Registration.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── eventController.js
│   │   ├── registrationController.js
│   │   └── analyticsController.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── eventRoutes.js
│   │   ├── registrationRoutes.js
│   │   └── analyticsRoutes.js
│   ├── middleware/
│   │   ├── verifyToken.js
│   │   └── isAdmin.js
│   ├── server.js
│   ├── seed.js
│   └── .env
│
└── client/                  # React + Vite frontend
    ├── src/
    │   ├── api/axios.js
    │   ├── context/AuthContext.jsx
    │   ├── hooks/useEvents.js
    │   ├── components/
    │   │   ├── Navbar.jsx
    │   │   ├── EventCard.jsx
    │   │   ├── SearchBar.jsx
    │   │   ├── CategoryFilter.jsx
    │   │   ├── ProtectedRoute.jsx
    │   │   ├── AdminRoute.jsx
    │   │   ├── SeatBadge.jsx
    │   │   ├── StatsCard.jsx
    │   │   ├── LoadingSpinner.jsx
    │   │   └── ErrorMessage.jsx
    │   └── pages/
    │       ├── LoginPage.jsx
    │       ├── SignupPage.jsx
    │       ├── EventListPage.jsx
    │       ├── EventDetailPage.jsx
    │       ├── RegisterFormPage.jsx
    │       ├── MyRegistrationsPage.jsx
    │       ├── ProfilePage.jsx
    │       ├── AdminDashboard.jsx
    │       ├── AdminEventsPage.jsx
    │       ├── AdminEventFormPage.jsx
    │       └── AdminRegistrationsPage.jsx
    ├── index.html
    ├── tailwind.config.js
    ├── vite.config.js
    └── .env
```

---

## 🚀 Quick Start

### Prerequisites
- **Node.js** v18+ — [nodejs.org](https://nodejs.org)
- **MongoDB** running locally OR a [MongoDB Atlas](https://cloud.mongodb.com) URI
- **npm** or **yarn**

---

### 1️⃣ Clone the Repository

```bash
git clone <your-repo-url>
cd event
```

---

### 2️⃣ Backend Setup

```bash
cd server
npm install
```

The `.env` file is pre-configured for local MongoDB. To customise, edit `server/.env`:

```env
MONGO_URI=mongodb://localhost:27017/event-portal
JWT_SECRET=event_portal_jwt_secret_2024
PORT=5000
```

> **MongoDB Atlas:** Replace `MONGO_URI` with your Atlas connection string.

**Start the server:**
```bash
node server.js
# or for auto-reload during development:
npx nodemon server.js
```

Server runs at → `http://localhost:5000`

---

### 3️⃣ Seed the Database (Recommended)

```bash
cd server
node seed.js
```

This inserts:
- ✅ 1 Admin user
- ✅ 1 Student user
- ✅ 5 Sample events (Technical, Cultural, Sports, Workshop)
- ✅ 1 Sample registration

**Login Credentials after seeding:**

| Role    | Email                  | Password    |
|---------|------------------------|-------------|
| Admin   | admin@college.edu      | admin123    |
| Student | priya@college.edu      | student123  |

---

### 4️⃣ Frontend Setup

```bash
cd client
npm install
npm run dev
```

Frontend runs at → `http://localhost:5173`

---

## 🌐 API Reference

### Base URL: `http://localhost:5000`

---

### 🔐 Auth Routes

| Method | Endpoint              | Access  | Description                      |
|--------|-----------------------|---------|----------------------------------|
| POST   | `/api/auth/signup`    | Public  | Register new user (returns JWT)  |
| POST   | `/api/auth/login`     | Public  | Login (returns JWT)              |
| GET    | `/api/auth/me`        | Private | Get current user profile         |
| PUT    | `/api/auth/profile`   | Private | Update name, email, or password  |

**Signup Body:**
```json
{
  "name": "Priya Sharma",
  "email": "priya@college.edu",
  "password": "secret123",
  "role": "student"
}
```

**Login Body:**
```json
{
  "email": "priya@college.edu",
  "password": "secret123"
}
```

---

### 🎉 Event Routes

| Method | Endpoint           | Access         | Description                           |
|--------|--------------------|----------------|---------------------------------------|
| GET    | `/api/events`      | Public         | List events (`?category=` `?search=`) |
| GET    | `/api/events/:id`  | Public         | Get event by ID (includes `seatsLeft`)|
| POST   | `/api/events`      | Admin (JWT)    | Create new event                      |
| PUT    | `/api/events/:id`  | Admin (JWT)    | Update event                          |
| DELETE | `/api/events/:id`  | Admin (JWT)    | Delete event                          |

**Create/Update Event Body:**
```json
{
  "title": "HackFest 2024",
  "description": "24-hour hackathon...",
  "category": "Technical",
  "date": "2024-12-15",
  "time": "9:00 AM",
  "venue": "Main Auditorium",
  "organiser": "CSE Department",
  "totalSeats": 200,
  "deadline": "2024-12-13"
}
```

---

### 📋 Registration Routes

| Method | Endpoint                       | Access         | Description                              |
|--------|--------------------------------|----------------|------------------------------------------|
| POST   | `/api/registrations`           | Public         | Register student for event               |
| GET    | `/api/registrations`           | Admin (JWT)    | All registrations (`?eventId=`)          |
| GET    | `/api/registrations/student`   | Public         | Student's registrations (`?email=`)      |
| GET    | `/api/registrations/:id`       | Admin (JWT)    | Single registration by ID                |
| DELETE | `/api/registrations/:id`       | Public         | Cancel registration (decrements count)   |

**Register Body:**
```json
{
  "eventId": "64abc123...",
  "studentName": "Priya Sharma",
  "rollNumber": "CS2021001",
  "email": "priya@college.edu",
  "phone": "9876543210",
  "department": "Computer Science"
}
```

---

### 📊 Analytics Routes

| Method | Endpoint                   | Access      | Description                       |
|--------|----------------------------|-------------|-----------------------------------|
| GET    | `/api/analytics/summary`   | Admin (JWT) | Dashboard stats + chart data      |

**Response includes:**
- `totalEvents`, `totalRegistrations`, `openEvents`, `avgFillRate`
- `mostPopular` — event with most registrations
- `registrationsByCategory` — for bar chart
- `eventsByCategory` — for pie chart
- `registrationsOverTime` — last 7 days, for line chart

---

## 🎨 Design System

### Category Colors
| Category   | Color  | Badge Class         |
|------------|--------|---------------------|
| Technical  | Blue   | `badge-technical`   |
| Cultural   | Pink   | `badge-cultural`    |
| Sports     | Green  | `badge-sports`      |
| Workshop   | Amber  | `badge-workshop`    |

### Seat Availability Badge
| Threshold  | Color   | Behavior              |
|------------|---------|-----------------------|
| > 50%      | 🟢 Green  | Normal                |
| 10–50%     | 🟡 Amber  | Warning               |
| < 10%      | 🔴 Red    | Pulse animation       |
| 0          | ❌ Red    | "Full" — static       |

---

## 🔧 Business Logic

1. **Registration Guard**: Checks seats & deadline before allowing registration
2. **Duplicate Prevention**: Compound unique index on `(eventId, rollNumber)`
3. **Atomic Seat Updates**: Uses MongoDB `$inc` operator — no race conditions
4. **Virtual `seatsLeft`**: Computed on the model, always included in API responses
5. **Role-based Access**: `verifyToken` → `isAdmin` middleware chain on admin routes

---

## 📦 Tech Stack Details

| Layer     | Technology                                      |
|-----------|-------------------------------------------------|
| Frontend  | React 18, Vite, React Router v6, Tailwind CSS  |
| Charts    | Recharts (Bar, Line, Pie)                       |
| HTTP      | Axios with interceptors                         |
| Toasts    | react-hot-toast                                 |
| Dates     | date-fns                                        |
| Backend   | Node.js, Express.js                             |
| Database  | MongoDB, Mongoose                               |
| Auth      | JWT (jsonwebtoken), bcryptjs                    |
| Validation| express-validator (backend), inline (frontend)  |

---

## 🧪 Development Tips

- **Hot-reload server:** `cd server && npx nodemon server.js`
- **Re-seed database:** `cd server && node seed.js` (clears + re-inserts data)
- **Dark mode:** Toggle via the 🌙/☀️ button in the navbar (saved to localStorage)
- **Admin Panel:** Login as admin and visit `/admin/dashboard`

---

## 📝 License

MIT — Free to use for educational and personal projects.
