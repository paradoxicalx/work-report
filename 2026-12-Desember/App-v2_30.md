# 📝 Daily Work Report - Dedy S.N Putra (2026-12-30)

---

## 📅 Laporan Harian - 30 Desember 2026

---

## 🌿 Branch: `issue-671` — Penutupan Temuan Audit Keamanan & Logika T-6 s.d. T-11 (`telegram-api`, Whitelist Create, Kepemilikan Hapus Dokumen, Filter Datatable, Format Tanggal Ekspor & Sanitasi HTML Tiket)

### 📌 Informasi Issue

- **Nomor Issue**: #671
- **Judul Issue**: Penutupan Temuan Audit Keamanan & Logika T-6 s.d. T-11
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [2a37295b] - resolve #671 - 2026-12-30 15:29:04 *(hasil `rebase --squash` 18:57 dari 2 commit milik sendiri `34ad2e68` & `5eab7a35`; di-merge ke `master` 18:58:17)*

- **Komponen yang Berubah**:
  - `AGENTS.md`, `documentations/AUDIT_FITUR_2026-12-28.md`
  - `backend/src/config/privilege.json`
  - `backend/src/controllers/` (`business.controller.js`, `customer.controller.js`, `customerPartner.controller.js`, `files.controller.js`, `partner.controller.js`, `partnerApiBusiness.controller.js`)
  - `backend/src/utils/data-table.js`
  - `backend/test/integration/` (`createEntityWhitelist.test.js` [NEW], `dataTable.test.js`, `deleteDocumentOwnership.test.js` [NEW])
  - `frontend/` (`package.json`, `package-lock.json`, `src/utils/jsonExporter.js`, `src/utils/jsonExporter.test.js` [NEW], `src/utils/safeHtml.js` [NEW], `src/utils/safeHtml.test.jsx` [NEW])
  - `frontend/src/app/pages/tickets/` (`MessageUpdate.jsx`, `TicketDescription.jsx`, `TicketDetailDrawer.jsx`, `backbone/BackboneReport.jsx`, `components/PostIncidentReportModal.jsx`, `customer/CustomerReport.jsx`, `dismantle/DismantleReport.jsx`, `installation/InstallationReport.jsx`, `other/OtherReport.jsx`, `partner/PartnerReport.jsx`, `payment/PaymentReport.jsx`, `survey/SurveyReport.jsx`)
  - `partner-frontend/` (`package.json`, `package-lock.json`, `src/utils/jsonExporter.js`, `src/utils/jsonExporter.test.js` [NEW], `src/utils/safeHtml.js` [NEW], `src/utils/safeHtml.test.jsx` [NEW], serta `src/app/pages/tickets/` untuk `TicketDetailDrawer.jsx`, `BackboneReport.jsx`, `CustomerReport.jsx`, `DismantleReport.jsx`, `InstallationReport.jsx`, `OtherReport.jsx`, `PartnerReport.jsx`, `PaymentReport.jsx`, `SurveyReport.jsx`)
  - `telegram-api/src/routes.js`, `telegram-api/test/rebootRoute.test.js` [NEW]
