Parking Management System
A full-stack parking management web application built with React + Express + SQLite.

📁 Project Structure
```
parking-management/
├── src/                    # React frontend
│   ├── components/         # Reusable components
│   │   ├── Sidebar.jsx
│   │   ├── LoginModal.jsx
│   │   ├── BookingModal.jsx
│   │   └── Toast.jsx
│   ├── context/
│   │   └── AuthContext.jsx  # Global auth state
│   ├── pages/
│   │   ├── Home.jsx           # Welcome screen
│   │   ├── ParkingSpaces.jsx  # Visual parking grid
│   │   ├── ParkingInfo.jsx    # Admin: All records table
│   │   ├── ParkingInfoUser.jsx # User: Parking stats
│   │   └── AdminPage.jsx      # Admin: User management
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── server/                 # Express backend
│   ├── index.js            # Server entry point
│   ├── db.js               # SQLite database setup
│   └── routes/
│       ├── auth.js         # Login, register, user mgmt
│       └── parking.js      # Slots, booking, records
├── package.json
├── vite.config.js
└── index.html
```
---
🚀 Setup & Run
1. Install dependencies
```bash
npm install
```
2. Start the backend server (Terminal 1)
```bash
npm run server
```
Server runs on http://localhost:3001
3. Start the frontend (Terminal 2)
```bash
npm run dev
```
App runs on http://localhost:5173
---
🔑 Default Login Credentials
Role	Username	Password
Admin	admin	admin123
User	user1	user123
---
✨ Features
For Users (no login required)
Home — Welcome screen
Parking Spaces — Live visual grid of car/bike parking lots (4 lots × 12 car + 10 bike slots)
Click any empty slot OR click "Book Parking Space" to make a booking
CAR / BIKE toggle
Real-time availability stats
Parking Info — Overview of slot availability
For Admin (login required)
Everything above, plus:
Parking Info (Full) — All current parking records with Search, Update, Delete
Manage Users — Create new users, assign roles, delete users
---
🗄️ Database
Uses SQLite (file: `server/parking.db`) — no separate DB server needed
Auto-created on first run
Tables: `users`, `parking_slots`, `parking_records`
Slots: Lot A, B, C, D — each with 12 car slots + 10 bike slots = 48 car + 40 bike total
---
🌐 API Endpoints
Method	Endpoint	Auth	Description
POST	/api/auth/login	—	Login
POST	/api/auth/logout	Token	Logout
POST	/api/auth/register	Admin	Create user
GET	/api/auth/users	Admin	List all users
DELETE	/api/auth/users/:id	Admin	Delete user
GET	/api/parking/slots?type=car	—	Get all slots by type
GET	/api/parking/stats	—	Get availability stats
POST	/api/parking/book	—	Book a parking slot
GET	/api/parking/records	Admin	Get all parking records
PUT	/api/parking/records/:id	Admin	Update record
DELETE	/api/parking/records/:id	Admin	Delete record + free slot
---
