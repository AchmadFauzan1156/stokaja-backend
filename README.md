<div align="center">

# 📦 StokAja! — Backend API

**RESTful API backend for the StokAja! inventory management & POS application**

Built with Node.js, Express.js, and MongoDB Atlas. Handles products, transactions, user authentication, image uploads via Cloudinary, and *real-time* communication via Socket.io.

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-5.2.1-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com)
[![Cloudinary](https://img.shields.io/badge/Cloudinary-Upload-3448C5?style=flat-square&logo=cloudinary&logoColor=white)](https://cloudinary.com)
[![Socket.io](https://img.shields.io/badge/Socket.io-4.8.3-010101?style=flat-square&logo=socket.io&logoColor=white)](https://socket.io)
[![License: ISC](https://img.shields.io/badge/License-ISC-blue?style=flat-square)](LICENSE)

🌐 **Production:** [stokaja-backend-production.up.railway.app](https://stokaja-backend-production.up.railway.app)

</div>

---

## Table of Contents

- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Running Locally](#installation--running-locally)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [WebSocket Events](#websocket-events)
- [Deployment (Railway)](#deployment-railway)
- [Security](#security)
- [Contributing](#contributing)

---

## Key Features

- **JWT Authentication (Dual Token)** — Register, login, refresh token, and logout. Short-lived access token (15 minutes) + long-lived refresh token (7 days).
- **Product Management (CRUD)** — Add, edit, and delete products with automatic image upload to **Cloudinary** (old images are deleted automatically when replaced).
- **Raw Material Management (CRUD)** — Manage raw material stock with cost price, selling price, and image upload to Cloudinary.
- **Transaction System (POS)** — Checkout supports products **and** raw materials in a single transaction. Stock is deducted atomically.
- **Profile Management** — Update name, email, password, and **upload a profile photo to Cloudinary**. Multiple shipping addresses (CRUD).
- **Admin Dashboard** — Summary statistics (total products, users, today's transactions, low stock).
- **Reports & Charts** — Profit reports with date filters, daily revenue charts, per-product reports.
- **Data Export** — Export reports to Excel (`.xlsx`) and generate a PDF receipt per transaction.
- **Real-time Live Chat** — Customer ↔ admin chat via Socket.io with message history, contact list, and read status.
- **Password Reset** — Forgot & reset password via email (Nodemailer + Gmail).
- **Role-Based Access** — 3 roles: `admin`, `kasir`, `pelanggan`. Every endpoint has access restrictions based on role.
- **Layered Security** — Helmet, multi-origin CORS, Rate Limiting, input validation, bcrypt password hashing.

---

## Tech Stack

| Category | Technology |
|---|---|
| **Runtime** | Node.js 18+ |
| **Framework** | Express.js 5.2.1 |
| **Database** | MongoDB Atlas via Mongoose 9.x |
| **Real-time** | Socket.io 4.8.3 |
| **Authentication** | JSON Web Token + bcrypt |
| **Image Upload** | Multer 2.1.1 + Cloudinary (multer-storage-cloudinary) |
| **Validation** | express-validator 7.3.2 |
| **Security** | Helmet, CORS, express-rate-limit |
| **Email** | Nodemailer (Gmail) |
| **Export** | ExcelJS (xlsx), PDFKit (pdf) |
| **Logging** | Winston + Morgan |
| **Dev Tools** | Nodemon, ESLint, Prettier, Jest + Supertest |

---

## Project Structure

```
stokaja-backend/
├── config/                 # External services configuration
│   ├── cloudinary.js       # Cloudinary SDK configuration
│   ├── db.js               # MongoDB Atlas connection
│   └── socket.js           # Socket.io initialization + auth middleware
├── controllers/            # Business logic handler
│   ├── adminController.js  # Manage users (CRUD, change role)
│   ├── authController.js   # Register, login, logout, refresh token, reset password
│   ├── categoryController.js
│   ├── chatController.js   # Chat history, contacts, mark as read
│   ├── dashboardController.js
│   ├── paymentMethodController.js
│   ├── productController.js
│   ├── rawMaterialController.js
│   ├── transactionController.js  # Checkout, orders, reports, export
│   └── userController.js   # Profile, avatar upload, address CRUD
├── middlewares/
│   ├── auth.js             # JWT access token verification
│   ├── roleMiddleware.js   # Role-based access restriction
│   ├── upload.js           # Multer + CloudinaryStorage
│   └── errorHandler.js     # Global error handler
├── models/                 # Mongoose schemas
│   ├── Category.js
│   ├── Message.js          # Chat messages (pengirim, penerima, isiPesan, dibaca)
│   ├── PaymentMethod.js
│   ├── Product.js          # Products (stok, stokMinimum, stokMaksimum, hargaModal)
│   ├── RawMaterial.js
│   ├── Transaction.js      # Transactions (keranjang, nomorResi, statusPesanan)
│   └── User.js             # Users (namaLengkap, avatar, alamat[], role)
├── routes/                 # Per-resource routing definitions
│   ├── adminRoutes.js
│   ├── authRoutes.js
│   ├── categoryRoutes.js
│   ├── chatRoutes.js
│   ├── dashboardRoutes.js
│   ├── paymentMethodRoutes.js
│   ├── productRoutes.js
│   ├── rawMaterialRoutes.js
│   ├── transactionRoutes.js
│   └── userRoutes.js
├── validations/            # Input validation rules (express-validator)
├── utils/                  # Helpers (logger, sendEmail, generateResi)
├── test/                   # Unit & integration tests (Jest + Supertest)
├── .env.example
├── server.js               # Application entry point
└── package.json
```

---

## Prerequisites

- **Node.js** version 18+ — [Download](https://nodejs.org)
- **npm** version 9+
- **MongoDB Atlas account** (free) — [Sign up](https://www.mongodb.com/cloud/atlas/register)
- **Cloudinary account** (free) — [Sign up](https://cloudinary.com/users/register_free)

---

## Installation & Running Locally

**1. Clone the repository**

```bash
git clone https://github.com/AchmadFauzan1156/stokaja-backend.git
cd stokaja-backend
```

**2. Install dependencies**

```bash
npm install
```

**3. Create the `.env` file**

```bash
cp .env.example .env
```

Edit the `.env` file following the guide in the [Environment Variables](#environment-variables) section.

**4. Run the server**

```bash
# Development (auto-restart with nodemon)
npm run dev

# Production
npm start
```

The server runs at `http://localhost:5001` (or according to `PORT` in `.env`).

---

## Environment Variables

Create a `.env` file in the project root:

```env
# ==============================================
# SERVER
# ==============================================
PORT=5001
NODE_ENV=development

# ==============================================
# DATABASE (MongoDB Atlas)
# ==============================================
MONGO_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<database>

# ==============================================
# JWT AUTHENTICATION
# Generate: openssl rand -hex 32
# ==============================================
JWT_SECRET=<random_string_min_32_characters>
JWT_EXPIRES_IN=15m
JWT_REFRESH_SECRET=<different_random_string_min_32_characters>
JWT_REFRESH_EXPIRES_IN=7d

# ==============================================
# CORS — Allowed frontend URLs (comma-separated)
# ==============================================
CORS_ORIGIN=http://localhost:3000,http://localhost:3001

# ==============================================
# EMAIL (Nodemailer + Gmail App Password)
# ==============================================
EMAIL_SERVICE=gmail
EMAIL_USER=email@gmail.com
EMAIL_PASS=xxxx_xxxx_xxxx_xxxx

# ==============================================
# CLOUDINARY (Image Upload)
# Get it from: https://console.cloudinary.com
# ==============================================
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

| Variable | Description |
|---|---|
| `PORT` | Server port (default: `5001`) |
| `NODE_ENV` | `development` or `production` |
| `MONGO_URI` | MongoDB Atlas connection string |
| `JWT_SECRET` | Secret for signing access tokens |
| `JWT_EXPIRES_IN` | Access token lifetime (`15m`) |
| `JWT_REFRESH_SECRET` | Secret for refresh tokens (must be different) |
| `JWT_REFRESH_EXPIRES_IN` | Refresh token lifetime (`7d`) |
| `CORS_ORIGIN` | Allowed frontend URLs (separate with commas) |
| `EMAIL_SERVICE` | Email service (`gmail`) |
| `EMAIL_USER` | Sender email |
| `EMAIL_PASS` | App Password from Google |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API Key |
| `CLOUDINARY_API_SECRET` | Cloudinary API Secret |

> ⚠️ **Important:** Do not commit the `.env` file to the repository. Make sure `.env` is listed in `.gitignore`.

> ⚠️ **Railway:** When deploying to Railway, make sure `CLOUDINARY_API_KEY` and `CLOUDINARY_API_SECRET` are not swapped. This is the most common cause of image upload errors.

---

## API Reference

**Base URL:** `https://stokaja-backend-production.up.railway.app/api/v1`
**Local:** `http://localhost:5001/api/v1`

All endpoints that require authentication must include the header:
```
Authorization: Bearer <access_token>
```

---

### 🔐 Authentication

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `POST` | `/register` | Register a new user | Public |
| `POST` | `/login` | Log in, obtain access + refresh tokens | Public |
| `POST` | `/refresh-token` | Exchange refresh token → new access token | Public |
| `POST` | `/logout` | Delete the refresh token from the database | Authenticated |
| `POST` | `/forgot-password` | Send a password reset link via email | Public |
| `POST` | `/reset-password/:token` | Reset password with a token | Public |

**Register — `POST /register`**
```json
{
  "namaLengkap": "Budi Santoso",
  "email": "budi@example.com",
  "password": "password123"
}
```

**Login — `POST /login`**
```json
// Request
{ "email": "budi@example.com", "password": "password123" }

// Response 200
{
  "pesan": "Login berhasil",
  "data": {
    "accessToken": "eyJhbGciOi...",
    "refreshToken": "eyJhbGciOi...",
    "user": { "_id": "...", "namaLengkap": "Budi Santoso", "email": "...", "role": "pelanggan" }
  }
}
```

**Refresh Token — `POST /refresh-token`**
```json
// Request
{ "refreshToken": "eyJhbGciOi..." }

// Response 200
{ "success": true, "data": { "accessToken": "...", "refreshToken": "..." } }
```

---

### 🛍️ Products

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/produk` | List products (`?page=`, `?limit=`, `?search=`) | Authenticated |
| `GET` | `/produk/:id` | Product details by ID | Authenticated |
| `POST` | `/produk` | Add a new product (form-data + image) | Admin |
| `PUT` | `/produk/:id` | Edit a product (old image is deleted from Cloudinary) | Admin |
| `DELETE` | `/produk/:id` | Delete a product + its image from Cloudinary | Admin |

**Product Fields (form-data):**

| Field | Type | Required | Description |
|---|---|---|---|
| `nama` | string | Yes | Product name |
| `deskripsi` | string | No | Product description |
| `kategori` | MongoId | No | Category ID |
| `harga` | number | Yes | Selling price |
| `hargaModal` | number | No | Cost/purchase price |
| `stok` | number | Yes | Stock quantity |
| `stokMinimum` | number | No | Minimum stock threshold (alert) |
| `stokMaksimum` | number | No | Maximum stock threshold |
| `satuan` | string | No | Unit (pcs, kg, etc.) |
| `gambar` | file | No | Product image (jpg/png/webp, uploaded to Cloudinary) |

---

### 🧪 Raw Materials

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/bahan-baku` | List raw materials | Admin, Cashier |
| `POST` | `/bahan-baku` | Add a raw material (form-data + image) | Admin |
| `PUT` | `/bahan-baku/:id` | Edit a raw material | Admin |
| `DELETE` | `/bahan-baku/:id` | Delete a raw material + its image | Admin |

---

### 💳 Transactions & POS

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `POST` | `/checkout` | Checkout / create a new transaction | All Authenticated |
| `GET` | `/pesananku` | Customer order history (`?limit=`) | Customer, Admin |
| `GET` | `/transaksi` | All store orders (`?status=`) | Admin, Cashier |
| `PATCH` | `/transaksi/:id/status` | Change order status | Admin, Cashier |
| `GET` | `/transaksi/:id/pdf` | Generate a PDF receipt | Authenticated |

**Checkout — `POST /checkout`**
```json
{
  "isiKeranjang": [
    { "produkId": "64f1...", "jumlahBeli": 2, "tipe": "produk" },
    { "produkId": "64f2...", "jumlahBeli": 1, "tipe": "bahanBaku" }
  ],
  "lokasiPengiriman": "Jl. Contoh No. 123",
  "metodePembayaran": "Transfer Bank",
  "jumlahDibayar": 200000,
  "persentasePajak": 10
}
```

---

### 📊 Dashboard & Reports

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/dashboard/stats` | Admin summary statistics | Admin |
| `GET` | `/laporan` | Profit report (`?startDate=&endDate=`) | Admin |
| `GET` | `/grafik` | Daily revenue chart data | Admin |
| `GET` | `/laporan/per-produk` | Sales & margin per product | Admin |
| `GET` | `/laporan/excel` | Export report to Excel (.xlsx) | Admin |

---

### 👤 Profile & Addresses

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/profil` | View the logged-in user's profile | Authenticated |
| `PUT` | `/profil` | Update profile (form-data, including avatar upload to Cloudinary) | Authenticated |
| `POST` | `/profil/alamat` | Add a new address | Authenticated |
| `PUT` | `/profil/alamat/:alamatId` | Edit an address | Authenticated |
| `DELETE` | `/profil/alamat/:alamatId` | Delete an address | Authenticated |

**Update Profile — `PUT /profil` (form-data)**

| Field | Type | Description |
|---|---|---|
| `namaLengkap` | string | Full name |
| `email` | string | New email (checked for duplicates) |
| `noHP` | string | Mobile number |
| `passwordLama` | string | Old password (required when changing password) |
| `passwordBaru` | string | New password |
| `avatar` | file | Profile photo (uploaded to Cloudinary, old photo is deleted automatically) |

---

### 📑 Categories & Payment Methods

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/kategori` | All categories | Authenticated |
| `POST` | `/kategori` | Add a category | Admin |
| `PUT` | `/kategori/:id` | Edit a category | Admin |
| `DELETE` | `/kategori/:id` | Delete a category | Admin |
| `GET` | `/metode-bayar` | All payment methods | Authenticated |
| `POST` | `/metode-bayar` | Add a payment method | Admin |
| `PUT` | `/metode-bayar/:id` | Edit a payment method | Admin |
| `DELETE` | `/metode-bayar/:id` | Delete a payment method | Admin |

---

### 💬 Live Chat

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/chat/history` | Chat history (`?pelangganId=` for admins to view a specific chat) | **All Authenticated** |
| `GET` | `/chat/contacts` | List of customers who have chatted + last message | Admin, Cashier |
| `PATCH` | `/chat/:id/read` | Mark 1 message as read | Authenticated |
| `PATCH` | `/chat/pelanggan/:pelangganId/read-all` | Mark all messages from 1 customer as read | Admin, Cashier |

---

### 👥 User Management (Admin)

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/users` | List users (`?role=`, `?search=`) | Admin |
| `PATCH` | `/users/:id/role` | Change a user's role | Admin |
| `DELETE` | `/users/:id` | Delete a user | Admin |

---

## WebSocket Events

WebSocket connections use [Socket.io](https://socket.io).

**URL:** `https://stokaja-backend-production.up.railway.app` (Production) or `http://localhost:5001` (Local)

**Authentication during handshake:**
```js
import { io } from "socket.io-client";

const socket = io("https://stokaja-backend-production.up.railway.app", {
  auth: { token: "<access_token>" },
  transports: ["websocket", "polling"],
});
```

### Events

| Direction | Event | Payload | Description |
|---|---|---|---|
| Client → Server | `send_message` | `{ penerima: "userId" \| null, pesan: "text" }` | Send a message (null = to admin) |
| Server → Client | `receive_message` | `{ _id, pengirim, penerima, isiPesan, createdAt }` | New message received (broadcast) |

---

## Deployment (Railway)

This project is deployed on [Railway](https://railway.app).

**Important notes when deploying:**
1. **No Build Command needed** — A pure Express.js application does not require a build process. Leave the Build Command empty in Railway Settings, or fill it with `echo "No build needed"`.
2. **Start Command:** `npm start` (which runs `node server.js`).
3. **Environment Variables:** Make sure all variables in the [Environment Variables](#environment-variables) section are set in the Railway **Variables** tab

---

## Security

| Layer | Technology | Description |
|---|---|---|
| HTTP Headers | Helmet | Sets security headers automatically |
| CORS | cors | Multi-origin, credentials enabled |
| Rate Limiting | express-rate-limit | Max 100 requests/15 minutes per IP |
| Input Validation | express-validator | Validates all input before processing |
| Password | bcrypt (12 salt rounds) | One-way password hashing |
| Auth | JWT (HS256) | Dual token (access + refresh) |
| Upload | Cloudinary | Files are not stored on the server (ephemeral-safe) |

---

## Contributing

1. Fork this repository.
2. Create a new feature branch: `git checkout -b feat/feature-name`
3. Commit your changes: `git commit -m 'feat: add feature X'`
4. Push to the branch: `git push origin feat/feature-name`
5. Create a Pull Request.

Commit conventions: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`.

---

<div align="center">
  <sub>Made with ☕ by <a href="https://github.com/AchmadFauzan1156">Achmad Fauzan</a></sub>
</div>