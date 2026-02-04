# 🎮 Top Up Game Platform

Platform web untuk melakukan top‑up berbagai game secara cepat, aman, dan real‑time.  
Aplikasi ini dibangun menggunakan Node.js, Express, gRPC, dan MongoDB sebagai bagian dari tugas kuliah.

***

## ✨ Fitur Utama

### 👤 User

*   Top‑up berbagai game (MLBB, FF, Genshin, dll)
*   Cek katalog & harga produk
*   Riwayat transaksi top‑up
*   Status transaksi real-time
*   Chatbot bantuan (AI Search)

### 🛠 Admin

*   Login Admin (JWT Protected)
*   Tambah/Edit/Hapus Game
*   Manajemen transaksi
*   Monitoring aktivitas

### ⚡ Teknologi

*   Node.js + Express
*   gRPC Microservices
*   MongoDB + Mongoose
*   JWT Authentication
*   Pino Logger
*   Fuse.js Search
*   Real-time gRPC Streaming

***

## 🏗 Arsitektur Sederhana

    Frontend / Client
            ↓
        API Gateway (Express)
            ↓
    +--------------------------+
    |       gRPC Services      |
    |  - Game Service          |
    |  - Transaction Service   |
    |  - Chat Service          |
    +--------------------------+
            ↓
          MongoDB

***

## 📂 Struktur Project

    TopupGame/
     ├─ gateway/
     ├─ services/
     │   ├─ game-service/
     │   ├─ transaction-service/
     │   ├─ chat-service/
     ├─ proto/
     ├─ config/
     ├─ logs/
     └─ README.md

***

## ⚙️ Instalasi

### 1. Clone Repo

```bash
git clone https://github.com/USERNAME/TopupGame.git
cd TopupGame
```

### 2. Install Dependency

```bash
npm install
```

### 3. Buat File `.env`

    PORT=3000
    MONGO_URI=mongodb://localhost:27017/topupgame
    JWT_SECRET=secretKamu
    ADMIN_EMAIL=admin@example.com
    ADMIN_PASSWORD=admin123

***

## 🚀 Menjalankan Aplikasi

### Jalankan Gateway

```bash
npm run dev
```

### Jalankan Service gRPC

Masuk ke setiap folder service lalu:

```bash
npm start
```

***

## 📡 API Utama

### Auth

    POST /auth/login

### Games

    GET /games
    POST /games   (admin)

### Top-Up

    POST /topup
    GET /topup/:id

***

## 🔒 Keamanan

*   JWT Authentication
*   Validasi input
*   Rate-Limit
*   Logging production dengan Pino

***

## 🧪 Testing

```bash
npm test
```

***

## 📌 Status Project

*   ✔ Finalisasi tugas selesai
*   ⚙ Masih bisa dikembangkan lebih lanjut

***

## 👨‍💻 Developer

**MUHAMMAD RAYFAN PASHYA**  
S1 Sistem Informasi – Jakarta

***

## ⭐ Dukungan

Kalau suka dengan project ini, jangan lupa kasih **⭐ Star** di GitHub!

