# 📅 Aurify — Project Development Timeline

> Timeline pengerjaan project Aurify berdasarkan data git history dari seluruh service.
> Urutan aktivitas dari yang paling lama ke yang paling baru.

---

## 📋 Summary Fitur

Berikut adalah ringkasan fitur-fitur besar yang telah dibangun sepanjang pengerjaan project Aurify dari awal commit hingga sekarang (12 Maret 2026):

| Fitur                                                                                    | Service                                            |
| ---------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **Authentication** — Registrasi, Login, OTP Verification, Set Password                   | `auth`, `web`                                      |
| **OAuth Login** — Google, GitHub, Microsoft                                              | `auth`, `web`                                      |
| **Wallet Management** — CRUD wallet, tipe wallet, saldo                                  | `wallet`, `bff`, `web`                             |
| **Transaction Management** — Buat transaksi, kategori, attachment, fund transfer         | `transaction`, `bff`, `web`                        |
| **Investment Management** — Beli/jual investasi, harga aset, cron job refresh            | `investment`, `bff`, `web`                         |
| **Analytics / Dashboard** — Net worth, financial summary, komposisi aset                 | `analytics`, `web`                                 |
| **Event-Driven Architecture** — Outbox pattern, RabbitMQ, consumer & publisher           | `wallet`, `transaction`, `investment`, `analytics` |
| **gRPC Inter-Service Communication** — Proto definitions, client/server                  | `protobuf`, semua service                          |
| **Cursor-based Pagination** — Transaksi & investasi                                      | `transaction`, `bff`, `web`                        |
| **Redis Caching** — Cache untuk investment, transaction, wallet di BFF                   | `bff`                                              |
| **Structured Logging** — Logging terpusat dengan request ID tracing                      | `analytics`, `investment`, `transaction`, `wallet` |
| **CI/CD & Docker** — Multi-stage Dockerfile, GitLab CI pipeline                          | `auth`, `investment`, `bff`, `web`                 |
| **Progressive Web App (PWA)** — Offline support & notifikasi                             | `web`                                              |
| **Demo Mode** — Mode demo untuk tampilan UI                                              | `web`                                              |
| **Initial Data Sync** — Sinkronisasi awal data wallet, transaksi, investasi ke analytics | `analytics`                                        |

---

## 🗓️ Timeline Aktivitas

---

### 📅 2026-01-17 — Inisialisasi Service Investment

**Service:** `investment`

- Inisialisasi project dengan Prisma dan setup PostgreSQL
- Implementasi fitur manajemen investasi dan aset (model, repository, routes, handler dasar)

---

### 📅 2026-01-18 — Setup CI/CD & Penambahan Fitur Investment

**Service:** `investment`

- Menambahkan Dockerfile multi-stage dan `.dockerignore` untuk environment production
- Menambahkan fitur **detail investasi** dan route retrieval
- Menambahkan fitur **jual investasi** beserta skema `investments_sold`
- Menambahkan **cron job** untuk refresh harga aset secara berkala
- Setup CI/CD pipeline (build, migration, deployment untuk staging & production)

---

### 📅 2026-01-19 — Setup CI/CD Wallet & Fitur Wallet Types

**Service:** `wallet`

- Inisialisasi fitur **manajemen tipe wallet** (CRUD wallet types)
- Perbaikan koneksi database (timezone UTC)
- Refactor konfigurasi CI untuk wallet build & migration
- Cleanup CORS middleware dan kode yang tidak terpakai

---

### 📅 2026-01-20 — Inisialisasi Service Transaction

**Service:** `transaction`

- Implementasi **manajemen transaksi** (buat, baca, kategori transaksi)
- Menambahkan fitur **attachment** pada transaksi (upload lampiran)

---

### 📅 2026-01-21 — Penyempurnaan Auth, Transaction & Wallet

**Service:** `auth`, `transaction`, `wallet`

- **[auth]** Inisialisasi project NestJS dengan struktur dasar dan konfigurasi awal
- **[transaction]** Refactor struktur kode, tambah detail kategori pada transaksi, fix tipe kolom `transaction_date`
- **[wallet]** Refactor routes wallet dan wallet types ke router utama

---

### 📅 2026-01-22 — Setup Auth Service (NestJS + Prisma + Zod)

**Service:** `auth`

- Setup Prisma dengan schema database awal dan migrasi
- Integrasi Prisma dengan NestJS, tambah model OTP
- Integrasi `nest-winston` untuk logging
- Implementasi **modul autentikasi** (registrasi, login)
- Tambah modul validasi dengan integrasi Zod
- Implementasi logging middleware dan validation filter
- Implementasi validasi registrasi dengan Zod

---

