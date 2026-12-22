# 📝 Daily Work Report - Dedy S.N Putra (2026-12-22)

---

## 📅 Laporan Harian - 22 Desember 2026

---

## 🌿 Branch: `issue-647` — Tindak Lanjut Review Pelaporan Pajak Massal & Rentang Tanggal Faktur Bisnis Partner API

### 📌 Informasi Issue

- **Nomor Issue**: #647
- **Judul Issue**: Tindak Lanjut Review Pelaporan Pajak Massal & Rentang Tanggal Faktur Bisnis Partner API
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [44e6ed30] - resolve #647 - 2026-12-22 19:50:14 *(commit milik sendiri di atas commit `9b1123de` milik `Idham`; di-merge ke `master` 19:50:55)*

- **Komponen yang Berubah**:
  - `backend/src/controllers/invoiceTaxReport.controller.js`
  - `backend/src/controllers/partnerApiInvoice.controller.js`
  - `backend/src/controllers/taxReportBulk.controller.js`
  - `backend/src/locales/en/translation.json`, `backend/src/locales/id/translation.json`
  - `backend/src/routes/business.route.js`, `backend/src/routes/customer.route.js`, `backend/src/routes/financeInvoice.route.js`
  - `backend/src/services/taxReport.service.js`
  - `backend/test/integration/invoiceTaxReport.test.js`
  - `backend/test/integration/taxReportBulk.test.js`
  - `frontend/src/app/pages/users/components/InvoiceTaxReportDrawer.jsx`
  - `frontend/src/app/pages/users/components/TaxReportServicesCard.jsx`
  - `frontend/src/app/pages/users/taxReportBulk/OwnerCard.jsx`
  - `frontend/src/app/pages/users/taxReportBulk/OwnerInvoiceList.jsx`
  - `frontend/src/app/pages/users/taxReportBulk/bulkLogic.js`, `bulkLogic.test.js`
  - `frontend/src/app/pages/users/taxReportBulk/index.jsx`
- **Deskripsi Perubahan & Fungsi**:
  - Menambahkan validasi panjang ID (`isBoundedId`, maks. 64 karakter) pada `invoiceTaxReport.controller.js` dan `taxReportBulk.controller.js`.
  - Memperluas penegakan rentang tanggal pelaporan pajak pada `partnerApiInvoice.controller.js`: mengekstrak helper `assertIssuedWithinReportRange` dan menambahkan `findBusinessInvoiceReportRange` (`taxReport.service.js`) untuk memvalidasi pembuatan maupun perubahan tanggal faktur pelanggan bisnis internal terhadap rentang bulan pelaporan pajak (`beforeTaxReportStart` / `afterTaxReportEnd`).
  - Mengoptimalkan `taxReport.service.js`: berbagi hasil `reportedAuthIds` dan `preloadedLinkedIds` agar tidak di-query berulang, memetakan `authToDedicatedId` dan `buildServiceGroupClause` agar pengelompokan faktur layanan bisnis (`Dedicated` dan `RadAuth` tertaut) konsisten, serta merapikan proyeksi daftar faktur.
  - Memperbarui dokumentasi Swagger (`business.route.js`, `customer.route.js`, `financeInvoice.route.js`), UI pelaporan pajak (`InvoiceTaxReportDrawer.jsx`, `TaxReportServicesCard.jsx`, `taxReportBulk/*`), serta memperluas `invoiceTaxReport.test.js` dan `taxReportBulk.test.js`.

---

## 🌿 Branch: `issue-651` — Siklus Terima/Batal Mutasi Gudang, Ekspor CSV, Surat Jalan PDF, Pantauan Barang Mengendap & Valuasi Aset

### 📌 Informasi Issue

- **Nomor Issue**: #651
- **Judul Issue**: Siklus Terima/Batal Mutasi Gudang, Ekspor CSV, Surat Jalan PDF, Pantauan Barang Mengendap & Valuasi Aset
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [3615b133] - resolve #651 - 2026-12-22 18:24:06 *(di-merge ke `master` 18:24:54)*

