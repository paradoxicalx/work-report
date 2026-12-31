# 📝 Daily Work Report - Dedy S.N Putra (2026-12-31)

---

## 📅 Laporan Harian - 31 Desember 2026

---

## 🌿 Branch: `issue-679` — Dukungan Bulan Lampau pada Faktur Berulang (Terbitkan Seketika / Lewati) & Pemindahan Sakelar Auto-Prorata ke Special Settings

### 📌 Informasi Issue

- **Nomor Issue**: #679
- **Judul Issue**: Dukungan Bulan Lampau pada Faktur Berulang & Pemindahan Sakelar Auto-Prorata ke Special Settings
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [8d641898] - resolve #679 - 2026-12-31 19:50:00 *(di-merge ke `master` 21:01:00)*

- **Komponen yang Berubah**:
  - `backend/src/controllers/financeInvoiceRecurring.controller.js`
  - `backend/src/locales/en/translation.json`, `backend/src/locales/id/translation.json`
  - `backend/src/models/financeInvoiceRecurring.model.js`
  - `backend/src/routes/financeInvoiceRecurring.route.js`
  - `backend/src/services/financeInvoiceRecurring.service.js`
  - `backend/src/services/financeInvoiceRecurringRun.service.js`
  - `backend/src/utils/invoiceRecurringInput.js`, `invoiceRecurringSchedule.js`
  - `backend/test/integration/` (`financeInvoiceRecurring.controller.test.js`, `financeInvoiceRecurring.service.test.js`)
  - `backend/test/unit/` (`invoiceRecurringInput.test.js`, `invoiceRecurringSchedule.test.js`)
  - `frontend/src/app/pages/finance/invoiceRecurring/` (`InvoiceRecurringDrawer.jsx`, `MonthYearPicker.jsx` [NEW], `PastMonthsConfirmModal.jsx` [NEW], `RecurringMonthCards.test.jsx`, `RecurringPreview.jsx`, `schema/invoiceRecurringSchema.js`, `utils.js`, `utils.test.js`)
  - `frontend/src/app/pages/settings/sections/developer/` (`OtherTab.jsx`, `OtherTab.test.jsx`, `otherTabUtils.js`, `SpecialSettingsTab.jsx`, `SpecialSettingsTab.test.jsx` [NEW], `specialSettingsUtils.js` [NEW])
  - `frontend/src/i18n/locales/en/translations.json`, `frontend/src/i18n/locales/id/translations.json`
- **Deskripsi Perubahan & Fungsi**:
  - **Dukungan bulan lampau pada Faktur Berulang**: menghapus pembatasan `start_month` harus bulan berjalan/mendatang sehingga admin dapat menjadwalkan rentang yang mencakup bulan sudah terlewat (`< bulan berjalan WIB`). Menambahkan opsi aksi penanganan bulan lampau pada payload create/update (`issue_past` untuk menerbitkan seketika dengan tanggal terbit dan jatuh tempo hari ini WIB — event riwayat `issue_past` di `financeInvoiceRecurring.model.js`, atau melewati bulan lampau dengan alasan `past_month_skipped`), serta memastikan `isAccountBilledElsewhere` mengecualikan faktur jadwal itu sendiri dan yang dibatalkan.
  - **UI pemilih bulan/tahun & konfirmasi bulan lampau**: menambahkan komponen `MonthYearPicker.jsx` (pemilih bulan + tahun 2000 s.d. tahun berjalan + 20 tanpa batas bulan berjalan), `PastMonthsConfirmModal.jsx` (dialog pilihan *terbitkan seketika*, *lewati bulan lampau*, atau *batal*), penandaan `is_past` pada pratinjau `RecurringPreview.jsx`, serta pembaruan `InvoiceRecurringDrawer.jsx` dan `utils.js`.
  - **Penataan sakelar Auto-Prorata**: memindahkan sakelar `auto_prorata_on_payment_enabled` beserta utilitasnya dari `OtherTab.jsx` / `otherTabUtils.js` ke `SpecialSettingsTab.jsx` (`specialSettingsUtils.js`), lengkap dengan unit test `SpecialSettingsTab.test.jsx`.
  - Memperbarui Swagger `financeInvoiceRecurring.route.js`, terjemahan ID/EN, serta memperluas test controller, service, utilitas backend & frontend.

---

## 🌿 Branch: `issue-677` — Sakelar Pengaturan Auto-Prorata Saat Pembayaran Membuka Isolir

### 📌 Informasi Issue

- **Nomor Issue**: #677
- **Judul Issue**: Sakelar Pengaturan Auto-Prorata Saat Pembayaran Membuka Isolir
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [92a950d1] - resolve #677 - 2026-12-31 15:28:14 *(di-merge ke `master` 17:51:35)*