### 📅 2026-01-23 — Fix & Graceful Shutdown Auth

**Service:** `auth`

- Fix nama package
- Aktifkan shutdown hooks untuk graceful termination aplikasi

---

### 📅 2026-02-02 — Implementasi Registrasi, OTP & Email Template

**Service:** `auth`

- Implementasi alur **registrasi pengguna**, **verifikasi OTP**, dan **penyelesaian profil**
- Tambah **template email OTP** dengan desain responsif
- Unifikasi format response di AppController

---

### 📅 2026-02-03 — Penyempurnaan Proses Registrasi

**Service:** `auth`

- Enhance proses registrasi dengan `userAuthProvider` dan update status OTP

---

### 📅 2026-02-04 — OAuth Login & Set Password

**Service:** `auth`

- Implementasi **OAuth login** untuk Google, GitHub, dan Microsoft
- Implementasi fitur **set password** dengan verifikasi OTP

---

### 📅 2026-02-06 — Dockerization Auth Service

**Service:** `auth`

- Tambah konfigurasi Docker dan CI/CD untuk aplikasi dan proses migrasi database
- Refactor Dockerfile ke multi-stage build dan optimasi dependencies

---

### 📅 2026-02-11 — gRPC Server untuk Wallet

**Service:** `wallet`

- Implementasi **gRPC server** pada wallet service dan update setup HTTP server

---

### 📅 2026-02-12 — Inisialisasi Analytics & Integrasi gRPC di Wallet/Transaction

**Service:** `analytics`, `transaction`, `wallet`

- **[analytics]** Inisialisasi project dengan Express & Mongoose, tambah DTO dan model untuk transaksi, saldo, financial summary, dan komposisi net worth
- **[analytics]** Refactor nama project dan struktur TypeScript
- **[transaction]** Tambah pengecekan saldo wallet saat buat transaksi dan fund transfer; integrasi gRPC wallet client
- **[wallet]** Fix setup gRPC server dan HTTP server

---

### 📅 2026-02-13 — Inisialisasi Protobuf & Wallet Service Proto

**Service:** `protobuf`

- Tambah **wallet service** dengan operasi CRUD via proto
- Fix module path naming

---

### 📅 2026-02-14 — Protobuf: Wallet, Transaction & ES Module Support

**Service:** `protobuf`

- Implementasi **gRPC service** untuk wallet dan transaksi pengguna
- Tambah message `Options` / `GetWalletOptions` / `GetTransactionOptions` untuk filtering
- Konversi generated proto files ke ES module syntax (dan revert untuk kompatibilitas)

---

### 📅 2026-02-15 — Protobuf Investment & Upgrade Protobuf di Semua Service

**Service:** `protobuf`, `investment`, `transaction`, `wallet`, `analytics`

- **[protobuf]** Tambah **definisi protobuf untuk investment** dan generated JavaScript code
- **[investment]** Upgrade dependency protobuf & refactor kode
- **[transaction]** Upgrade dependency protobuf
- **[wallet]** Upgrade dependency protobuf
- **[analytics]** Implementasi gRPC client untuk wallet dan transaksi; tambah fungsi initial sync dengan investasi

---

### 📅 2026-02-16 — RabbitMQ & Event Publishing di Wallet

**Service:** `wallet`

- Setup **RabbitMQ** dan connection management
- Implementasi connection pooling untuk database dan RabbitMQ
- Service wallet mulai **mempublish event** saat terjadi perubahan

---

### 📅 2026-02-17 — Outbox Pattern & RabbitMQ di Transaction, Wallet, Investment

**Service:** `transaction`, `wallet`, `investment`, `analytics`

- **[transaction]** Implementasi **outbox pattern** untuk reliable event publishing ke RabbitMQ
- **[wallet]** Implementasi outbox pattern; tambah repository wallet types ke service; enhance respon detail WalletType
- **[investment]** Integrasi **RabbitMQ** untuk event publishing dan connection management
- **[analytics]** Integrasi RabbitMQ dengan message handling untuk event wallet, transaksi, dan investasi

---

### 📅 2026-02-18 — Wallet Model di Analytics

**Service:** `analytics`

- Tambah model user wallet dan implementasi pemrosesan wallet dalam initial sync

---

### 📅 2026-02-19 — Penyempurnaan Investment Service

**Service:** `investment`

- Perbaikan logika jual investasi dengan pengecekan kuantitas
- Enhance handling autentikasi, error handling, dan validasi pada investment

---

### 📅 2026-02-20 — Fitur DeleteTransaction & CreateTransaction di Protobuf; Enhancemen Analytics & Investment

**Service:** `protobuf`, `analytics`, `transaction`, `investment`, `wallet`