- **Komponen yang Berubah**:
  - `backend/src/config/privilegeDictionary.json`
  - `backend/src/controllers/warehouseItem.controller.js`
  - `backend/src/controllers/warehouseLogs.controller.js`
  - `backend/src/controllers/warehouseMutation.controller.js`
  - `backend/src/controllers/warehouseReturn.controller.js`
  - `backend/src/controllers/warehouseType.controller.js`
  - `backend/src/locales/en/translation.json`, `backend/src/locales/id/translation.json`
  - `backend/src/models/warehouseMutation.model.js`
  - `backend/src/routes/warehouseItem.route.js`, `warehouseLogs.route.js`, `warehouseMutation.route.js`
  - `backend/src/services/warehouseItem.service.js`, `warehouseLogs.service.js`, `warehouseMutation.service.js`, `warehouseReport.service.js`, `warehouseReturn.service.js`, `warehouseType.service.js`
  - `backend/src/utils/csvExport.js` [NEW]
  - `backend/src/utils/data-table.js`, `backend/src/utils/telegram.js`
  - `backend/test/integration/warehouseMutationCustodyExport.test.js` [NEW]
  - `backend/test/unit/csvExport.test.js` [NEW]
  - `frontend/src/app/pages/dashboards/warehouse/components/AssetValuationCard.jsx` [NEW]
  - `frontend/src/app/pages/dashboards/warehouse/components/WarehouseKpiStrip.jsx`
  - `frontend/src/app/pages/dashboards/warehouse/index.jsx`
  - `frontend/src/app/pages/warehouse/history/index.jsx`
  - `frontend/src/app/pages/warehouse/items/allItems.jsx`
  - `frontend/src/app/pages/warehouse/mutation/detail.jsx`
  - `frontend/src/app/pages/warehouse/mutation/schema/columns.jsx`
  - `frontend/src/app/pages/warehouse/mutation/utils/mutationManifestPdf.js` [NEW], `mutationManifestPdf.test.js` [NEW]
  - `frontend/src/app/pages/warehouse/quickReport.jsx`
  - `frontend/src/app/pages/warehouse/return/index.jsx`, `utils.js`, `utils.test.js`
  - `frontend/src/i18n/locales/en/translations.json`, `frontend/src/i18n/locales/id/translations.json`
  - `frontend/src/utils/csvDownload.js` [NEW]
- **Deskripsi Perubahan & Fungsi**:
  - **Alur Mutasi Gudang (`in_transit`, `received`, `cancelled`)**: memperluas `warehouseMutation.model.js`, `warehouseMutation.service.js`, `warehouseMutation.controller.js`, dan `warehouseMutation.route.js` dengan endpoint terima mutasi (`receiveWarehouseMutation`) dan batal mutasi (`cancelWarehouseMutation`), filter status kompatibel dokumen lama, notifikasi Telegram/aplikasi saat mutasi diterima/dibatalkan, serta generator PDF Surat Jalan Mutasi di frontend (`mutationManifestPdf.js`, `mutation/detail.jsx`).
  - **Ekspor CSV aman & seragam**: membuat utilitas `csvExport.js` (dengan batas baris `CSV_MAX_ROWS` dan proteksi formula injection) di backend serta `csvDownload.js` di frontend, lalu menambahkan ekspor CSV pada daftar barang (`warehouseItem`), riwayat log (`warehouseLogs`), dan barang yang sedang dibawa teknisi (`warehouseReturnDeskExport`).
  - **Pantauan barang mengendap & laporan Telegram**: menambahkan deteksi barang mengendap melebihi `HELD_OVERDUE_DAYS` pada `warehouseReturn.service.js`, filter/tampilan overdue di halaman Pengembalian Barang (`warehouse/return/index.jsx`), serta ringkasan barang mengendap di laporan Telegram gudang (`warehouseReport.service.js` `collectOverdueHeldItems`).
  - **Valuasi aset & KPI Dashboard Gudang**: menambahkan agregasi valuasi aset per tipe/status di `warehouseType.service.js` & `warehouseType.controller.js`, kartu `AssetValuationCard.jsx`, serta pembaruan `WarehouseKpiStrip.jsx` dan `dashboards/warehouse/index.jsx`.
  - Menambahkan test `warehouseMutationCustodyExport.test.js`, `csvExport.test.js`, `mutationManifestPdf.test.js`, dan memperluas `return/utils.test.js`.

---

## 🌿 Branch: `issue-649` — Migrasi Satuan Uptime Laporan Bulanan RADIUS (`ms` → `detik`)

### 📌 Informasi Issue

- **Nomor Issue**: #649
- **Judul Issue**: Migrasi Satuan Uptime Laporan Bulanan RADIUS (`ms` → `detik`)
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [34619943] - resolve #649 - 2026-12-21 18:52:15 *(dikerjakan kemarin, disertakan atas permintaan user)*

