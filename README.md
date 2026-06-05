# TrackBuddy 📦

A full-stack shipment tracking web application with role-based access for **Customers**, **Staff**, **Couriers**, and **Admins**.

> Built as a team project. I was responsible for the **frontend** (React), while my teammate handled the **backend** (Node.js, Express, MySQL).

---

## Features

### Customer
- Register, log in, and manage profile
- View and track shipments by tracking number
- Shipment timeline / status updates
- Notifications for shipment events
- Saved delivery locations

### Staff
- Create new shipments
- View and manage assigned shipments
- Update shipment tracking status

### Courier
- View assigned deliveries
- Confirm delivery with status update

### Admin
- View all shipments and staff
- Manage staff accounts
- Generate reports

---

## Tech Stack

**Frontend**
- React 18 + Vite
- React Router v6
- Axios
- Bootstrap 5
- Font Awesome / React Icons

**Backend**
- Node.js + Express
- MySQL (via mysql2)
- JWT Authentication
- Password hashing (bcryptjs)
- Input validation (Joi)

---

## Project Structure

```
TrackBuddy/
├── frontend/
│   └── src/
│       ├── LoginSignup/        # Auth pages (User & Staff)
│       ├── Main/
│       │   ├── User/           # Customer views
│       │   ├── Staff/          # Staff views
│       │   ├── Courier/        # Courier views
│       │   └── Admin/          # Admin views
│       └── App.jsx
├── server/
│   ├── controllers/            # Business logic
│   ├── models/                 # Database queries
│   ├── routes/                 # API endpoints
│   ├── middleware/             # Auth middleware
│   ├── config/                 # DB connection
│   └── app.js
└── trackbuddy.sql              # Database schema
```

---

## API Overview

| Role | Base Route |
|---|---|
| Customer | `/api/customer/` |
| Staff | `/api/staff/` |
| Courier | `/api/courier/` |
| Admin | `/api/admin/` |
| Shared (auth/profile) | `/api/shared/` |