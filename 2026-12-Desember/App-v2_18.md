# 📝 Daily Work Report - Dedy S.N Putra (2026-12-18)

---

## 📅 Laporan Harian - 18 Desember 2026

---

## 🌿 Branch: `issue-641` — Integritas Stok, Keamanan & Metrik Modul Gudang (Warehouse Hardening)

### 📌 Informasi Issue

- **Nomor Issue**: #641
- **Judul Issue**: Integritas Stok, Keamanan & Metrik Modul Gudang (Warehouse Hardening)
- **Status Branch**: `Belum di-merge` *(sudah di-push ke `origin/issue-641`)*

### 📅 Rincian Commit

#### [f3fbac30] - resolve #641 - 2026-12-18 18:33:43

- **Komponen yang Berubah**:
  - `backend/scripts/repairWarehouseKeepAmount.js` [NEW]
  - `backend/src/controllers/warehouseItem.controller.js`
  - `backend/src/controllers/warehouseLocation.controller.js`
  - `backend/src/controllers/warehouseLogs.controller.js`
  - `backend/src/controllers/warehouseMutation.controller.js`
  - `backend/src/controllers/warehouseRequest.controller.js`
  - `backend/src/controllers/warehouseReturn.controller.js`
  - `backend/src/controllers/warehouseType.controller.js`
  - `backend/src/locales/en/translation.json`, `backend/src/locales/id/translation.json`
  - `backend/src/models/warehouseItem.model.js`
  - `backend/src/models/warehouseLogs.model.js`
  - `backend/src/models/warehouseMutation.model.js`
  - `backend/src/models/warehouseRequest.model.js`
  - `backend/src/services/notification.service.js`
  - `backend/src/services/ticket.service.js`
  - `backend/src/services/warehouseItem.service.js`
  - `backend/src/services/warehouseLocation.service.js`
  - `backend/src/services/warehouseLogs.service.js`
  - `backend/src/services/warehouseMutation.service.js`
  - `backend/src/services/warehouseReport.service.js`
  - `backend/src/services/warehouseRequest.service.js`
  - `backend/src/services/warehouseType.service.js`
  - `backend/test/integration/warehouseIntegritySecurityMetrics.test.js` [NEW]
  - `frontend/src/app/pages/warehouse/items/AddItemDrawer.jsx`
  - `frontend/src/app/pages/warehouse/items/itemList.jsx`
  - `frontend/src/i18n/locales/en/translations.json`, `frontend/src/i18n/locales/id/translations.json`
  - `telegram-apps/src/pages/warehouse/addItem.jsx`
