# 📝 Daily Work Report - Dedy S.N Putra (2026-12-28)

---

## 📅 Laporan Harian - 28 Desember 2026

---

## 🌿 Branch: `issue-668` — Audit Keamanan Kritis (Hierarki Akun, Sanitasi Body Datatable) & Ketahanan Pembayaran iPaymu

### 📌 Informasi Issue

- **Nomor Issue**: #668
- **Judul Issue**: Audit Keamanan Kritis (Hierarki Akun, Sanitasi Body Datatable) & Ketahanan Pembayaran iPaymu
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [acadf2ba] - resolve #668 - 2026-12-28 16:48:42 *(di-merge ke `master` 16:49:39)*

- **Komponen yang Berubah**:
  - `AGENTS.md`
  - `backend/src/app.js`
  - `backend/src/config/ipaymuChannels.json`
  - `backend/src/controllers/admin.controller.js`
  - `backend/src/controllers/employee.controller.js`
  - `backend/src/controllers/financePayment.controller.js`
  - `backend/src/controllers/privilege.controller.js`
  - `backend/src/controllers/publicPayment.controller.js`
  - `backend/src/locales/en/translation.json`, `backend/src/locales/id/translation.json`
  - `backend/src/middlewares/tableBody.middleware.js` [NEW]
  - `backend/src/services/employee.service.js`
  - `backend/src/services/paymentGateways/ipaymu.gateway.js`
  - `backend/src/utils/accountHierarchy.js` [NEW]
  - `backend/src/utils/data-table.js`
  - `backend/test/integration/accountHierarchy.test.js` [NEW]
  - `backend/test/integration/adminCreateDeveloperFlag.test.js`
  - `backend/test/integration/ipaymuGateway.paymentFailures.test.js` [NEW]
  - `backend/test/integration/publicPayment.test.js`
  - `backend/test/integration/tableBodySanitizer.test.js` [NEW]
  - `documentations/AUDIT_FITUR_2026-12-28.md` [NEW]
- **Deskripsi Perubahan & Fungsi**:
  - **Audit fitur & keamanan (`AUDIT_FITUR_2026-12-28.md`)**: menyusun laporan audit menyeluruh atas fitur Dekasimal V2 (4 temuan Kritis K-1 s.d. K-4, serta 11 Tinggi, 19 Sedang, 9 Rendah) dan langsung menutup seluruh temuan kritis K-1 s.d. K-4 pada branch ini.
  - **Hierarki akun & pencegahan eskalasi hak akses (`accountHierarchy.js`, `admin.controller.js`, `employee.controller.js`, `employee.service.js`, `privilege.controller.js`)**:
    - `createEmployee` kini menyaring `req.body` dengan daftar-putih `EMPLOYEE_CREATE_FIELDS` sehingga field server seperti `developer`, `super`, `point`/`points`, dan `telegram_id` tidak pernah diterima, serta membatasi `remote_group` hanya untuk super admin.
    - Menambahkan `assertSuperAdmin`, `assertCanAssignRole`, `assertCanGrantKeys`, dan `loadManageableEmployees`: seluruh operasi pengelolaan admin dan role super dikunci ke super admin, karyawan hanya dapat dikelola/diubah role-nya oleh pihak yang berhak sesuai hierarki, serta pembuatan/penyuntingan role memeriksa agar tidak ada hak akses di luar milik pemanggil yang ditambahkan.
  - **Sanitasi body datatable (`tableBody.middleware.js`, `app.js`, `data-table.js`)**: memasang middleware `sanitizeTableBody` secara global sebelum controller agar klien tidak dapat menyisipkan `req.body.populate` (yang berpotensi menarik dokumen relasi utuh seperti `Admin` termasuk hash password/KTP) maupun `req.body.find` arbitrer (seperti `$regex` pada field rahasia); hanya rute dan kunci yang terdaftar di `CLIENT_FIND_RULES` dengan tipe valid (`ObjectId`, boolean, string terbatas) yang diizinkan, sementara nilai tidak valid ditolak `400`.
  - **Ketahanan pembayaran iPaymu (`ipaymu.gateway.js`, `ipaymuChannels.json`, `financePayment.controller.js`, `publicPayment.controller.js`)**:
    - Menyaring kanal publik hanya untuk kanal yang `online` sekaligus `featureStatus !== 'inactive'`; menyimpan daftar kanal terakhir yang berhasil per akun merchant di Redis selama 24 jam (`readLastKnownChannels`) sebagai cadangan ketika API iPaymu tidak terjangkau alih-alih langsung memakai katalog statis.
    - Membatasi panjang teks `name`/`comments` untuk pembayaran `ewallet` maksimal 49 karakter (`EWALLET_TEXT_MAX_LENGTH = 49`) untuk menghindari penolakan dari DANA/ShopeePay.
    - Mendeteksi penolakan kanal yang sedang gangguan/nonaktif (`CHANNEL_UNAVAILABLE_PATTERN`), langsung menghapus cache kanal agar pembuka berikutnya melihat status terbaru, dan mengembalikan pesan `finance.payment.channelUnavailable`; menambahkan retry otomatis pada gangguan jaringan sesaat untuk `payment/direct` (kecuali `ovo`).
  - Menambahkan 3 suite integration test baru (`accountHierarchy.test.js`, `tableBodySanitizer.test.js`, `ipaymuGateway.paymentFailures.test.js`), memperbarui `adminCreateDeveloperFlag.test.js` dan `publicPayment.test.js`, serta memperbarui dokumentasi di `AGENTS.md`.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul | Dampak Utama |