- **Komponen yang Berubah**:
  - `backend/src/services/invoiceFreeze.service.js`
  - `backend/src/services/option.service.js`
  - `backend/src/services/settingsBackup.registry.js`
  - `backend/test/integration/invoiceFreeze.test.js`
  - `frontend/src/app/pages/settings/sections/developer/OtherTab.jsx`
  - `frontend/src/app/pages/settings/sections/developer/OtherTab.test.jsx` [NEW]
  - `frontend/src/app/pages/settings/sections/developer/otherTabUtils.js` [NEW]
  - `frontend/src/i18n/locales/en/translations.json`, `frontend/src/i18n/locales/id/translations.json`
- **Deskripsi Perubahan & Fungsi**:
  - Menambahkan pengaturan `system_settings.auto_prorata_on_payment_enabled` (`option.service.js` dan `settingsBackup.registry.js`) beserta helper `isAutoProrataOnPaymentEnabled` di `invoiceFreeze.service.js` untuk mengendalikan pembuatan otomatis tagihan prorata sisa bulan saat pembayaran membuka isolir akun broadband (bawaan aktif bila belum pernah disetel; hanya `false`/`'false'` yang menonaktifkan).
  - Menambahkan sakelar UI pengaturan tersebut beserta test (`OtherTab.jsx`, `otherTabUtils.js`, `OtherTab.test.jsx`), terjemahan ID/EN, serta kasus uji integrasi pada `invoiceFreeze.test.js`.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul | Dampak Utama |
| ----- | ----- | ------------ |
| #679  | Dukungan Bulan Lampau Faktur Berulang & Pemindahan Sakelar Auto-Prorata | Jadwal Faktur Berulang kini dapat dimulai dari bulan yang sudah terlewat dengan pilihan terbit seketika atau lewati, dan sakelar auto-prorata tertata di Special Settings. |
| #677  | Sakelar Pengaturan Auto-Prorata Saat Pembayaran Membuka Isolir | Admin Developer dapat menonaktifkan atau mengaktifkan pembuatan tagihan prorata otomatis ketika pembayaran membuka isolir akun broadband. |

### Kemampuan Baru Pengguna/Admin

- Admin Keuangan dapat memilih bulan mulai di masa lalu pada form **Faktur Berulang** (`MonthYearPicker`) dan memilih langsung lewat modal konfirmasi apakah bulan yang sudah lewat ingin **diterbitkan seketika** (tanggal terbit & jatuh tempo hari ini) atau **dilewati**.
- Admin Developer dapat mengatur sakelar **Auto-Prorata Saat Buka Isolir** (`auto_prorata_on_payment_enabled`) pada tab **Pengaturan > Developer > Special Settings** (termasuk ikut dalam backup/restore pengaturan).

### Bug Fix / Solusi Masalah

- Memastikan `isAccountBilledElsewhere` pada Faktur Berulang tidak menganggap faktur yang diterbitkan oleh jadwal itu sendiri (atau faktur yang dibatalkan) sebagai duplikat.

### Menu/Fitur Baru

- Modal konfirmasi bulan lampau (`PastMonthsConfirmModal`) & pemilih bulan-tahun (`MonthYearPicker`) pada **Keuangan > Faktur Berulang**.
- Pengaturan `auto_prorata_on_payment_enabled` pada **Pengaturan > Developer > Special Settings**.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**:
  - **Bulan Lampau Faktur Berulang (`#679`)**: Saat membuat atau mengubah jadwal Faktur Berulang dengan `start_month` sebelum bulan berjalan, `PastMonthsConfirmModal` menanyakan apakah bulan-bulan lampau akan diterbitkan sekaligus hari ini (`issue_past`) atau dilewati.
  - **Sakelar Auto-Prorata (`#677` & `#679`)**: Mengontrol apakah `invoiceFreeze.service.js` otomatis membuat tagihan prorata sisa bulan saat pembayaran membuka isolir broadband (bawaan aktif).
- **Langkah Penggunaan (Tutorial)**:
  1. Buka **Keuangan > Faktur Berulang**, buat/ubah jadwal, pilih bulan mulai di masa lalu lewat `MonthYearPicker`, lalu pilih **Terbitkan Seketika** atau **Lewati** pada modal konfirmasi saat menyimpan.
  2. Untuk mengatur tagihan prorata otomatis saat buka isolir, buka **Pengaturan > Developer > Special Settings**, ubah sakelar `auto_prorata_on_payment_enabled`, lalu simpan.
