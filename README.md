# ☕ Sidewalk.Go - Coffee Shop Management System

## 📋 Overview

Sistem manajemen keuangan dan stok produk untuk perusahaan kopi keliling **Sidewalk.Go**. Project ini terdiri dari 2 aplikasi terpisah:

1. **Backend API** (BE-API-SW) - Laravel API untuk data management
2. **Frontend Dashboard** (FE-DASHBOARD-SW) - Laravel + Blade untuk user interface

---

## 🏗️ Arsitektur System

```
┌─────────────────────────────────────────────────────────────────┐
│                     SIDEWALK.GO SYSTEM                          │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────┐         HTTP/HTTPS          ┌─────────────────────┐
│                     │    ◄──────────────────►     │                     │
│  FE-DASHBOARD-SW    │                              │    BE-API-SW        │
│                     │                              │                     │
│  Frontend Dashboard │    API Calls (JWT Auth)     │   Backend API       │
│  Laravel + Blade    │                              │   Laravel API       │
│  Port: 8001         │                              │   Port: 8000        │
│                     │                              │                     │
└─────────────────────┘                              └─────────────────────┘
        │                                                      │
        │                                                      │
        ▼                                                      ▼
   Browser UI                                            PostgreSQL DB
   (Users)                                         (SistemDatabaseSidewalkgo)
```

---

## 📁 Struktur Project

```
RPLBO PROJECT/
│
├── BE-API-SW/                    # Backend API (Laravel 11)
│   ├── app/
│   │   ├── Http/
│   │   │   ├── Controllers/      # API Controllers
│   │   │   └── Middleware/       # JWT, Role middleware
│   │   └── Models/               # Database models
│   ├── database/
│   │   ├── migrations/           # Database migrations
│   │   └── seeders/              # Database seeders
│   ├── routes/
│   │   └── api.php               # API routes
│   ├── .env                      # Backend environment
│   └── README_BACKEND.md         # Backend documentation
│
└── FE-DASHBOARD-SW/              # Frontend Dashboard (Laravel 11 + Blade)
    ├── resources/
    │   ├── views/                # Blade templates
    │   │   ├── layouts/          # Master layout
    │   │   ├── auth/             # Login page
    │   │   ├── dashboard/        # Dashboard page
    │   │   ├── transaksi/        # Transactions page
    │   │   ├── stok/             # Stock page
    │   │   └── laporan/          # Reports page
    │   ├── css/
    │   │   └── app.css           # Tailwind CSS
    │   └── js/
    │       └── app.js            # JavaScript utilities
    ├── routes/
    │   └── web.php               # Web routes
    ├── .env                      # Frontend environment
    └── README_FRONTEND.md        # Frontend documentation
```

---

## 🚀 Quick Start

### Prerequisites
- PHP 8.2+
- Composer
- Node.js & NPM
- PostgreSQL
- Git

### 1. Setup Backend API

```bash
# Masuk ke folder backend
cd BE-API-SW

# Install dependencies
composer install

# Setup environment
cp .env.example .env
php artisan key:generate
php artisan jwt:secret

# Configure database di .env
# DB_CONNECTION=pgsql
# DB_DATABASE=SistemDatabaseSidewalkgo
# DB_USERNAME=postgres
# DB_PASSWORD=270700

# Run migrations
php artisan migrate

# Run backend server
php artisan serve --port=8000
```

Backend API akan running di: `http://localhost:8000`

---

### 2. Setup Frontend Dashboard

```bash
# Masuk ke folder frontend (buka terminal baru)
cd FE-DASHBOARD-SW

# Install dependencies
composer install
npm install

# Setup environment
cp .env.example .env
php artisan key:generate

# Configure backend API URL di .env
# BACKEND_API_URL=http://localhost:8000/api

# Build assets
npm run build

# Run frontend server
php artisan serve --port=8001
```

Frontend Dashboard akan running di: `http://localhost:8001`

---

### 3. Access Dashboard

1. Buka browser: `http://localhost:8001/login`
2. Login dengan credentials dari database
3. Mulai gunakan dashboard!

---

## 🎯 Fitur System

### ✅ Backend API (BE-API-SW)
- RESTful API endpoints
- JWT Authentication
- Role-based access control (Owner, Admin, Kepala Gudang, Raider)
- CRUD operations untuk:
  - Pengguna (Users)
  - Cabang (Branches)
  - Produk (Products)
  - Stok (Stock)
  - Penjualan (Sales)
  - Laporan Keuangan (Financial Reports)
- PostgreSQL database integration