- **Komponen yang Berubah**:
  - `backend/src/controllers/radiusAuthentication.controller.js`
  - `backend/src/locales/en/translation.json`, `backend/src/locales/id/translation.json`
  - `backend/src/routes/radiusAuthentication.route.js`
  - `backend/src/services/recovery.service.js`
  - `backend/test/unit/migrateMonthlyReportUptimeSeconds.test.js` [NEW]
  - `frontend/src/app/pages/network/radiusNonCustomer/detail.jsx`
  - `frontend/src/app/pages/services/broadband/detail.jsx`
  - `frontend/src/app/pages/settings/sections/developer/recoveryTools/recoveryRoutes.config.js`
  - `frontend/src/components/shared/AuthenticationCard.jsx`
  - `frontend/src/i18n/locales/en/translations.json`, `frontend/src/i18n/locales/id/translations.json`
  - `partner-frontend/src/app/pages/services/pppoe/view.jsx`
  - `partner-frontend/src/components/shared/AuthenticationCard.jsx`
- **Deskripsi Perubahan & Fungsi**:
  - Menambahkan alat recovery/migrasi idempoten `recoveryMonthlyReportUptimeSeconds` (`recoveryMonthlyReportUptimeSecondsData` di `recovery.service.js`, endpoint di `radiusAuthentication.route.js` & terdaftar di `recoveryRoutes.config.js`) untuk mengonversi nilai `monthly_report.<periode>.uptime` periode RADIUS V1 (`< 11-2026`) dari milidetik menjadi detik secara batch (`bulkWrite`) dengan mode `dryRun` dan konfirmasi `'RECOVERY'`.
  - Menyelaraskan pembacaan uptime di `frontend` (`broadband/detail.jsx`, `radiusNonCustomer/detail.jsx`, `AuthenticationCard.jsx`) dan `partner-frontend` (`pppoe/view.jsx`, `AuthenticationCard.jsx`) agar langsung memperlakukan `usage.uptime` sebagai detik (tanpa pembagian 1000 / parameter `isMs`).
  - Menambahkan unit test `migrateMonthlyReportUptimeSeconds.test.js` dan terjemahan ID/EN.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul | Dampak Utama |
| ----- | ----- | ------------ |
| #647  | Tindak Lanjut Review Pelaporan Pajak Massal & Partner API | Validasi tanggal terbit faktur bisnis Partner API terhadap rentang pelaporan pajak lebih ketat dan pengelompokan faktur layanan konsisten. |
| #651  | Siklus Mutasi Gudang, Ekspor CSV, Surat Jalan PDF & Valuasi Aset | Siklus mutasi gudang lengkap (terima/batal + Surat Jalan PDF), ekspor CSV aman tersedia di 3 modul gudang, dan barang mengendap terpantau. |
| #649  | Migrasi Satuan Uptime Laporan Bulanan RADIUS (`ms` → `detik`) | Satuan uptime `monthly_report` RADIUS seragam dalam detik di database maupun seluruh tampilan detail layanan web & partner. |

### Kemampuan Baru Pengguna/Admin

- Admin Gudang dapat mengonfirmasi penerimaan atau pembatalan mutasi, mencetak Surat Jalan PDF, mengekspor data ke CSV (Daftar Barang, Riwayat Log, Barang Dibawa Teknisi), serta memantau valuasi aset dan barang mengendap di teknisi.
- Admin Developer dapat menjalankan alat recovery migrasi satuan uptime `monthly_report` RADIUS periode V1 (`ms` → `detik`) melalui **Recovery Tools**.

### Bug Fix / Solusi Masalah

- Memperbaiki tampilan uptime laporan bulanan PPPoE/RADIUS agar tidak salah konversi antara data V1 (milidetik) dan V2 (detik).
- Mencegah faktur pelanggan bisnis internal di Partner API terbit atau diubah tanggalnya di luar rentang bulan pelaporan pajak yang telah ditetapkan.

### Menu/Fitur Baru

- Kartu **Valuasi Aset** (`AssetValuationCard`) pada Dashboard Gudang, tombol **Ekspor CSV** dan **Cetak Surat Jalan PDF** di modul Gudang.
- Opsi alat pemulihan data migrasi uptime `monthly_report` pada **Pengaturan > Developer > Recovery Tools**.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**: Modul **Mutasi & Gudang (`#651`)** kini melacak status pengiriman mutasi (`in_transit`, `received`, `cancelled`) dengan PDF Surat Jalan, sementara **Recovery Uptime RADIUS (`#649`)** menormalkan data uptime historis V1 sebelum November 2026 menjadi detik.
- **Langkah Penggunaan (Tutorial)**:
  1. Untuk mengelola mutasi, buka **Gudang > Mutasi**, pilih mutasi untuk mencetak **Surat Jalan PDF**, lalu klik **Terima** atau **Batalkan** sesuai kondisi fisik.
  2. Untuk menyelaraskan data uptime lama RADIUS, buka **Pengaturan > Developer > Recovery Tools**, jalankan **Dry Run** terlebih dahulu, lalu konfirmasi dengan `RECOVERY`.