- **Deskripsi Perubahan & Fungsi**:
  - **Proteksi rute `/reboot` `telegram-api` (temuan T-6)**: memasang middleware `authenticateAPI` pada rute `POST /reboot` di `telegram-api/src/routes.js` agar tidak dapat dipanggil tanpa autentikasi API key, beserta `rebootRoute.test.js`.
  - **Kepemilikan hapus berkas dokumen (temuan T-7)**: merombak `deleteCustomerDocument`, `deleteBusinessDocument`, `deletePartnerDocument`, dan `deleteTicketDocument` di `backend/src/controllers/files.controller.js` memakai `asyncHandler` untuk memverifikasi keberadaan dokumen di array `documents`/`files` milik entitas target dan menghapus referensi di database terlebih dahulu sebelum menghapus berkas fisik dari MinIO (mencegah penghapusan objek milik entitas lain pada bucket bersama), disertai `deleteDocumentOwnership.test.js`.
  - **Daftar-putih field pembuatan entitas (temuan T-8)**: menerapkan `pick(req.body, ...)` pada `createCustomer`, `createCustomerPartner`, `createPartner`, `createBusiness`, dan `createPartnerAppBusiness` agar field sensitif milik server (`wallet`, `wallet_history`, `pid`, `blacklist`, `reseller`, dsb.) tidak dapat disisipkan dari body request, disertai `createEntityWhitelist.test.js`.
  - **Pengelompokan filter `select` dan pencarian global di `data-table.js` (temuan T-9)**: memisahkan kelompok `$or` per kolom filter `select` maupun pencarian global lalu menggabungkannya dengan `$and` (`andClauses`), sehingga filter beberapa kolom `select` tidak saling melebar menjadi logika `OR` lintas kolom maupun memutasi `params.find` legacy; disertai pembaruan `dataTable.test.js`.
  - **Perbaikan tahun ekspor & escape HTML cetak tabel (temuan T-10)**: mengganti format tanggal hardcoded `'2025-MM-DD, HH:mm'` menjadi `'YYYY-MM-DD, HH:mm'` (`EXPORT_DATE_FORMAT`) serta menambahkan `escapeHtml` dan `buildPrintTableHtml` di `jsonExporter.js` (`frontend` & `partner-frontend`), beserta `jsonExporter.test.js`.
  - **Sanitasi HTML konten tiket (temuan T-11)**: menambahkan dependensi `dompurify` dan utilitas `safeHtml.js` (`sanitizeTicketHtml`, `parseSafeHtml` yang memblokir tag aktif seperti `<iframe>`, `<script>`, `<object>`, `<embed>`, `<form>`, `<style>` sambil mempertahankan `data-wo-ref`), lalu menerapkannya pada seluruh komponen deskripsi, komentar, dan laporan tiket di `frontend` & `partner-frontend`, beserta `safeHtml.test.jsx`.
  - Memperbarui status temuan T-6 s.d. T-11 pada `documentations/AUDIT_FITUR_2026-12-28.md` dan aturan terkait di `AGENTS.md`.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul | Dampak Utama |
| ----- | ----- | ------------ |
| #671  | Penutupan Temuan Audit T-6 s.d. T-11 | Seluruh temuan keamanan & logika prioritas Tinggi (T-6 s.d. T-11) tertutup di backend, `telegram-api`, `frontend`, dan `partner-frontend`. |

### Kemampuan Baru Pengguna/Admin

- Ekspor dan cetak tabel (`jsonExporter.js`) kini selalu menampilkan tahun aktual (`YYYY`) dan mengamankan teks sel/judul tabel dari injeksi HTML.

### Bug Fix / Solusi Masalah

- Menutup rute `POST /reboot` pada `telegram-api` yang sebelumnya terbuka tanpa autentikasi API key (T-6).
- Mencegah penghapusan dokumen/berkas MinIO milik pelanggan, bisnis, mitra, atau tiket lain melalui validasi kepemilikan dokumen sebelum hapus (T-7).
- Mencegah penyisipan field sensitif (`wallet`, `pid`, `blacklist`, `reseller`) saat membuat Pelanggan, Pelanggan Mitra, Mitra, atau Bisnis (T-8).
- Memperbaiki query filter multi-kolom `select` di `data-table.js` agar digabung dengan `AND` lintas kolom, bukan `OR` (T-9).
- Memperbaiki bug tahun ekspor data yang selalu tertulis `2025` (T-10) dan mensterilkan HTML aktif (`<script>`, `<iframe>`, dsb.) pada tampilan deskripsi/laporan tiket (T-11).

### Menu/Fitur Baru

- Tidak ada menu baru; penguatan keamanan dan perbaikan logika pada modul yang sudah ada.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**: Seluruh konten HTML tiket di `frontend` dan `partner-frontend` kini disaring melalui `parseSafeHtml` (`DOMPurify`), sementara ekspor/cetak tabel menggunakan `EXPORT_DATE_FORMAT = 'YYYY-MM-DD, HH:mm'` dan `escapeHtml`.
- **Langkah Penggunaan (Tutorial)**:
  1. Tinjau pembaruan status penyelesaian temuan audit T-6 hingga T-11 di [AUDIT_FITUR_2026-12-28.md](file:///home/dhedhy/Project/Dekasimal-V2/documentations/AUDIT_FITUR_2026-12-28.md).
  2. Gunakan tombol **Ekspor** atau **Cetak** pada tabel mana saja di dashboard untuk memverifikasi format tanggal tahun berjalan (`YYYY-MM-DD, HH:mm`).
