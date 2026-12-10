# 🌱 FoodShare

**Real-time Food Donation & Marketplace Platform**

FoodShare connects restaurants, bakeries, grocery stores and home cooks who have surplus food with people and NGOs who need it. Donors can give food away for free or sell it at a discount, and buyers can browse, order and chat with donors in real time — helping reduce food waste and fight hunger in local communities.

🔗 **Live Demo:** [food-share-jade-ten.vercel.app](https://food-share-jade-ten.vercel.app/)

---

## ✨ Features

- 🔐 **Authentication** – Secure sign-up and login with JWT and hashed passwords (bcrypt)
- 👥 **Role-based accounts** – Donor, Buyer, NGO and Admin roles
- 🍱 **Food listings** – Create listings as a *donation* or a *sale*, with up to 5 photos, category, quantity, pickup details and dietary tags (vegetarian, vegan, halal, gluten-free, etc.)
- 🔎 **Browse & filter** – Live feed of available food, filterable by category
- 📦 **Order management** – Request food and track each order through *pending → accepted → picked up → completed*
- 💬 **Real-time chat** – Instant messaging between donors and receivers with typing indicators and online status (Socket.IO)
- 🔔 **Live notifications** – Get notified instantly about new orders, status changes and messages
- ⭐ **Ratings & reviews** – Review users after a completed exchange to build trust
- 📊 **Dashboard** – Manage your listings and orders and view your personal stats
- 🌍 **Impact tracker** – Platform-wide stats for meals saved, active donors and CO₂ saved

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18, Vite, React Router, Socket.IO Client |
| **Backend** | Node.js, Express.js, Socket.IO |
| **Database** | MongoDB Atlas with Mongoose |
| **Auth** | JSON Web Tokens (JWT), bcryptjs |
| **File Uploads** | Multer |
| **Deployment** | Vercel (frontend), Render (backend), MongoDB Atlas (database) |

---

## 📁 Project Structure

```
FoodShare/
├── client/                 # React frontend (Vite)
│   ├── src/
│   │   ├── components/     # Navbar and shared UI
│   │   ├── context/        # Auth & Socket context providers
│   │   ├── hooks/          # useApi – API request helper
│   │   ├── pages/          # Landing, Feed, Dashboard, Chat, Profile, ...
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── vercel.json         # SPA routing for Vercel
│   └── package.json
│
└── server/                 # Express backend
    ├── config/             # MongoDB connection
    ├── controllers/        # Route logic
    ├── middleware/         # JWT auth & file upload
    ├── models/             # User, FoodListing, Order, Chat, Review, Notification
    ├── routes/             # API routes
    ├── socket/             # Real-time chat & notification handlers
    ├── seeds/              # Demo data
    ├── server.js
    └── package.json
```

---

## 🚀 Getting Started (Run Locally)

### Prerequisites
- [Node.js](https://nodejs.org/) v18 or higher
- A MongoDB database (free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster or a local MongoDB)

### 1. Clone the repository
```bash
git clone https://github.com/Vanshikaaa28/FoodShare.git
cd FoodShare
```

### 2. Set up the backend
```bash
cd server
npm install
```

Create a `.env` file inside `server/`:
```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
PORT=5000
CLIENT_URL=http://localhost:5173
```

Start the server:
```bash
npm run dev
```
The API runs at `http://localhost:5000`.

> 💡 If MongoDB isn't reachable, the server automatically starts a temporary in-memory database with demo data, so you can still try the app (data is lost on restart).

To load demo data into your database:
```bash
npm run seed
```

### 3. Set up the frontend
Open a new terminal:
```bash
cd client
npm install
```

Create a `.env` file inside `client/`:
```env
VITE_SERVER_URL=http://localhost:5000
```

Start the app:
```bash
npm run dev
```
Open `http://localhost:5173` in your browser.

---

## 🔑 Demo Accounts

After seeding the database, you can log in with any of these accounts (password: `password123`):

| Role | Email |
|---|---|
| Donor | sarah@foodshare.com |
| Donor | freshbites@foodshare.com |
| Buyer | mike@foodshare.com |
| NGO | hope@foodshare.com |
| Admin | admin@foodshare.com |

---

## 📡 API Overview

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Log in and receive a JWT |
| GET | `/api/auth/me` | Get the logged-in user |
| PUT | `/api/auth/profile` | Update profile |
| GET | `/api/listings` | Get all listings |
| GET | `/api/listings/:id` | Get a single listing |
| POST | `/api/listings` | Create a listing (with images) |
| PUT | `/api/listings/:id` | Update a listing |
| DELETE | `/api/listings/:id` | Delete a listing |
| POST | `/api/orders` | Place an order |
| GET | `/api/orders/my` | Get my orders |
| PUT | `/api/orders/:id/status` | Update order status |
| GET | `/api/chat` | Get my conversations |
| POST | `/api/chat` | Start a conversation |
| POST | `/api/reviews` | Leave a review |
| GET | `/api/notifications` | Get notifications |
| GET | `/api/analytics/dashboard` | Personal dashboard stats |
| GET | `/api/analytics/impact` | Platform-wide impact stats |
| GET | `/api/health` | Health check |

Protected routes require the header `Authorization: Bearer <token>`.

---

## ☁️ Deployment

| Part | Platform | Settings |
|---|---|---|
| Frontend | **Vercel** | Root directory: `client` · Env: `VITE_SERVER_URL` |
| Backend | **Render** | Root directory: `server` · Build: `npm install` · Start: `npm start` · Env: `MONGODB_URI`, `JWT_SECRET`, `CLIENT_URL` |
| Database | **MongoDB Atlas** | Free M0 cluster, network access `0.0.0.0/0` |

> ⏳ The backend is hosted on Render's free plan, so it sleeps when idle. The first request after a while may take 30–60 seconds while the server wakes up.

---

## 🔮 Future Improvements

- Interactive map view of nearby listings
- Cloud image storage (e.g. Cloudinary) for permanent uploads
- Email / push notifications
- Pickup scheduling and reminders

---

## 👩‍💻 Author

**Vanshika Jaiswal**
GitHub: [@Vanshikaaa28](https://github.com/Vanshikaaa28)

---

⭐ If you like this project, consider giving it a star!
