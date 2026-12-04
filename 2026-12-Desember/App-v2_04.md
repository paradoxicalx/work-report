# 📝 Daily Work Report - Dedy S.N Putra (2026-12-04)

---

## 📅 Laporan Harian - 4 Desember 2026

---

## 🌿 Branch: `issue-614` — Optimistic Locking COA, Whitelist Pengaturan Keuangan & Penyeragaman Error Write Keuangan

### 📌 Informasi Issue

- **Nomor Issue**: #614
- **Judul Issue**: Optimistic Locking COA, Whitelist Pengaturan Keuangan & Penyeragaman Error Write Keuangan
- **Status Branch**: `Belum di-merge`

### 📅 Rincian Commit

#### [c28fb710] - resolve #614 - 2026-12-04 16:29:03

- **Komponen yang Berubah**:
  - `backend/src/controllers/financeAccount.controller.js`
  - `backend/src/controllers/financeCoa.controller.js`
  - `backend/src/controllers/financePayment.controller.js`
  - `backend/src/controllers/financeRecurring.controller.js`
  - `backend/src/controllers/financeSettings.controller.js`
  - `backend/src/controllers/financeTransaction.controller.js`
  - `backend/src/controllers/financeTransfer.controller.js`
  - `backend/src/controllers/publicPayment.controller.js`
  - `backend/src/locales/en/translation.json`
  - `backend/src/locales/id/translation.json`
  - `backend/src/routes/financeAccount.route.js`
  - `backend/src/routes/financeCoa.route.js`
  - `backend/src/routes/financeRecurring.route.js`
  - `backend/src/routes/financeSettings.route.js`
  - `backend/src/routes/financeTransaction.route.js`
  - `backend/src/routes/financeTransfer.route.js`
  - `backend/src/services/financeAccount.service.js`
  - `backend/src/services/financeCoa.service.js`
  - `backend/src/services/financeInvoice.service.js`
  - `backend/src/services/financeJournal.service.js`
  - `backend/src/services/financeRecurring.service.js`
  - `backend/src/services/financeTransaction.service.js`
  - `backend/src/services/financeTransfer.service.js`
  - `backend/src/utils/finance-error.js`
  - `backend/src/utils/financeWriteError.js` [NEW]
  - `backend/test/integration/financeCoa.optimisticLock.test.js` [NEW]
  - `backend/test/integration/financeCoa.pathCascade.test.js`
  - `backend/test/integration/financeFindOne.projection.test.js` [NEW]
  - `backend/test/integration/financeSettings.whitelist.test.js` [NEW]
  - `backend/test/integration/financeWriteError.test.js` [NEW]
  - `backend/test/unit/financeTransaction.controller.lines.test.js` [NEW]
  - `frontend/src/app/pages/finance/coa/CoaDrawer.jsx`
- **Deskripsi Perubahan & Fungsi**:
  - Menerapkan **optimistic locking (`__v`)** pada pembaruan akun COA (`financeCoa.controller.js`, `financeCoa.service.js`, dan `CoaDrawer.jsx` di frontend) dengan mewajibkan `__v` pada request update (`400` jika tidak ada, `409 Conflict` jika versi bentrok) serta memperbarui dokumentasi Swagger `financeCoa.route.js`.
  - Menambahkan daftar-putih (`whitelist`) key yang boleh ditulis melalui `PATCH /finance/settings` di `financeSettings.controller.js` agar payload klien tidak bisa menyisipkan key sembarang ke dokumen `finance_settings` yang dibagi bersama V1.
  - Menyeragamkan penanganan error tulis & duplikasi pada seluruh modul keuangan melalui utilitas baru `financeWriteError.js` dan `rethrowFinanceError` (`financeAccount`, `financeCoa`, `financePayment`, `financeRecurring`, `financeTransaction`, `financeTransfer`, `publicPayment`, `financeInvoice`, `financeJournal`), sekaligus membatasi proyeksi `findOne` di berbagai service keuangan.
  - Menambahkan 6 suite unit & integration test baru (`financeCoa.optimisticLock.test.js`, `financeFindOne.projection.test.js`, `financeSettings.whitelist.test.js`, `financeWriteError.test.js`, `financeTransaction.controller.lines.test.js`).