- **[protobuf]** Tambah RPC `CreateTransaction` dan `DeleteTransaction` beserta message terkait
- **[analytics]** Implementasi **initial sync** lengkap: wallet, transaksi, investasi, dan financial summary
- **[transaction]** Enhance service transaksi dengan integrasi kategori dan outbox repository
- **[investment]** Update dependency protobuf dan perbaikan query investasi dengan pengecekan kuantitas
- **[wallet]** Integrasi gRPC client untuk transaksi; tambah fitur **initial deposit** saat buat wallet

---

### 📅 2026-02-26 — Request ID Middleware & Structured Logging di Wallet

**Service:** `wallet`

- Tambah **RequestID middleware** untuk request tracing
- Refactor logging utama ke structured logging

---

### 📅 2026-02-27 — Logging & Error Handling di Wallet

**Service:** `wallet`

- Enhance logging pada outbox publisher dan main service dengan structured service names
- Enhance error handling di wallet dan wallet type service

---

### 📅 2026-02-27 — Request ID Middleware & Logging di Transaction

**Service:** `transaction`

- Implementasi **request ID middleware** dan peningkatan logging di seluruh service

---

### 📅 2026-02-28 — Structured Logging & Retry Mechanism

**Service:** `analytics`, `transaction`, `investment`, `wallet`

- **[analytics]** Implementasi **retry mechanism** untuk pemrosesan message; enhance logging RabbitMQ dan initial sync
- **[analytics]** Refactor: hapus file yang tidak terpakai, implementasi structured logging dengan log constants terpusat
- **[transaction]** Standardisasi pesan logging dan perbaikan error handling
- **[investment]** Enhance logging untuk asset seeding dan pembuatan investasi
- **[wallet]** Implementasi structured logging di wallet dan wallet type service

---

### 📅 2026-03-01 — Inisialisasi Frontend (Web)

**Service:** `web`

- Inisialisasi project frontend (React + Vite)
- Implementasi alur **autentikasi**: registrasi, login, manajemen password
- Tambah **PWA** support: komponen PWABadge, notifikasi offline

---

### 📅 2026-03-02 — Dashboard, BFF Service & Protobuf Dashboard

**Service:** `bff`, `protobuf`, `web`, `auth`

- **[bff]** Inisialisasi **BFF (Backend For Frontend)** service dengan Go, dependency gRPC dan HTTP
- **[bff]** Implementasi middleware auth dan handler dashboard
- **[protobuf]** Tambah definisi proto untuk **dashboard service**
- **[web]** Implementasi halaman dashboard dengan API integration, private route, dan AuthContext
- **[auth]** Update parameter token OAuth ke `aurify_token`; refine penanganan provider

---

### 📅 2026-03-03 — Halaman Transaksi, Wallet & Investment di Frontend

**Service:** `web`

- Implementasi **hooks** untuk manajemen transaksi dan wallet
- Implementasi layout halaman Dashboard, Transaction, dan Wallet
- Tambah komponen navigasi progress dan investment hooks
- Enhance modal investasi dan transaksi dengan auto-kalkulasi dan preview attachment

---

### 📅 2026-03-04 — Wallet & Transaction CRUD di BFF + API Integration di Web

**Service:** `bff`, `protobuf`, `transaction`, `wallet`, `web`

- **[protobuf]** Tambah RPC lengkap untuk wallet (CreateWallet, DeleteWallet, GetWalletTypes, GetWalletSummary) dan transaksi (comprehensive Transaction RPCs)
- **[bff]** Implementasi **wallet management** (CRUD + gRPC integration) dan **transaction management**
- **[transaction]** Refactor logika update wallet dan enhance transaction service
- **[wallet]** Enhance wallet service dengan gRPC integration dan transaction management
- **[web]** Integrasi API wallet dan transaksi pada hooks dan halaman

---

### 📅 2026-03-05 — Investment CRUD di BFF, Pagination & Integrasi API Web

**Service:** `bff`, `protobuf`, `transaction`, `investment`, `wallet`, `web`, `analytics`

- **[protobuf]** Tambah RPC investment CRUD dan cursor-based pagination untuk transaksi; tambah field `is_wallet_not_created` dan `balance` untuk update wallet
- **[bff]** Implementasi **investment management** (CRUD + gRPC); update handler transaksi dan wallet untuk integrasi wallet
- **[transaction]** Implementasi **cursor-based pagination** pada `GetUserTransactions`; refactor logika pembuatan transaksi untuk status wallet creation
- **[wallet]** Implementasi transaction client dengan initial deposit dan cancellation
- **[investment]** Update dependencies dan enhance investment service
- **[analytics]** Update dependency protobuf dan enhance logging kalkulasi investasi
- **[web]** Integrasi API riil untuk data investasi dan transaksi; enhance wallet selection dengan grouping

