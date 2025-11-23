# 🚀 Setup Guide - Sidewalk.Go System

## 📋 Panduan Lengkap Setup Frontend & Backend

Panduan ini akan membantu Anda setup **Backend API** dan **Frontend Dashboard** secara terpisah.

---

## ⚙️ Prerequisites

Pastikan sudah terinstall:
- ✅ PHP 8.2 atau lebih tinggi
- ✅ Composer
- ✅ Node.js & NPM (v18+)
- ✅ PostgreSQL
- ✅ Git (optional)

### Cek Versi
```bash
php --version
composer --version
node --version
npm --version
psql --version
```

---

## 🗄️ Step 1: Setup Database

### 1.1 Buat Database PostgreSQL
```sql
-- Login ke PostgreSQL
psql -U postgres

-- Buat database
CREATE DATABASE "SistemDatabaseSidewalkgo";

-- Keluar
\q
```

### 1.2 Verify Database
```bash
psql -U postgres -d SistemDatabaseSidewalkgo -c "SELECT version();"
```

---

## 🔌 Step 2: Setup Backend API (BE-API-SW)

### 2.1 Masuk ke Folder Backend
```bash
cd BE-API-SW
```

### 2.2 Install Dependencies
```bash
composer install
```

### 2.3 Setup Environment
```bash
# Copy .env.example ke .env
cp .env.example .env

# Generate application key
php artisan key:generate

# Generate JWT secret
php artisan jwt:secret
```

### 2.4 Configure Database
Edit file `BE-API-SW/.env`:
```env
APP_NAME="Sidewalk.Go API"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=SistemDatabaseSidewalkgo
DB_USERNAME=postgres
DB_PASSWORD=270700

JWT_SECRET=(akan di-generate otomatis)
JWT_TTL=60
```

### 2.5 Run Migrations
```bash
php artisan migrate
```

### 2.6 Seed Database (Optional)
```bash
php artisan db:seed
```

### 2.7 Test Backend
```bash
# Run server
php artisan serve --port=8000

# Test di browser atau Postman
# GET http://localhost:8000/api/produk
```

✅ **Backend API sekarang running di `http://localhost:8000`**

---

## 🎨 Step 3: Setup Frontend Dashboard (FE-DASHBOARD-SW)

### 3.1 Buka Terminal Baru
Jangan tutup terminal backend! Buka terminal baru.

### 3.2 Masuk ke Folder Frontend
```bash
cd FE-DASHBOARD-SW
```

### 3.3 Install PHP Dependencies
```bash
composer install
```

### 3.4 Install Node Dependencies
```bash
npm install
```

### 3.5 Setup Environment
```bash
# Copy .env.example ke .env
cp .env.example .env

# Generate application key
php artisan key:generate
```

### 3.6 Configure Environment
Edit file `FE-DASHBOARD-SW/.env`:
```env
APP_NAME="Sidewalk.Go Dashboard"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8001

# Backend API Configuration
BACKEND_API_URL=http://localhost:8000/api
BACKEND_API_TIMEOUT=30

# No Database Needed
SESSION_DRIVER=file
```

### 3.7 Build Assets
```bash
# Development build
npm run dev

# Atau production build
npm run build
```

### 3.8 Run Frontend Server
```bash
php artisan serve --port=8001
```

✅ **Frontend Dashboard sekarang running di `http://localhost:8001`**

---

## 🎯 Step 4: Test System

### 4.1 Access Dashboard
1. Buka browser
2. Go to: `http://localhost:8001/login`
3. Login dengan credentials dari database

### 4.2 Test Features
- ✅ Login
- ✅ Dashboard overview
- ✅ Lihat transaksi
- ✅ Lihat stok produk
- ✅ Lihat laporan keuangan

---

## 📊 Struktur Running

Setelah setup selesai, Anda akan punya 2 server running:

```
Terminal 1:
┌─────────────────────────────────┐
│  Backend API (BE-API-SW)        │
│  http://localhost:8000          │
│  php artisan serve --port=8000  │
└─────────────────────────────────┘

Terminal 2:
┌─────────────────────────────────┐
│  Frontend Dashboard             │
│  http://localhost:8001          │
│  php artisan serve --port=8001  │
└─────────────────────────────────┘
```

---

## 🔧 Development Workflow

### Backend Development
```bash
cd BE-API-SW

# Run server
php artisan serve --port=8000

# Run migrations
php artisan migrate

# Clear cache
php artisan cache:clear
php artisan config:clear
```

### Frontend Development
```bash
cd FE-DASHBOARD-SW

# Run dev server with hot reload
npm run dev

# In another terminal, run Laravel
php artisan serve --port=8001

# Clear cache
php artisan view:clear
php artisan cache:clear
```

---

## 🚨 Troubleshooting

### Error: "Database does not exist"
```bash
# Buat database dulu
psql -U postgres -c 'CREATE DATABASE "SistemDatabaseSidewalkgo";'
```

### Error: "JWT secret not set"
```bash
cd BE-API-SW
php artisan jwt:secret
```

### Error: "Port already in use"
```bash
# Gunakan port lain
php artisan serve --port=8002
```

### Error: "npm install failed"
```bash
# Hapus node_modules dan coba lagi
rm -rf node_modules
npm install
```

### Frontend tidak bisa connect ke Backend
```bash
# Pastikan backend running
# Cek BACKEND_API_URL di FE-DASHBOARD-SW/.env
# Pastikan CORS enabled di backend
```

---

## ✅ Checklist Setup

### Backend (BE-API-SW)
- [ ] `composer install` ✅
- [ ] `cp .env.example .env` ✅
- [ ] `php artisan key:generate` ✅
- [ ] `php artisan jwt:secret` ✅
- [ ] Configure database di `.env` ✅
- [ ] `php artisan migrate` ✅
- [ ] `php artisan serve --port=8000` ✅
- [ ] Test API: `http://localhost:8000/api/produk` ✅

### Frontend (FE-DASHBOARD-SW)
- [ ] `composer install` ✅
- [ ] `npm install` ✅
- [ ] `cp .env.example .env` ✅
- [ ] `php artisan key:generate` ✅
- [ ] Configure backend URL di `.env` ✅
- [ ] `npm run build` ✅
- [ ] `php artisan serve --port=8001` ✅
- [ ] Test dashboard: `http://localhost:8001/login` ✅

---

## 📚 Next Steps

Setelah setup selesai:

1. **Baca Dokumentasi**
   - `README.md` - Overview system
   - `BE-API-SW/README_BACKEND.md` - Backend docs
   - `FE-DASHBOARD-SW/README_FRONTEND.md` - Frontend docs

2. **Test Semua Fitur**
   - Login
   - Dashboard
   - Transaksi
   - Stok
   - Laporan

3. **Development**
   - Mulai develop fitur baru
   - Lihat `FE-DASHBOARD-SW/FRONTEND_STRUCTURE.md` untuk struktur

4. **Deployment**
   - Lihat `FE-DASHBOARD-SW/DEPLOYMENT_CHECKLIST.md`

---

## 🎉 Selesai!

System Sidewalk.Go sudah siap digunakan!

**Backend API**: `http://localhost:8000`  
**Frontend Dashboard**: `http://localhost:8001`

**Selamat menggunakan! ☕🚀**

---

**Last Updated**: November 23, 2025  
**Version**: 1.0.0