- **Deskripsi Perubahan & Fungsi**:
  - **Integritas `keep_amount`**: menambahkan skrip audit/perbaikan `repairWarehouseKeepAmount.js` (mode bawaan dry-run, `--apply` untuk menulis, idempoten, update bersyarat pada `keep_amount` yang dibaca) yang menyelaraskan `keep_amount` dengan `-(barang dipegang teknisi + alokasi request aktif `waiting`/`ready`)`. Latar belakangnya: alur handover request sebelumnya mengurangi `keep_amount` dua kali sehingga tetap minus permanen setelah pemasangan atau pengembalian.
  - **Konkurensi & request gudang**: merombak `warehouseRequest.service.js` / `warehouseRequest.controller.js` dan `warehouseItem.service.js` agar take, allocate, deallocate, dan handover aman dari permintaan paralel (tidak menggandakan stok atau `brought_by`), menolak over-allocation, melakukan rollback batch bila item ke-2 gagal, serta menolak operasi pada request berstatus `cancel` dengan `409`. Update item kini menyusun operator MongoDB secara selektif dan memakai `runValidators`; pemasangan memakai kuantitas dari database (`findWarehouseItemForInstall`), menolak `ticket_id` tidak valid atau tiket yang sudah selesai; delete item yang sedang dibawa teknisi diblokir (`findWarehouseItemForDelete`).
  - **Keamanan**: mencegah *mass assignment* pada `warehouseItemLost`, update mutasi, dan lokasi; mengabaikan `req.body.find` / `populate` / `withDeleted` pada daftar request gudang (filter server dibangun dari `serverFilter`); seluruh pencarian regex memakai `escapeRegex` dengan batas panjang dan batas `limit`/`offset`; query dibatasi `pid: 'master'` dan menyembunyikan data soft-delete; log gudang menyaring `trace_location` (`sanitizeTraceLocation`, validasi koordinat).
  - **Lokasi & log**: daftar lokasi memakai satu agregasi untuk menghitung `canDelete` (menggantikan query per baris) dan status aktif (`ACTIVE_LOCATION_ITEM_STATUSES`) menghalangi hapus lokasi (`409`); soft-delete mencatat `deletedBy`; log audit batch, *recount* ke 0, dan penghitungan `countAvailableItemsByTypeIds` untuk daftar tipe.
  - **Metrik & notifikasi**: peringatan stok menipis kini memakai ambang `<= min_stock` dengan cooldown per tipe (`acquireLowStockAlertSlot`, Redis `SET NX EX` dengan cadangan memori, bawaan 1800 detik lewat `WAREHOUSE_LOW_STOCK_COOLDOWN_SECONDS`) dan pengiriman paralel `Promise.allSettled`; laporan Telegram gudang menampilkan item soft-deleted, meng-escape HTML, dan memuat kuantitas pergerakan.
  - **Performa**: menambahkan indeks pada `WarehouseItem`, `WarehouseLogs`, `WarehouseMutation`, dan `WarehouseRequest`, serta mengganti query berulang per baris pada daftar request dengan satu pencarian massal (`findMultipleWarehouseItemWithDeleted`).
  - **Frontend**: penyesuaian `AddItemDrawer.jsx`, `itemList.jsx` (web) dan `addItem.jsx` (Mini App) beserta terjemahan.
  - Menambahkan suite integration test `warehouseIntegritySecurityMetrics.test.js` (5 kelompok: siklus request→handover→install/return, konkurensi, proteksi delete & audit batch, keamanan, serta dashboard/low-stock/laporan Telegram).

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul | Dampak Utama |
| ----- | ----- | ------------ |
| #641  | Integritas Stok, Keamanan & Metrik Modul Gudang | Stok dan `keep_amount` konsisten walau ada permintaan paralel, endpoint gudang lebih tahan penyalahgunaan input, dan notifikasi stok menipis tidak membanjir. |

### Kemampuan Baru Pengguna/Admin

- Admin/DevOps dapat mengaudit dan memperbaiki `keep_amount` yang minus lewat `node scripts/repairWarehouseKeepAmount.js` (dry-run) dan `--apply`.
- Notifikasi stok menipis dikirim sekali per tipe dalam jendela cooldown (bawaan 30 menit), konsisten antara dashboard dan notifikasi.

### Bug Fix / Solusi Masalah

- Memperbaiki `keep_amount` yang tetap minus setelah alur request → handover → install/return akibat pengurangan ganda.
- Mencegah penggandaan stok atau `brought_by` pada take/allocate/deallocate/handover yang berjalan bersamaan, serta over-allocation.
- Menutup celah *mass assignment*, injeksi filter lewat `find`/`withDeleted`, dan regex tak aman pada pencarian gudang.
- Lokasi gudang yang masih memiliki barang berstatus aktif (`available`, `keep`, `repair`, `damaged`, `send`) tidak bisa dihapus.

### Menu/Fitur Baru

- Skrip audit `backend/scripts/repairWarehouseKeepAmount.js`.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**: `keep_amount` pada barang gudang seharusnya sama dengan `-(jumlah yang dipegang teknisi + alokasi request aktif)`. Skrip perbaikan menghitung ulang nilai tersebut untuk semua barang aktif dan hanya menulis dokumen yang menyimpang, dengan syarat nilai saat dibaca agar aman dari perubahan paralel.
- **Langkah Penggunaan (Tutorial)**:
  1. Pastikan `MONGODB_*` di `backend/.env` menunjuk database yang benar.
  2. Jalankan `node scripts/repairWarehouseKeepAmount.js` (dry-run) dan periksa daftar anomali.
  3. Bila sudah sesuai, jalankan `node scripts/repairWarehouseKeepAmount.js --apply`; menjalankannya ulang aman (idempoten).