---

## 🌿 Branch: `issue-615` — Sinkronisasi Status Pendaftaran dengan Tiket Survei/Instalasi & Alat Recovery

### 📌 Informasi Issue

- **Nomor Issue**: #615
- **Judul Issue**: Sinkronisasi Status Pendaftaran dengan Tiket Survei/Instalasi & Alat Recovery
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [027d83cb] - resolve #615 - 2026-12-04 12:37:30

- **Komponen yang Berubah**:
  - `backend/src/controllers/registration.controller.js`
  - `backend/src/controllers/ticket.controller.js`
  - `backend/src/locales/en/translation.json`
  - `backend/src/locales/id/translation.json`
  - `backend/src/routes/registration.route.js`
  - `backend/src/services/recovery.service.js`
  - `backend/src/utils/registrationTicketStatus.js` [NEW]
  - `backend/test/unit/registrationTicketStatus.test.js` [NEW]
  - `daftar-node-duplikat.md` [NEW]
  - `frontend/src/app/pages/settings/sections/developer/recoveryTools/recoveryRoutes.config.js`
  - `frontend/src/app/pages/users/registration/detail.jsx`
  - `frontend/src/i18n/locales/en/translations.json`
  - `frontend/src/i18n/locales/id/translations.json`
  - `partner-frontend/src/app/pages/users/registration/detail.jsx`
- **Deskripsi Perubahan & Fungsi**:
  - Menambahkan utilitas `registrationTicketStatus.js` (`computeSyncedRegistrationStatus`) serta integrasinya di `registration.controller.js` dan `ticket.controller.js` untuk menyelaraskan status pendaftaran pelanggan secara otomatis dengan status tiket survei/instalasi aktif (tanpa menimpa status terminal manual).
  - Menambahkan layanan dan endpoint alat recovery di `recovery.service.js` & `registration.route.js` (terdaftar di `recoveryRoutes.config.js`) untuk menyinkronkan ulang status pendaftaran historis yang tidak selaras dengan tiketnya.
  - Memperbarui tampilan detail pendaftaran (`registration/detail.jsx`) di `frontend` dan `partner-frontend`, terjemahan ID/EN, menambahkan unit test `registrationTicketStatus.test.js`, serta mencatat `daftar-node-duplikat.md`.

---

## 🌿 Branch: `issue-612` — Normalisasi & Validasi Nomor Telepon Pelanggan, Mitra, Bisnis & Vendor

### 📌 Informasi Issue

- **Nomor Issue**: #612
- **Judul Issue**: Normalisasi & Validasi Nomor Telepon Pelanggan, Mitra, Bisnis & Vendor
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [eb71f8a6] - resolve #612 - 2026-12-04 10:16:29

- **Komponen yang Berubah**:
  - `backend/src/controllers/business.controller.js`
  - `backend/src/controllers/customer.controller.js`
  - `backend/src/controllers/customerPartner.controller.js`
  - `backend/src/controllers/partner.controller.js`
  - `backend/src/controllers/partnerApiBusiness.controller.js`
  - `backend/src/controllers/vendor.controller.js`
  - `backend/src/locales/en/translation.json`
  - `backend/src/locales/id/translation.json`
  - `backend/src/utils/validation-data.js`
  - `backend/test/unit/parsePhoneNumber.test.js` [NEW]
  - `frontend/src/app/pages/services/vendorManagement/` (`create.jsx`, `edit.jsx`, `schema/vendorSchema.js`)
  - `frontend/src/app/pages/users/business/` (`create.jsx`, `edit.jsx`, `editBatch.jsx`, `schema/createShema.js`)
  - `frontend/src/app/pages/users/customer/` (`create.jsx`, `edit.jsx`, `schema/createShema.js`)
  - `frontend/src/app/pages/users/partner/` (`create.jsx`, `edit.jsx`, `editBatch.jsx`, `schema/createShema.js`)
  - `frontend/src/utils/phoneInput.js`
  - `frontend/src/utils/phoneInput.test.js`
