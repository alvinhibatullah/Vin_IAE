<div align="center">

# 🚌 Rute & Jadwal Service

**Microservice Manajemen Rute & Jadwal Transportasi Publik — Ekosistem Integrasi Aplikasi Enterprise (IAE)**

[![PHP](https://img.shields.io/badge/PHP-8.3+-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![Laravel](https://img.shields.io/badge/Laravel-13.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com/)
[![JWT SSO](https://img.shields.io/badge/Auth-JWT%20RS256%20SSO-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![SOAP](https://img.shields.io/badge/Audit-SOAP%20XML-007ACC?style=for-the-badge&logo=xml&logoColor=white)](#alur-integrasi-pusat-tugas-3)
[![RabbitMQ](https://img.shields.io/badge/Messaging-RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)
[![GraphQL](https://img.shields.io/badge/GraphQL-Lighthouse-E10098?style=for-the-badge&logo=graphql&logoColor=white)](https://lighthouse-php.com/)
[![Swagger](https://img.shields.io/badge/Docs-Swagger%20UI-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)](https://swagger.io/)

</div>

---

## 📖 Gambaran Singkat

**Rute & Jadwal Service** adalah *microservice* berbasis **Laravel 13** untuk mengelola data rute, jadwal keberangkatan, fasilitas, dan tarif transportasi publik sebagai bagian dari ekosistem **Integrasi Aplikasi Enterprise (IAE)**.

Sejak **Tugas 3**, layanan ini tidak lagi bergantung pada API Key statis — melainkan telah terintegrasi penuh dengan infrastruktur pusat **IAE**:
- 🔐 **Single Sign-On (SSO) berbasis JWT RS256** untuk validasi identitas dan peran pengguna.
- 🧾 **Audit Trail SOAP Legacy (XML)** untuk pencatatan transaksi kritis yang terverifikasi.
- 📨 **Message Broker RabbitMQ** untuk menyiarkan *event* perubahan jadwal secara asinkron ke layanan lain.

---

## 👤 Informasi Pengembang

| Atribut | Keterangan |
| :--- | :--- |
| **Nama** | Alvin Hibatullah |
| **NIM** | `102022430022` |
| **Kelas** | `SI4808` |
| **Tim** | `TEAM-12` |

---

## ✨ Fitur Utama

- **🔐 Autentikasi JWT Terpusat (SSO RS256):** Middleware `VerifyIaeJwt` memverifikasi token Bearer terhadap kunci publik (**JWKS**) milik SSO pusat (di-cache 3600 detik via `firebase/php-jwt`), lalu otomatis memetakan `sso_subject` dan `roles` ke tabel lokal `sso_users`.
- **🧾 Audit Trail SOAP XML:** Setiap transaksi kritis pembuatan jadwal (`POST /api/v1/schedules`) otomatis dikirim oleh `IaeAuditClient` dalam format **SOAP Envelope (XML)** menggunakan M2M token ke `/soap/v1/audit`, lalu nomor resi (`ReceiptNumber`) disimpan ke tabel `audit_logs`.
- **📨 Event Publisher RabbitMQ:** `IaePublisher` menyiarkan event `schedule.created` ke exchange `iae.central.exchange` (routing key `schedule.created`) lengkap dengan `legacy_receipt_number` dan `approved_by` agar dapat dikonsumsi secara *real-time* oleh service lain (seperti *Tiket & Pembayaran*).
- **⚡ REST API Terstandar:** Menyediakan respons JSON konsisten dengan status HTTP terukur (`200`, `201`, `401`, `404`).
- **📚 Dokumentasi Interaktif Ganda:** Dilengkapi **Swagger / OpenAPI (`L5-Swagger`)** dengan skema keamanan `bearerAuth` di `/api/documentation` serta **GraphQL (`Nuwave Lighthouse`) + GraphiQL Playground** di `/graphiql`.

---

## 🔄 Alur Integrasi Pusat (Tugas 3)

Setiap pemanggilan transaksi kritis `POST /api/v1/schedules` menjalankan orkestrasi integrasi penuh secara berurutan:

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant JWT as VerifyIaeJwt
    participant SSO as IAE SSO (JWKS)
    participant API as ScheduleController
    participant DB as MySQL DB
    participant SOAP as SOAP Audit Legacy
    participant MQ as RabbitMQ Exchange

    Client->>JWT: POST /api/v1/schedules (Bearer JWT)
    JWT->>SSO: Ambil / Verifikasi Public Key RS256 (JWKS)
    SSO-->>JWT: Valid (sub & roles)
    JWT->>DB: Upsert user ke tabel sso_users
    JWT->>API: Lanjutkan request
    API->>DB: Simpan jadwal baru ke tabel schedules
    API->>SOAP: Kirim SOAP XML AuditRequest (/soap/v1/audit)
    SOAP-->>API: Kembalikan ReceiptNumber
    API->>DB: Simpan bukti audit ke tabel audit_logs
    API->>MQ: Publish event schedule.created (iae.central.exchange)
    API-->>Client: 201 Created (Data Jadwal + Audit Trace)
```

Ringkasan tahapan transaksi kritis:
1. Middleware `VerifyIaeJwt` memverifikasi JWT dan memetakan identitas pengguna ke tabel `sso_users`.
2. Data jadwal baru disimpan ke tabel `schedules`.
3. `IaeAuditClient` mengirimkan audit SOAP ke `/soap/v1/audit` dan menyimpan `ReceiptNumber` ke `audit_logs`.
4. `IaePublisher` menyiarkan event `schedule.created` ke RabbitMQ (`iae.central.exchange`) yang membawa `legacy_receipt_number` (dari SOAP) sekaligus `approved_by.sso_subject` (dari SSO), sehingga satu transaksi tercatat utuh dan dapat ditelusuri (*end-to-end traceability*).

---

## 🗄️ Skema Database

| Tabel | Kolom Utama | Fungsi |
| :--- | :--- | :--- |
| `schedules` | `id`, `route`, `departure_time`, `facilities`, `price`, `timestamps` | Menyimpan daftar rute, jadwal keberangkatan, fasilitas, dan tarif. |
| `sso_users` | `id`, `sso_subject`, `roles` (JSON), `last_login_at` | Memetakan identitas dan peran pengguna hasil autentikasi SSO JWT. |
| `audit_logs` | `id`, `activity_name`, `team_id`, `payload` (JSON), `receipt_number` | Menyimpan rekaman audit transaksi kritis beserta nomor resi SOAP. |

---

## 📡 Daftar Endpoint & Antarmuka

Semua endpoint REST membutuhkan header `Authorization: Bearer <JWT>`.

| Metode | Endpoint | Deskripsi |
| :---: | :--- | :--- |
| `GET` | `/api/v1/schedules` | Mengambil seluruh daftar rute & jadwal keberangkatan |
| `GET` | `/api/v1/schedules/{id}` | Mengambil detail satu jadwal berdasarkan ID |
| `POST` | `/api/v1/schedules` | Membuat jadwal baru *(transaksi kritis: memicu SSO + SOAP + RabbitMQ)* |
| `GET` | `/api/documentation` | Membuka dokumentasi interaktif **Swagger UI** (`bearerAuth`) |
| `GET` | `/graphiql` | Membuka **GraphiQL Playground** untuk query GraphQL (`schedules`, `schedule(id)`) |

---

## 🚀 Cara Menjalankan

Di lingkungan pengembangan lokal, aplikasi PHP dapat dijalankan secara native (**Laragon**) sementara database **MySQL 8.4** berjalan lewat **Docker** (Laravel Sail).

### 1. Nyalakan Container MySQL
```bash
docker compose up -d
```

### 2. Konfigurasi Environment
Salin `.env.example` menjadi `.env`, lalu sesuaikan minimal variabel berikut:
```env
DB_HOST=127.0.0.1
IAE_SSO_URL=https://iae-sso.virtualfri.id
IAE_API_KEY=<api key kamu>
IAE_NIM=<nim kamu>
IAE_TEAM_ID=TEAM-12
```

### 3. Instalasi Dependency & Migrasi Database
```bash
composer install
php artisan migrate
```

### 4. Jalankan Server Aplikasi
```bash
php artisan serve
```
Service berjalan pada `http://127.0.0.1:8000`.

---

## 🧪 Contoh Mengakses API

Karena seluruh endpoint dilindungi JWT SSO, ambil token terlebih dahulu dari server SSO pusat lalu sertakan sebagai **Bearer Token**.

**1. Ambil JWT Token dari SSO Pusat:**
```http
POST https://iae-sso.virtualfri.id/api/v1/auth/token
Content-Type: application/json

{
  "email": "<email>",
  "password": "<password>"
}
```
> [!TIP]
> Ambil nilai token dari field `token` pada respons JSON untuk digunakan pada langkah berikutnya.

**2. Panggil Endpoint Jadwal:**
```http
GET http://127.0.0.1:8000/api/v1/schedules
Authorization: Bearer <token>
Accept: application/json
```

---

## 🛠️ Tech Stack

| Kategori | Teknologi / Paket |
| :--- | :--- |
| **Framework** | PHP `^8.3`, Laravel `^13.8`, Laravel Sanctum `^4.0` |
| **Integrasi & Security** | `firebase/php-jwt ^7.0` (RS256/JWKS), SOAP XML Client, RabbitMQ Publisher |
| **API Docs & GraphQL** | `darkaonline/l5-swagger ^11.0`, `nuwave/lighthouse ^6.66`, `mll-lab/laravel-graphiql ^4.1` |
| **Database & Container** | MySQL 8.4 (Docker Compose / Laravel Sail), SQLite (fallback) |
| **Frontend Tooling** | Tailwind CSS `^4.0`, Vite `^8.0` |