### ✅ Frontend Dashboard (FE-DASHBOARD-SW)
- Modern UI dengan Tailwind CSS
- Responsive design (Mobile, Tablet, Desktop)
- 5 Halaman utama:
  1. **Login** - Authentication
  2. **Dashboard** - Overview dengan grafik penjualan
  3. **Transaksi** - Manajemen transaksi penjualan
  4. **Stok Produk** - Monitor dan kelola stok
  5. **Laporan Keuangan** - Buat dan lihat laporan
- Real-time data dari backend API
- Chart.js untuk visualisasi data
- Toast notifications
- Loading states
- Modal dialogs

---

## 👥 User Roles & Access

| Role | Dashboard | Transaksi | Stok | Laporan |
|------|-----------|-----------|------|---------|
| **Owner** | ✅ | ✅ | ✅ | ✅ |
| **Admin** | ✅ | ✅ | ❌ | ✅ |
| **Kepala Gudang** | ✅ | ✅ | ✅ | ❌ |
| **Raider** | ✅ | ✅ | ❌ | ❌ |

---

## 🔌 API Communication

Frontend berkomunikasi dengan Backend melalui HTTP requests:

```javascript
// Example: Get products
fetch('http://localhost:8000/api/produk', {
    headers: {
        'Authorization': 'Bearer ' + token,
        'Content-Type': 'application/json'
    }
})
```

---

## 🎨 Tech Stack

### Backend (BE-API-SW)
- Laravel 11
- PostgreSQL
- JWT Authentication
- RESTful API

### Frontend (FE-DASHBOARD-SW)
- Laravel 11
- Blade Templates
- Tailwind CSS v4
- Alpine.js
- Chart.js
- Vite

---

## 📚 Dokumentasi

### Backend Documentation
- `BE-API-SW/README_BACKEND.md` - Backend API documentation
- `BE-API-SW/API_INTEGRATION.md` - API integration guide

### Frontend Documentation
- `FE-DASHBOARD-SW/README_FRONTEND.md` - Frontend documentation
- `FE-DASHBOARD-SW/INDEX.md` - Documentation index
- `FE-DASHBOARD-SW/QUICK_START.md` - Quick start guide
- `FE-DASHBOARD-SW/USER_GUIDE.md` - User manual
- `FE-DASHBOARD-SW/DEPLOYMENT_CHECKLIST.md` - Deployment guide

---

## 🚀 Deployment

### Backend Deployment
1. Setup production database
2. Configure `.env` untuk production
3. Run migrations: `php artisan migrate --force`
4. Optimize: `php artisan config:cache`
5. Deploy ke server

### Frontend Deployment
1. Build assets: `npm run build`
2. Configure backend API URL di `.env`
3. Optimize: `php artisan config:cache`
4. Deploy ke server

---

## 🔐 Security

- JWT Token authentication
- HTTP-only cookies
- CSRF protection
- XSS prevention
- Role-based access control
- Input validation
- SQL injection protection

---

## 📞 Support

**Documentation**: Lihat folder masing-masing untuk dokumentasi lengkap  
**Backend**: `BE-API-SW/README_BACKEND.md`  
**Frontend**: `FE-DASHBOARD-SW/README_FRONTEND.md`

---

## 📝 Notes

### ⚠️ Perbedaan Backend & Frontend

**Backend (BE-API-SW)**:
- ✅ Punya database (PostgreSQL)
- ✅ Punya migrations
- ✅ Punya API routes
- ❌ Tidak punya views/UI

**Frontend (FE-DASHBOARD-SW)**:
- ✅ Punya views/UI (Blade templates)
- ✅ Punya web routes
- ❌ Tidak punya database
- ❌ Tidak punya migrations
- ❌ Semua data dari backend API

---

## ✅ Checklist Setup

- [ ] Install PHP, Composer, Node.js, PostgreSQL
- [ ] Clone/download project
- [ ] Setup backend (BE-API-SW)
  - [ ] `composer install`
  - [ ] Configure `.env`
  - [ ] `php artisan migrate`
  - [ ] `php artisan serve --port=8000`
- [ ] Setup frontend (FE-DASHBOARD-SW)
  - [ ] `composer install`
  - [ ] `npm install`
  - [ ] Configure `.env`
  - [ ] `npm run build`
  - [ ] `php artisan serve --port=8001`
- [ ] Test login di `http://localhost:8001/login`
- [ ] Test semua fitur dashboard

---

**Project**: Sidewalk.Go Management System  
**Version**: 1.0.0  
**Architecture**: Separated Frontend & Backend  
**Last Updated**: November 23, 2025  

**Selamat menggunakan! ☕🚀**