| ----- | ----- | ------------ |
| #668  | Audit Keamanan Kritis & Ketahanan Pembayaran iPaymu | Menutup 4 celah keamanan kritis (eskalasi hak `developer`/super admin & injeksi `find`/`populate` datatable) serta membuat pembayaran iPaymu lebih tahan gangguan kanal/jaringan. |

### Kemampuan Baru Pengguna/Admin

- Pembayar dan admin menerima pesan galat yang jelas (`finance.payment.channelUnavailable`) ketika kanal pembayaran yang dipilih sedang gangguan atau belum aktif di akun merchant, sekaligus menyegarkan daftar kanal otomatis.

### Bug Fix / Solusi Masalah

- Menutup celah K-1 (`createEmployee` menerima `developer: true`), K-2 (pengelolaan akun/role super oleh non-super & penambahan privilege di luar cakupan), serta K-3 & K-4 (penyisipan `populate`/`find` dari `req.body` pada endpoint datatable).
- Mencegah kegagalan pembayaran e-wallet DANA/ShopeePay akibat panjang `name`/`comments` melebihi 49 karakter, serta menghindari penawaran kanal nonaktif dari katalog statis saat API iPaymu sedang gagal dihubungi.

### Menu/Fitur Baru

- Middleware global `sanitizeTableBody` (`backend/src/middlewares/tableBody.middleware.js`), helper `accountHierarchy.js`, dan dokumen audit `documentations/AUDIT_FITUR_2026-12-28.md`.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**: `sanitizeTableBody` memblokir `populate` dan menyaring `find` dari body permintaan datatable berdasarkan daftar-putih `CLIENT_FIND_RULES` (gagal-tertutup `400` jika nilai tidak sesuai tipe), sementara `accountHierarchy` memastikan hak akses & hierarki admin tidak bisa dieskalasi lewat payload API.
- **Langkah Penggunaan (Tutorial)**:
  1. Jika menambah endpoint datatable baru yang membutuhkan filter dari klien, hindari memakai `req.body.find` secara bebas; gunakan parameter bernama khusus yang divalidasi di controller (atau daftarkan aturannya di `CLIENT_FIND_RULES` bila mengikuti pola lama).
  2. Tinjau daftar temuan lanjutan (prioritas Tinggi/Sedang/Rendah) pada [AUDIT_FITUR_2026-12-28.md](file:///home/dhedhy/Project/Dekasimal-V2/documentations/AUDIT_FITUR_2026-12-28.md) untuk perencanaan perbaikan berikutnya.
