# 🏦 Dokumentasi API Mini Banking (UAS-PPW-11)

Dokumentasi ini berisi panduan penggunaan endpoint API untuk sistem Mini Banking. Proyek ini dibangun menggunakan **Go (Golang)**, **Gin Framework**, dan **GORM** dengan database **PostgreSQL**.

## 📋 Daftar Isi

1.  [Informasi Umum](https://github.com/JuliusSinaga/UAS-Praktikum-PPW-2025-11/wiki/_new#%E2%84%B9%EF%B8%8F-informasi-umum)
2.  [Autentikasi & Otorisasi](https://github.com/JuliusSinaga/UAS-Praktikum-PPW-2025-11/wiki/_new#-autentikasi--otorisasi)
3.  [Daftar Endpoint](https://github.com/JuliusSinaga/UAS-Praktikum-PPW-2025-11/wiki/_new#-daftar-endpoint)
      - [Authentication](https://github.com/JuliusSinaga/UAS-Praktikum-PPW-2025-11/wiki/_new#1-authentication-public)
      - [Banking Operations](https://github.com/JuliusSinaga/UAS-Praktikum-PPW-2025-11/wiki/_new#2-banking-operations-protected)
      - [User & Account Management](https://github.com/JuliusSinaga/UAS-Praktikum-PPW-2025-11/wiki/_new#3-user--account-management)
4.  [Instalasi & Setup](https://github.com/JuliusSinaga/UAS-Praktikum-PPW-2025-11/wiki/_new#-instalasi--setup)

-----

## ℹ️ Informasi Umum

  * **Base URL**: `http://localhost:8080/api/v1`
  * **Content-Type**: `application/json`
  * **Database**: PostgreSQL
  * **Timezone**: Asia/Jakarta

-----

## 🔐 Autentikasi & Otorisasi

API ini menggunakan **JWT (JSON Web Token)** untuk mengamankan endpoint privat.

1.  Lakukan **Login** untuk mendapatkan token.
2.  Gunakan token tersebut pada header `Authorization` untuk setiap request ke endpoint yang diproteksi (Protected).

**Format Header:**

```http
Authorization: Bearer <token_jwt_anda>
```

-----

## 🚀 Daftar Endpoint

### 1\. Authentication (Public)

Endpoint ini dapat diakses tanpa token.

#### **Register User Baru**

Mendaftarkan pengguna baru. Secara otomatis sistem akan membuatkan satu rekening default dengan saldo 0.

  * **URL**: `/register`

  * **Method**: `POST`

  * **Body Request**:

    ```json
    {
      "name": "Julius Sinaga",
      "email": "julius@example.com",
      "password": "password123"
    }
    ```

    *Validasi: Name (min 3 chars), Email (valid format), Password (min 6 chars).*

  * **Response (201 Created)**:

    ```json
    {
      "message": "User berhasil didaftarkan"
    }
    ```

#### **Login User**

Masuk ke sistem untuk mendapatkan token akses.

  * **URL**: `/login`

  * **Method**: `POST`

  * **Body Request**:

    ```json
    {
      "email": "julius@example.com",
      "password": "password123"
    }
    ```

  * **Response (200 OK)**:

    ```json
    {
      "token": "eyJhbGciOiJIUzI1NiIsInR..."
    }
    ```

-----

### 2\. Banking Operations (Protected)

Endpoint ini **memerlukan Token JWT**. Operasi dilakukan berdasarkan akun milik user yang sedang login.

#### **Cek Saldo (Balance)**

Melihat saldo terkini dari akun utama user.

  * **URL**: `/balance`
  * **Method**: `GET`
  * **Response (200 OK)**:
    ```json
    {
      "balance": 500000
    }
    ```

#### **Topup Saldo**

Mengisi saldo ke rekening sendiri.

  * **URL**: `/topup`

  * **Method**: `POST`

  * **Body Request**:

    ```json
    {
      "amount": 100000
    }
    ```

    *Validasi: Amount minimal 10.000.*

  * **Response (200 OK)**:

    ```json
    {
      "message": "Topup berhasil",
      "balance": 600000
    }
    ```

#### **Withdraw (Tarik Tunai)**

Menarik saldo dari rekening sendiri.

  * **URL**: `/withdraw`

  * **Method**: `POST`

  * **Body Request**:

    ```json
    {
      "amount": 50000
    }
    ```

    *Validasi: Amount minimal 10.000 dan tidak boleh melebihi saldo.*

  * **Response (200 OK)**:

    ```json
    {
      "message": "Withdraw berhasil",
      "balance": 550000
    }
    ```

#### **Transfer Antar Akun**

Mengirim uang ke akun pengguna lain berdasarkan ID Akun tujuan.

  * **URL**: `/transfer`

  * **Method**: `POST`

  * **Body Request**:

    ```json
    {
      "to_account_id": 2,
      "amount": 25000
    }
    ```

    *Validasi: Amount minimal 1.000 dan saldo pengirim harus mencukupi.*

  * **Response (200 OK)**:

    ```json
    {
      "message": "Transfer berhasil"
    }
    ```

#### **Riwayat Mutasi (History)**

Melihat riwayat transaksi (Topup, Transfer Masuk, Transfer Keluar, Withdraw).

  * **URL**: `/mutations`
  * **Method**: `GET`
  * **Response (200 OK)**:
    ```json
    {
      "data": [
        {
          "id": 1,
          "account_id": 1,
          "target_account_id": null,
          "transaction_type": "TOPUP",
          "amount": 100000,
          "description": "Topup saldo via API",
          "created_at": "2025-01-01T10:00:00Z"
        }
      ]
    }
    ```

-----

### 3\. User & Account Management

#### **Get User Profile & Accounts (Protected)**

Melihat data user beserta daftar rekening yang dimilikinya.

  * **URL**: `/users/:id/accounts` (Contoh: `/users/1/accounts`)
  * **Method**: `GET`
  * **Response (200 OK)**:
    ```json
    {
      "data": {
        "id": 1,
        "name": "Julius Sinaga",
        "email": "julius@example.com",
        "accounts": [
             { "id": 1, "account_number": "123456789012", "balance": 500000 }
        ]
      }
    }
    ```

#### **Buat Rekening Tambahan (Protected)**

Membuat nomor rekening baru untuk user yang sedang login.

  * **URL**: `/accounts`
  * **Method**: `POST`
  * **Response (201 Created)**:
    ```json
    {
      "message": "Rekening berhasil dibuat",
      "data": {
        "id": 5,
        "user_id": 1,
        "account_number": "882193821023",
        "balance": 0
      }
    }
    ```

#### **Lihat Semua Akun (Public)**

Melihat daftar semua akun yang terdaftar di sistem (Admin use case).

  * **URL**: `/accounts`
  * **Method**: `GET`

#### **Lihat Detail Akun (Public)**

  * **URL**: `/accounts/:id`
  * **Method**: `GET`

#### **Update Akun (Protected)**

  * **URL**: `/accounts/:id`
  * **Method**: `PUT`
  * **Body Request**: JSON fields akun yang ingin diubah.

#### **Hapus Akun (Protected)**

  * **URL**: `/accounts/:id`
  * **Method**: `DELETE`

-----

## 🛠 Instalasi & Setup

1.  **Clone Repository**
2.  **Setup Database (PostgreSQL)**
    Buat database baru di pgAdmin atau terminal.
3.  **Konfigurasi Environment (.env)**
    Buat file `.env` berdasarkan `.env.example`:
    ```env
    DB_HOST=localhost
    DB_PORT=5432
    DB_USER=postgres
    DB_PASSWORD=password_db_kamu
    DB_NAME=nama_database_kamu
    PORT=8080
    ```
4.  **Jalankan Aplikasi**
    ```bash
    go mod tidy
    go run main.go
    ```
5.  **Akses API**
    Server berjalan di `http://localhost:8080`.

-----

*Dokumentasi ini dibuat otomatis untuk memenuhi tugas UAS Praktikum PPW 2025.*