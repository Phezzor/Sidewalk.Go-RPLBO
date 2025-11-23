# 🎨 Frontend Dashboard - Sidewalk.Go

## 📋 Overview

Ini adalah **Frontend Dashboard** untuk sistem manajemen keuangan dan stok produk Sidewalk.Go. Frontend ini terpisah dari backend API dan berkomunikasi melalui HTTP requests.

---

## 🏗️ Arsitektur

```
┌─────────────────────┐         HTTP/HTTPS          ┌─────────────────────┐
│                     │    ◄──────────────────►     │                     │
│  FE-DASHBOARD-SW    │                              │    BE-API-SW        │
│  (Laravel + Blade)  │    API Calls (JWT Auth)     │  (Laravel API)      │
│                     │                              │                     │
└─────────────────────┘                              └─────────────────────┘
        │                                                      │
        │                                                      │
        ▼                                                      ▼
   Browser UI                                            PostgreSQL DB
```

---

## 🚀 Quick Start

### 1. Install Dependencies
```bash
cd FE-DASHBOARD-SW
composer install
npm install
```

### 2. Setup Environment
```bash
cp .env.example .env
php artisan key:generate
```

### 3. Configure Backend API URL
Edit `.env`:
```env
# Backend API Configuration
BACKEND_API_URL=http://localhost:8000/api
BACKEND_API_TIMEOUT=30

# Frontend App Configuration
APP_NAME="Sidewalk.Go Dashboard"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8001

# No Database Needed for Frontend
# All data comes from Backend API
```

### 4. Build Assets
```bash
npm run build
```

### 5. Run Development Server
```bash
php artisan serve --port=8001
```

### 6. Access Dashboard
```
http://localhost:8001/login
```

---

## 📁 Struktur Folder

```
FE-DASHBOARD-SW/
├── app/
│   └── Http/
│       ├── Controllers/
│       │   └── Controller.php          # Base controller
│       └── Middleware/
│           └── WebAuthMiddleware.php   # JWT authentication for web
├── resources/
│   ├── views/
│   │   ├── layouts/
│   │   │   ├── app.blade.php           # Master layout
│   │   │   └── partials/
│   │   │       ├── sidebar.blade.php   # Sidebar navigation
│   │   │       └── navbar.blade.php    # Top navbar
│   │   ├── auth/
│   │   │   └── login.blade.php         # Login page
│   │   ├── dashboard/
│   │   │   └── index.blade.php         # Dashboard overview
│   │   ├── transaksi/
│   │   │   └── index.blade.php         # Transactions page
│   │   ├── stok/
│   │   │   └── index.blade.php         # Stock management
│   │   └── laporan/
│   │       └── index.blade.php         # Financial reports
│   ├── css/
│   │   └── app.css                     # Tailwind CSS & custom styles
│   └── js/
│       └── app.js                      # JavaScript utilities & API calls
├── routes/
│   └── web.php                         # Web routes
├── public/
│   └── build/                          # Compiled assets (Vite)
├── .env                                # Environment configuration
├── package.json                        # NPM dependencies
├── vite.config.js                      # Vite configuration
└── composer.json                       # PHP dependencies
```

---

## 🎨 Teknologi

**Frontend Stack**:
- Laravel 11 (Framework)
- Blade (Templating Engine)
- Tailwind CSS v4 (Styling)
- Alpine.js (Reactive Components)
- Chart.js (Data Visualization)
- Vite (Build Tool)

**Communication**:
- HTTP Client (Guzzle/Fetch API)
- JWT Token (Cookie-based)
- RESTful API

---

## 🔌 Integrasi dengan Backend

### API Base URL
```javascript
const API_URL = 'http://localhost:8000/api';
```

### Authentication Flow
1. User login di frontend → POST `/api/login` ke backend
2. Backend return JWT token
3. Frontend simpan token di HTTP-only cookie
4. Setiap request ke backend include JWT token
5. Backend validate token dan return data

### API Endpoints (Backend)
```
POST   /api/login                    # Login
POST   /api/logout                   # Logout
GET    /api/penjualan                # Get transactions
POST   /api/penjualan                # Create transaction
GET    /api/stok                     # Get stock
PUT    /api/stok/{id}                # Update stock
GET    /api/laporan-keuangan         # Get financial reports
POST   /api/laporan-keuangan         # Create report
```

---

## 🎯 Fitur

### ✅ Halaman yang Tersedia
1. **Login** - Authentication page
2. **Dashboard** - Overview dengan grafik
3. **Transaksi** - Manajemen transaksi penjualan
4. **Stok Produk** - Monitor dan kelola stok
5. **Laporan Keuangan** - Buat dan lihat laporan

### ✅ Komponen UI
- Master layout dengan sidebar & navbar
- Responsive design (mobile, tablet, desktop)
- Toast notifications
- Loading states
- Modal dialogs
- Charts (Chart.js)

---

## 🔧 Development

### Run Development Server
```bash
npm run dev
php artisan serve --port=8001
```

### Build for Production
```bash
npm run build
```

### Clear Cache
```bash
php artisan cache:clear
php artisan view:clear
php artisan config:clear
```

---

## 🚀 Deployment

### 1. Build Assets
```bash
npm run build
```

### 2. Optimize Laravel
```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

### 3. Set Environment
```env
APP_ENV=production
APP_DEBUG=false
BACKEND_API_URL=https://api.sidewalk.go/api
```

### 4. Deploy Files
Upload semua file kecuali:
- `node_modules/`
- `vendor/` (run `composer install --no-dev` di server)
- `.env` (buat baru di server)

---

## 📝 Catatan Penting

### ⚠️ Frontend Tidak Punya Database
Frontend ini **TIDAK** menggunakan database. Semua data diambil dari Backend API.

### ⚠️ Tidak Ada Migration
Tidak perlu run `php artisan migrate` karena tidak ada database.

### ⚠️ Backend API Harus Running
Pastikan Backend API (BE-API-SW) sudah running sebelum menggunakan frontend.

---

## 🔐 Keamanan

- JWT Token disimpan di HTTP-only cookie
- CSRF Protection enabled
- XSS Prevention
- Input validation di backend
- Role-based access control

---

## 📚 Dokumentasi Lengkap

Lihat file-file dokumentasi lainnya:
- `INDEX.md` - Index dokumentasi
- `QUICK_START.md` - Setup cepat
- `USER_GUIDE.md` - Panduan pengguna
- `API_INTEGRATION.md` - Panduan API

---

**Version**: 1.0.0  
**Type**: Frontend Dashboard  
**Framework**: Laravel 11 + Blade  
**Last Updated**: November 23, 2025

