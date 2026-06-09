# 20. User Flow & RBAC (Role Based Access Control)

## Access Rules

Sistem menerapkan RBAC (Role Based Access Control).

Role yang tersedia:

* Admin
* User

Selain role, sistem juga menerapkan Subscription Validation.

Artinya:

Memiliki role User tidak otomatis dapat menggunakan fitur.

User harus memiliki subscription aktif terlebih dahulu.

---

# Permission Matrix

| Feature              | Guest | User (No Subscription) | User (Active Subscription) | Admin |
| -------------------- | ----- | ---------------------- | -------------------------- | ----- |
| Start Bot            | ✅     | ✅                      | ✅                          | ✅     |
| View Plans           | ✅     | ✅                      | ✅                          | ✅     |
| Create Payment       | ✅     | ✅                      | ✅                          | ✅     |
| View Subscription    | ❌     | ✅                      | ✅                          | ✅     |
| Add Telegram Account | ❌     | ❌                      | ✅                          | ✅     |
| Manage Accounts      | ❌     | ❌                      | ✅                          | ✅     |
| Broadcast Group      | ❌     | ❌                      | ✅                          | ✅     |
| Broadcast PM         | ❌     | ❌                      | ✅                          | ✅     |
| Auto Reply           | ❌     | ❌                      | ✅                          | ✅     |
| Scheduler            | ❌     | ❌                      | ✅                          | ✅     |
| Watermark            | ❌     | ❌                      | ✅                          | ✅     |
| View Own Logs        | ❌     | ❌                      | ✅                          | ✅     |
| Manage Users         | ❌     | ❌                      | ❌                          | ✅     |
| Manage Plans         | ❌     | ❌                      | ❌                          | ✅     |
| View All Payments    | ❌     | ❌                      | ❌                          | ✅     |

---

# Middleware Validation Order

Setiap request harus melewati middleware berikut:

Request
↓
User Exists Check
↓
Role Validation
↓
Subscription Validation
↓
Plan Limit Validation
↓
Execute Handler

---

# First Time User Flow

User membuka bot
↓
/start
↓
Register otomatis
↓
Role = User
↓
Subscription = None
↓
Tampilkan daftar paket

Bot Response:

⚠️ Anda belum memiliki subscription aktif.

Silakan pilih paket terlebih dahulu untuk menggunakan fitur Userbot.

[📦 Lihat Paket]
[💳 Beli Paket]

---

# Purchase Subscription Flow

User
↓
Pilih Paket
↓
Create Invoice
↓
Generate QRIS
↓
Kirim QR ke User
↓
User Membayar
↓
Webhook Payment
↓
Verifikasi Signature
↓
Subscription Active
↓
Notifikasi Berhasil

Bot Response:

✅ Pembayaran berhasil.

Paket Pro aktif sampai:

2026-07-01 23:59

Sekarang Anda dapat menambahkan akun Telegram.

[➕ Tambah Akun]

---

# Add Account Flow

Precondition:

* Subscription Active
* Belum melebihi limit plan

Flow:

User
↓
Accounts
↓
Tambah Akun
↓
Input Nomor
↓
Send OTP
↓
Input OTP
↓
Input Password 2FA (jika ada)
↓
Session Encrypted
↓
Akun Aktif

Bot Response:

✅ Akun berhasil ditambahkan.

Username:
@username

---

# Create Broadcast Flow

Precondition:

* Subscription Active
* Memiliki akun aktif

Flow:

User
↓
Broadcast
↓
Pilih Akun
↓
Pilih Target
↓
Input Pesan
↓
Set Delay
↓
Konfirmasi
↓
Task Created
↓
Queue Worker

Bot Response:

✅ Broadcast berhasil dijadwalkan.

Job ID:
#12345

---

# Auto Reply Flow

Precondition:

* Subscription Active
* Memiliki akun aktif

Flow:

User
↓
Auto Reply
↓
Tambah Trigger
↓
Input Keyword
↓
Pilih Match Type
↓
Input Response
↓
Save Trigger

Bot Response:

✅ Trigger berhasil dibuat.

Keyword:
halo

Type:
contains

---

# Scheduler Flow

Precondition:

* Subscription Active

Flow:

User
↓
Scheduler
↓
Pilih Akun
↓
Input Pesan
↓
Pilih Target
↓
Pilih Jadwal
↓
Create Job

Bot Response:

✅ Jadwal berhasil dibuat.

---

# Subscription Expired Flow

Jika subscription berakhir:

Subscription Expired
↓
Semua fitur dikunci
↓
Akun tetap tersimpan
↓
Task baru tidak bisa dibuat

Yang tetap bisa diakses:

* View Subscription
* Payment
* View Plans

Yang tidak bisa diakses:

* Add Account
* Broadcast
* PM
* Scheduler
* Auto Reply

Bot Response:

❌ Subscription Anda telah berakhir.

Silakan perpanjang paket untuk melanjutkan penggunaan fitur.

[💳 Perpanjang Paket]

---

# Plan Limit Validation

## Account Limit

Contoh:

Plan Basic

Max Account = 3

Jika user mencoba menambah akun ke-4:

Bot Response:

❌ Limit akun tercapai.

Paket Anda:
Basic

Limit:
3 Akun

Gunakan Upgrade Plan untuk menambah limit.

---

## Broadcast Limit

Contoh:

Plan Basic

Max Broadcast Jobs = 20

Jika melebihi:

❌ Limit broadcast aktif tercapai.

Upgrade paket untuk mendapatkan limit lebih besar.

---

# Admin Flow

Admin Login
↓
Admin Menu

Menu:

👥 Users
📦 Plans

💳 Payments
📊 Statistics

⚙️ System

Admin tidak terikat subscription.

Admin dapat:

* Suspend User
* Extend Subscription
* Create Plan
* Delete Plan
* View Payments
* View Statistics

---

# Security Rules

User tidak boleh:

* Mengakses akun user lain
* Mengakses task user lain
* Mengakses payment user lain
* Mengakses logs user lain

Semua query wajib difilter berdasarkan:

user_id

Contoh:

SELECT *
FROM accounts
WHERE user_id = current_user_id

Admin dapat mengakses seluruh data.

---

# Core Business Rule

Rule #1

# Tanpa Subscription Aktif

Tidak Bisa Menggunakan Fitur Userbot

Rule #2

Semua Permission Berdasarkan:
Role + Subscription

Rule #3

Semua Limit Berdasarkan:
Plan

Rule #4

Admin Bypass Subscription Validation

Rule #5

Seluruh Data Harus Terisolasi Berdasarkan user_id