- **Deskripsi Perubahan & Fungsi**:
  - Menambahkan fungsi `parsePhoneNumber` di `backend/src/utils/validation-data.js` beserta unit test `parsePhoneNumber.test.js`, dan menerapkannya pada controller `business`, `customer`, `customerPartner`, `partner`, `partnerApiBusiness`, serta `vendor` untuk menormalkan dan memvalidasi nomor telepon/HP sebelum disimpan.
  - Memperketat validasi & penyusunan nomor telepon di `frontend/src/utils/phoneInput.js` (`hasDuplicatedCountryCode` menolak input `628...` tanpa `+` ketika kode negara `+62` aktif agar tidak terjadi kode negara ganda `+6262...`, serta menambahkan `buildFullPhone`), lalu menerapkannya di seluruh form create/edit/batch Pelanggan, Mitra, Bisnis, dan Vendor.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul                                                                        | Dampak Utama                                                                                                                |
| ----- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| #614  | Optimistic Locking COA, Whitelist Settings & Error Write Keuangan            | Edit COA aman dari timpaan bersamaan (`__v`), pengaturan keuangan terlindungi whitelist, dan error tulis seragam.           |
| #615  | Sinkronisasi Status Pendaftaran dengan Tiket & Alat Recovery                 | Status pendaftaran otomatis selaras dengan progres tiket survei/instalasi, lengkap dengan alat recovery data historis.      |
| #612  | Normalisasi & Validasi Nomor Telepon Pelanggan, Mitra, Bisnis & Vendor       | Nomor telepon tersimpan dalam format baku tanpa kode negara ganda (`+6262...`) di backend maupun seluruh form frontend.     |

### Kemampuan Baru Pengguna/Admin

- Admin Developer dapat menjalankan alat recovery sinkronisasi status pendaftaran terhadap tiket survei/instalasi melalui **Recovery Tools** di Pengaturan Developer.
- Seluruh form input nomor telepon (Pelanggan, Mitra, Bisnis, Vendor) kini langsung menolak format ganda `628...` saat dial code `+62` dipilih dan menyusun nomor baku secara konsisten.

### Bug Fix / Solusi Masalah

- Mencegah dua admin menimpa perubahan COA secara bersamaan dengan mewajibkan optimistic locking `__v` pada `financeCoaUpdate` (`CoaDrawer.jsx`).
- Mencegah penyisipan field tak dikenal ke dokumen `finance_settings` melalui whitelist eksplisit di `financeSettings.controller.js`.
- Memperbaiki inkonsistensi status pendaftaran pelanggan yang tertinggal dari status tiket survei/instalasi aktifnya.

### Menu/Fitur Baru

- Opsi alat pemulihan data sinkronisasi status pendaftaran pada **Pengaturan > Developer > Recovery Tools**.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**:
  - **Optimistic Locking COA (`#614`)**: Setiap pembaruan akun COA melalui `CoaDrawer` menyertakan versi `__v` dokumen; bila data sudah diubah admin lain, server menolak dengan `409 Conflict`.
  - **Sinkronisasi Status Pendaftaran (`#615`)**: `computeSyncedRegistrationStatus` menentukan status pendaftaran berdasarkan tiket instalasi/survei yang aktif (tidak dibatalkan) tanpa menimpa status terminal manual.
- **Langkah Penggunaan (Tutorial)**:
  1. Untuk memperbaiki data pendaftaran historis yang statusnya belum sesuai tiket, buka **Pengaturan > Developer > Recovery Tools**, pilih alat sinkronisasi status pendaftaran, lalu jalankan pratinjau/eksekusi.
  2. Saat mengedit COA di **Keuangan > Bagan Akun (COA)**, jika muncul pesan konflik versi (`409`), muat ulang daftar/drawer COA sebelum menyimpan ulang.