---

### 📅 2026-03-06 — WalletId di Investment, Asset URL, & Cache BFF

**Service:** `bff`, `protobuf`, `investment`, `web`, `analytics`

- **[protobuf]** Tambah field `wallet_id` pada investment messages; rename field ke snake_case untuk konsistensi JSON serialization
- **[investment]** Tambah field `walletId` pada tabel investasi dan investasi terjual; update validasi skema dengan field `initialValuation`
- **[bff]** Update dependency protobuf v1.8.0 dan v1.9.0; tambah field `WalletId` di CreateInvestment dan SellInvestment
- **[web]** Tambah konstan URL aset dan fungsi slugify untuk gambar tipe wallet; fix referensi asset code

---

### 📅 2026-03-07 — Cursor Pagination Web, Demo Mode & Timestamp Investment

**Service:** `web`, `investment`, `transaction`

- **[web]** Implementasi **cursor-based pagination** pada halaman transaksi; tambah seleksi wallet pada modal investasi; enhance `SearchableSelect` dengan dropdown positioning
- **[web]** Implementasi **demo mode** dan integrasi ke berbagai komponen; refactor `useInvestmentSummary` untuk fetch financial summary
- **[investment]** Perbaikan penanganan tanggal dan timestamp (createdAt, updatedAt)
- **[transaction]** Implementasi investment event consumer dan refactor queue setup

---

### 📅 2026-03-08 — gRPC Interceptors, Redis Cache, CI/CD & Cleanup

**Service:** `bff`, `analytics`, `investment`, `transaction`, `wallet`, `web`

- **[bff]** Implementasi **Redis caching** untuk investment, transaction, dan wallet; tambah endpoint refresh cache; tambah konfigurasi GitLab CI
- **[analytics]** Implementasi **gRPC server interceptors** untuk ekstraksi metadata user dan logging; update konfigurasi logger
- **[investment]** Implementasi gRPC interceptors untuk ekstraksi metadata user dan logging; hapus authentication middleware
- **[transaction]** Update versi Go; tambah `.env.example`; cleanup `.env.example`
- **[wallet]** Remove `JWT_SECRET_KEY` dari konfigurasi; update `.gitignore` dan tambah `.env.example`; update versi Go
- **[web]** Tambah fitur **refresh** pada halaman Dashboard, Investment, Transaction, dan Wallet

---

### 📅 2026-03-09 — CI/CD Web, OAuth Frontend & Env Config

**Service:** `bff`, `auth`, `web`

- **[bff]** Implementasi **wallet validation** dan **rate limiting middleware**; tambah file `.env.example`
- **[auth]** Tambah file `.env.example` dengan konfigurasi environment yang diperlukan
- **[web]** Setup pipeline CI/CD untuk build dan deploy aplikasi web; tambah entrypoint script untuk konfigurasi environment runtime & nginx; update tampilan tombol OAuth dan tambah fungsi **resend OTP**; fix path Dockerfile & deploy

---

### 📅 2026-03-11 — Fund Transfer, Email Debug & Simplifikasi Validasi

**Service:** `bff`, `transaction`, `auth`, `analytics`, `web`

- **[transaction]** Tambah kategori **fund transfer** dan update penanganan kategori transaksi
- **[bff]** Sederhanakan validasi fund transfer dan gunakan konstanta untuk category ID
- **[auth]** Update logika path template email dan tambah debug logging untuk direktori
- **[analytics]** Fix handler signature di gRPC interceptors
- **[web]** Fix tampilan wallet: tampilkan nama wallet bukan tipe detail

---

### 📅 2026-03-12 — Attachment Transaksi, gRPC Error Mapping & Wallet Refactor

**Service:** `bff`, `transaction`, `wallet`, `analytics`, `web`

- **[bff]** Implementasi **gRPC error mapping** utility untuk konsistensi HTTP error responses; enhance wallet update handler dengan validasi user
- **[transaction]** Update method `UploadAttachment` untuk menerima objek transaksi lengkap dan enhance penanganan attachment
- **[wallet]** Refactor wallet service: hapus ketergantungan repository, enhance struktur respons wallet; hapus unused import
- **[analytics]** Fix validasi field tanggal menggunakan `z.coerce.date()` dan perbaikan validasi `wallet_id` & `category_id`
- **[web]** Tambah penanganan **file attachment** dengan encoding base64 pada form transaksi

---

_Timeline ini di-generate berdasarkan git history dari service: `analytics`, `auth`, `bff`, `investment`, `protobuf`, `transaction`, `wallet`, `web` — per tanggal 12 Maret 2026._
