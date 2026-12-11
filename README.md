# ReWear — Second-Hand Branded Fashion Marketplace

> Shop Branded. Sell Smart. Full-stack MERN app with Razorpay payments, Socket.io chat, Cloudinary image hosting, and admin verification flow.

---

## 🚀 Quick Start

### 1. Clone & Install

```bash
# Install server dependencies
cd server
npm install

# Install client dependencies
cd ../client
npm install
```

### 2. Configure Environment Variables

**Server** — copy `.env.example` to `.env` and fill in:
```bash
cp server/.env.example server/.env
```

```env
PORT=5000
NODE_ENV=development
CLIENT_URL=http://localhost:5173

MONGO_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/rewear

JWT_SECRET=change_this_to_a_long_random_string
JWT_EXPIRE=7d

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxx
RAZORPAY_KEY_SECRET=your_razorpay_secret
```

**Client** — copy `.env.example` to `.env`:
```bash
cp client/.env.example client/.env
```

```env
VITE_API_URL=http://localhost:5000/api
VITE_RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxx
VITE_SOCKET_URL=http://localhost:5000
```

### 3. Seed Admin User

Connect to MongoDB Atlas and run this in the shell:

```javascript
use rewear

const bcrypt = require('bcryptjs')
const hash = await bcrypt.hash('admin123', 10)

db.users.insertOne({
  name: 'Admin',
  email: 'admin@rewear.com',
  password: hash,
  role: 'admin',
  isBlocked: false,
  sellerStats: { totalSold: 0, totalEarned: 0, rating: 0, totalRatings: 0 },
  createdAt: new Date()
})
```

Or use a seed script:
```bash
cd server && node -e "
require('dotenv').config();
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');
const User = require('./models/User');

mongoose.connect(process.env.MONGO_URI).then(async () => {
  const hash = await bcrypt.hash('admin123', 10);
  await User.create({
    name: 'Admin', email: 'admin@rewear.com',
    password: hash, role: 'admin'
  });
  console.log('Admin created: admin@rewear.com / admin123');
  process.exit(0);
});
"
```

### 4. Run Development Servers

```bash
# Terminal 1 — Backend
cd server
npm run dev
# → http://localhost:5000

# Terminal 2 — Frontend
cd client
npm run dev
# → http://localhost:5173
```

---

## 📁 Project Structure

```
rewear/
├── server/               # Express + Socket.io backend
│   ├── config/           # DB, Cloudinary, Razorpay configs
│   ├── controllers/      # Business logic (11 controllers)
│   ├── middleware/        # Auth, Admin, Upload, ErrorHandler
│   ├── models/           # 9 Mongoose schemas
│   ├── routes/           # All API routes
│   ├── services/         # Cloudinary, Notification helpers
│   ├── socket/           # Socket.io chat handler
│   ├── utils/            # apiResponse, generateToken
│   └── server.js         # Entry point
│
└── client/               # React (Vite) frontend
    └── src/
        ├── components/   # Reusable UI components
        ├── context/      # Auth, Cart, Wishlist, Chat, Notifications, Theme
        ├── pages/        # All page components (20+ pages)
        ├── services/     # Axios API wrappers
        ├── utils/        # Helpers, formatters
        ├── App.jsx        # Full route tree (lazy-loaded)
        └── index.css      # CSS variables + component layer
```

---

## 🔑 Key Features

| Feature | Details |
|---------|---------|
| **Auth** | JWT + bcrypt, blocked-user check on every request |
| **Products** | Seller lists → Admin verifies → Goes live |
| **Payments** | Razorpay with HMAC signature verification, race condition handling |
| **Chat** | Socket.io real-time with JWT auth, typing indicators, read receipts |
| **Notifications** | DB-persisted + real-time socket push + 30s polling fallback |
| **Cart** | Auto-removes sold items from all carts on purchase |
| **Theme** | Dark default + light mode, CSS variables, 300ms transition |
| **Images** | Cloudinary with auto-resize (800×800 product, 200×200 avatar) |
| **Admin** | Full product approval/rejection, user block/unblock, order monitoring |

---

## 🌐 API Endpoints

| Prefix | Description |
|--------|-------------|
| `POST /api/auth/register` | Register new user |
| `POST /api/auth/login` | Login, returns JWT |
| `GET /api/auth/me` | Get current user |
| `GET /api/products` | Browse with filters |
| `GET /api/products/search?q=` | Full-text search |
| `POST /api/products` | Seller creates listing |
| `POST /api/payment/create-order` | Create Razorpay order |
| `POST /api/payment/verify` | Verify payment + confirm order |
| `GET /api/orders/my-orders` | Buyer's orders |
| `GET /api/orders/seller-orders` | Seller's orders |
| `POST /api/chat/start` | Start/get chat for a product |
| `GET /api/admin/products/pending` | Admin product queue |
| `PUT /api/admin/products/:id/approve` | Approve listing |
| `PUT /api/admin/products/:id/reject` | Reject with reason |

---

## 🚢 Deployment

### Frontend → Vercel
```bash
cd client && npm run build
# Deploy /dist to Vercel
# Set VITE_* env vars in Vercel dashboard
```

### Backend → Render.com
- Set all server env vars in Render dashboard
- Start command: `node server.js`
- Add a cron ping to keep alive: `https://your-app.onrender.com/health`

### Database → MongoDB Atlas
- Use M0 free tier for development
- Whitelist `0.0.0.0/0` or Render's IPs in Network Access

---

## 🧪 Test Credentials

After seeding:
- **Admin:** `admin@rewear.com` / `abhishek2003`
- **Razorpay test card:** `4111 1111 1111 1111` · Any future expiry · CVV `123`

---

*Built with ❤️ using MERN + Razorpay + Cloudinary + Socket.io*
