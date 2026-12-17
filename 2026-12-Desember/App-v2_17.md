# 📝 Daily Work Report - Dedy S.N Putra (2026-12-17)

---

## 📅 Laporan Harian - 17 Desember 2026

---

## 🌿 Branch: `issue-636` — Pengaman CLI Impor Pelanggan Mitra (Konfirmasi `--apply`, Presisi Angka Excel & Kegagalan Pengisian Kota)

### 📌 Informasi Issue

- **Nomor Issue**: #636
- **Judul Issue**: Pengaman CLI Impor Pelanggan Mitra (Konfirmasi `--apply`, Presisi Angka Excel & Kegagalan Pengisian Kota)
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [f9f2c340] - resolve #636 - 2026-12-17 21:15:11 *(commit milik sendiri di atas commit `777545ec` milik `Idham`; di-merge ke `master` 21:18:35)*

- **Komponen yang Berubah**:
  - `backend/scripts/importCustomerPartner.js`
  - `backend/scripts/lib/confirm.js` [NEW]
  - `backend/scripts/lib/customerPartnerImportRow.js`
  - `backend/scripts/lib/xlsxReader.js`
  - `backend/src/utils/update-customer-city.js`
  - `backend/test/unit/importCustomerPartnerCli.test.js` [NEW]
- **Deskripsi Perubahan & Fungsi**:
  - Menambahkan konfirmasi interaktif sebelum penulisan pada skrip `importCustomerPartner.js --apply` (`askConfirmation` di `lib/confirm.js`): menampilkan tujuan `host:port/database` (tanpa kredensial) dan meminta jawaban "ya"; tanpa terminal interaktif penulisan dibatalkan kecuali memakai opsi baru `--yes`. Konfirmasi dijalankan sebelum sinkron penghitung ID, dan laporan pemeriksaan tetap dibuat bila tidak dikonfirmasi.
  - Menambahkan pemeriksaan presisi angka Excel (`checkNumericPrecision`, `numericCols` dari `xlsxReader.js`): sel telepon/KTP/NPWP yang tersimpan sebagai angka lebih dari 15 digit ditandai galat karena digitnya sudah dibulatkan Excel.
  - Pengisian kota/provinsi setelah impor kini tidak membatalkan skrip bila gagal: kegagalan per kelompok dihitung dan ditampilkan sebagai peringatan, sehingga laporan (satu-satunya catatan ID yang dibuat) tetap tertulis. Perubahan kecil di `update-customer-city.js`.
  - Menambahkan unit test `importCustomerPartnerCli.test.js` (konfirmasi, `--yes`, tanpa TTY, presisi angka).

---

## 🌿 Branch: `issue-638` — Tindak Lanjut Review Fitur Impor Data (Developer Settings)

### 📌 Informasi Issue

- **Nomor Issue**: #638
- **Judul Issue**: Tindak Lanjut Review Fitur Impor Data (Developer Settings)
- **Status Branch**: `Belum di-merge`

### 📅 Rincian Commit

#### [f22eedb7] - resolve #638 - 2026-12-17 20:43:20 *(`commit --amend` oleh Anda di atas commit `66580f22` milik `Idham`; hanya perubahan Anda, yaitu selisih `66580f22..f22eedb7`, yang dilaporkan)*

- **Komponen yang Berubah**:
  - `AGENTS.md`
  - `backend/src/controllers/dataImport.controller.js`
  - `backend/src/locales/en/translation.json`, `backend/src/locales/id/translation.json`
  - `backend/src/routes/dataImport.route.js`
  - `backend/src/services/dataImport.service.js`
  - `backend/src/services/dataImport/customerPartnerImport.service.js`
  - `backend/src/utils/dataImport/customerPartnerRow.js`
  - `backend/src/utils/update-customer-city.js`
  - `backend/src/utils/xlsxReader.js`
  - `backend/test/integration/dataImportCustomerPartner.test.js`
  - `backend/test/integration/dataImportHistory.test.js` [NEW]
  - `backend/test/unit/dataImportCustomerPartnerRow.test.js`
  - `frontend/src/app/pages/network/oltOnt/utils/ontSyncJob.js`
  - `frontend/src/app/pages/settings/sections/developer/dataImport/DataImportTab.jsx`
  - `frontend/src/app/pages/settings/sections/developer/dataImport/utils.js`, `utils.test.js`
  - `frontend/src/utils/backgroundJob.js` [NEW]
  - `frontend/src/i18n/locales/en/translations.json`, `frontend/src/i18n/locales/id/translations.json`
- **Deskripsi Perubahan & Fungsi**:
  - Menambahkan `cleanupUploads` di `dataImport.controller.js` agar seluruh berkas unggahan sementara (`express-fileupload`, termasuk field kembar) selalu dihapus setelah pratinjau/impor, menyeragamkan bentuk respons (tanpa pembungkus `success: true`), dan merevisi dokumentasi Swagger.
  - Di `dataImport.service.js`: riwayat impor berstatus `running` yang melewati 2 jam ditandai `failed` (`STALE_RUNNING_MS`), kegagalan membuat riwayat dicatat `logger.error` dan dijawab `500`, catch kosong diganti log `debug`/`warn`, dan `created_by` di riwayat hanya memuat `name`.
  - Di `customerPartnerImport.service.js` / `customerPartnerRow.js` / `xlsxReader.js`: pemeriksaan presisi angka Excel (`checkNumericPrecision`, galat `numberPrecision`), pembatasan kolom yang dibaca untuk pembanding nama pelanggan POP, pemakaian ulang `knownMaxUsed` pada `checkCustomerIdCounter` untuk menghindari pemindaian ulang koleksi, serta ringkasan `counter` yang tidak lagi membocorkan field internal.
  - Frontend: mengekstrak polling job latar menjadi utilitas umum `backgroundJob.js` (`resolveBackgroundJob`) yang dipakai ulang oleh `ontSyncJob.js` dan Impor Data, menambahkan proteksi injeksi rumus Excel (awalan `'` pada sel berawalan `= + - @`) pada ekspor laporan, serta pesan galat `numberPrecision` di `DataImportTab.jsx`.
  - Menambahkan integration test `dataImportHistory.test.js` dan memperluas test impor/baris.

---

## 🌿 Branch: `issue-631` — Graph Trafik Bersama Banyak Layanan (Shared Traffic Target)

### 📌 Informasi Issue

- **Nomor Issue**: #631
- **Judul Issue**: Graph Trafik Bersama Banyak Layanan (Shared Traffic Target)
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [dcd914dc] - resolve #631 - 2026-12-17 15:30:36 *(hasil `rebase --squash` 19:41 dari 7 commit milik sendiri `7024954e` s.d. `3eb952e8`, 15:30–18:33; di-merge ke `master` 19:42:07)*

- **Komponen yang Berubah**:
  - `AGENTS.md`
  - `backend/scripts/migrateTrafficTargetServices.js` [NEW]
  - `backend/src/config/privilegeDictionary.json`
  - `backend/src/controllers/networkTraffic.controller.js`
  - `backend/src/locales/en/translation.json`, `backend/src/locales/id/translation.json`
  - `backend/src/models/networkTrafficTarget.model.js`
  - `backend/src/routes/networkTraffic.route.js`
  - `backend/src/services/networkTraffic.service.js`
  - `backend/src/utils/trafficTargetOwners.js` [NEW]
  - `backend/test/integration/trafficSharedTarget.lifecycle.test.js` [NEW]
  - `backend/test/integration/trafficSharedTarget.review.test.js` [NEW]
  - `backend/test/integration/trafficSharedTarget.test.js` [NEW]
  - `backend/test/integration/trafficSharedTarget.usage.test.js` [NEW]
  - `backend/test/integration/trafficTargetOwners.test.js` [NEW]
  - `backend/test/unit/trafficTargetOwners.test.js` [NEW]
  - `frontend/src/app/pages/network/traffic/index.jsx`
  - `frontend/src/app/pages/network/traffic/schema/columns.jsx`
  - `frontend/src/app/pages/network/traffic/utils/trafficUsage.js` [NEW]
  - `frontend/src/app/pages/network/traffic/utils/trafficUsage.test.js` [NEW]
  - `frontend/src/app/pages/services/components/AddServiceMonitoringDrawer.jsx`
  - `frontend/src/app/pages/services/components/ServiceTrafficMonitoring.jsx`
  - `frontend/src/app/pages/services/components/serviceInterfaceSelection.js` [NEW]
  - `frontend/src/app/pages/services/components/serviceInterfaceSelection.test.js` [NEW]
  - `frontend/src/components/shared/table/SelectedRowsActions.jsx`
  - `frontend/src/components/shared/table/rows.jsx`
  - `frontend/src/i18n/locales/en/translations.json`, `frontend/src/i18n/locales/id/translations.json`
- **Deskripsi Perubahan & Fungsi**:
  - Mengubah kepemilikan target trafik dari satu layanan (`service`) menjadi banyak layanan (`services[]`, dengan `service` sebagai cermin `services[0]`) pada `networkTrafficTarget.model.js`, dengan indeks multikey `services` dan helper atomik `addServiceOwner` / `removeServiceOwner` (`trafficTargetOwners.js`, pipeline update agregasi) yang aman dari balapan karena MongoDB standalone tanpa transaksi; `ownerServiceIds` dan `isTargetFree` menjaga kompatibilitas dokumen lama.
  - Memperluas `networkTraffic.service.js` / controller / route: satu graph (interface fisik) dapat dipakai banyak layanan Dedicated Internet / Data Akses, endpoint baru `DELETE /network-traffic/service/:serviceId/target/:targetId` untuk melepas tautan (graph dan file RRD hanya dihapus bila tidak dipakai perangkat maupun layanan lain), penghapusan berbasis pemilik, serta perbaikan hasil review (indeks unik, penautan bersamaan, pembaruan kepemilikan).
  - Menambahkan skrip migrasi `migrateTrafficTargetServices.js` untuk mengisi `services[]` pada target lama.
  - Frontend: form layanan dapat memilih interface yang sudah dipantau dan melepas tautan (`serviceInterfaceSelection.js`, `AddServiceMonitoringDrawer.jsx`, `ServiceTrafficMonitoring.jsx`), penanda graph dipakai layanan di halaman Trafik Monitor (`trafficUsage.js`, `columns.jsx`), pesan hapus bernama, serta laporan hasil hapus massal (`SelectedRowsActions.jsx`, `rows.jsx`).
  - Menambahkan 6 suite test baru untuk siklus hidup, review, penggunaan, dan kepemilikan target bersama, serta dokumentasi aturan di `AGENTS.md`.

---

## 🌿 Branch: `issue-633` — Catatan Penolakan Izin/Cuti di Detail Pengajuan Kehadiran

### 📌 Informasi Issue

- **Nomor Issue**: #633
- **Judul Issue**: Catatan Penolakan Izin/Cuti di Detail Pengajuan Kehadiran
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [db232cda] - resolve #633 - 2026-12-17 14:45:56 *(di-merge ke `master` 14:46:52)*

- **Komponen yang Berubah**:
  - `backend/src/services/attendance.service.js`
  - `backend/test/integration/attendanceRequestReview.test.js`
  - `frontend/src/app/pages/activities/components/AttendanceRequestDetailModal.jsx`
  - `frontend/src/i18n/locales/en/translations.json`, `frontend/src/i18n/locales/id/translations.json`
  - `partner-frontend/src/app/pages/activities/components/AttendanceRequestDetailModal.jsx`
  - `partner-frontend/src/i18n/locales/en/translations.json`, `partner-frontend/src/i18n/locales/id/translations.json`
  - `telegram-apps/src/components/RejectNote.jsx` [NEW]
  - `telegram-apps/src/pages/attendance/Absence.jsx`
  - `telegram-apps/src/pages/attendance/Permit.jsx`
- **Deskripsi Perubahan & Fungsi**:
  - Menampilkan catatan penolakan HRD pada hari izin/cuti yang ditolak di modal detail pengajuan (`AttendanceRequestDetailModal.jsx` di `frontend` dan `partner-frontend`), dan mengekstrak komponen `RejectNote` bersama di Mini App yang dipakai `Absence.jsx` dan `Permit.jsx`.
  - Pada `attendance.service.js`, log peninjauan hanya mencatat penanda boolean `hasRejection` (isi catatan adalah data pribadi dan tidak boleh masuk log); teks bantuan `rejectReasonHint` diperbarui, dan test `attendanceRequestReview.test.js` diperluas.

---

## 🌿 Branch: `issue-632` — Penegakan Periode Tutup Buku pada Pembatalan/Aktivasi Ulang Faktur

### 📌 Informasi Issue

- **Nomor Issue**: #632
- **Judul Issue**: Penegakan Periode Tutup Buku pada Pembatalan/Aktivasi Ulang Faktur
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [dfd67fe0] - resolve #632 - 2026-12-17 14:08:57 *(di-merge ke `master` 14:15:54)*

- **Komponen yang Berubah**:
  - `backend/src/controllers/financeInvoice.controller.js`
  - `backend/src/routes/financeInvoice.route.js`
  - `backend/src/routes/partnerApi.route.js`
  - `backend/src/services/dismantleClose.service.js`
  - `backend/src/services/financeInvoice.service.js`
  - `backend/src/utils/invoiceReasonInput.js`
  - `backend/test/integration/financeInvoice.cancel.test.js`
  - `backend/test/integration/financeInvoice.reactivate.test.js`
  - `backend/test/unit/invoiceReasonInput.test.js`
  - `frontend/src/app/pages/finance/invoices/detail.jsx`
- **Deskripsi Perubahan & Fungsi**:
  - `cancelInvoice` kini memeriksa periode Tutup Buku (`assertPeriodOpen`) memakai tanggal faktur yang dibaca dari database (hanya untuk faktur `unpaid`/`paid`), dengan aturan yang sama seperti `reactivateInvoice`; faktur di periode terkunci dijawab `422 PERIOD_LOCKED`, dan `reactivateInvoice` menolak faktur tanpa tanggal.
  - `dismantleClose.service.js` mencatat kegagalan `PERIOD_LOCKED` sebagai `warn` (kegagalan yang bisa diprediksi, tidak memicu alert) dan `error` untuk kasus lain.
  - Respons aktivasi ulang faktur diminimalkan (`invoice_id`, `status`, `total`, `date`) agar data pelanggan/mitra tidak ikut terkirim; validasi alasan (`invoiceReasonInput.js`) menghitung panjang setelah dipangkas dan memperlakukan alasan kosong sebagai tidak dikirim.
  - Memperbarui Swagger `financeInvoice.route.js` dan `partnerApi.route.js` (kode `422 PERIOD_LOCKED`), merapikan panggilan `reactivate` di `invoices/detail.jsx`, serta menambahkan test pembatalan, aktivasi ulang, dan input alasan.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul | Dampak Utama |
| ----- | ----- | ------------ |
| #636 | Pengaman CLI Impor Pelanggan Mitra | Impor lewat CLI tidak lagi menulis ke database tanpa konfirmasi, dan angka Excel yang sudah rusak presisinya terdeteksi. |
| #638 | Tindak Lanjut Review Fitur Impor Data | Impor Data di Pengaturan Developer lebih aman (berkas sementara dibersihkan, riwayat basi dipulihkan, polling job latar dipakai bersama). |
| #631 | Graph Trafik Bersama Banyak Layanan | Satu graph trafik dapat dipakai banyak layanan tanpa duplikasi, dengan penautan dan pelepasan yang aman dari balapan. |
| #633 | Catatan Penolakan Izin/Cuti | Karyawan dan HRD melihat alasan penolakan langsung di detail pengajuan. |
| #632 | Tutup Buku pada Pembatalan Faktur | Faktur di periode yang sudah ditutup tidak bisa dibatalkan, sehingga tidak berakhir tidak bisa diaktifkan lagi. |

### Kemampuan Baru Pengguna/Admin

- Admin dapat menautkan satu graph trafik ke beberapa layanan dan melepasnya per layanan; halaman Trafik Monitor menandai graph yang sedang dipakai layanan.
- Karyawan dan HRD melihat catatan penolakan izin/cuti di modal detail pengajuan dan di Mini App.
- Operator impor lewat CLI mendapat konfirmasi tujuan database sebelum data disimpan (atau memakai `--yes` untuk skrip tanpa pengawas).

### Bug Fix / Solusi Masalah

- Mencegah faktur di periode Tutup Buku dibatalkan lalu tidak bisa diaktifkan kembali (`PERIOD_LOCKED`).
- Mencegah berkas unggahan sementara menumpuk di `./temp` pada fitur Impor Data, dan riwayat impor yang terputus tampil "berjalan" selamanya.
- Menandai angka telepon/KTP/NPWP yang rusak karena presisi 15 digit Excel, serta mencegah rumus Excel tersusupi lewat nama pada laporan hasil impor.
- Kegagalan pengisian kota pelanggan hasil impor tidak lagi membatalkan skrip sebelum laporan ditulis.

### Menu/Fitur Baru

- Endpoint `DELETE /api/v1/network-traffic/service/:serviceId/target/:targetId` untuk melepas tautan layanan dari graph trafik.
- Opsi CLI `--yes` pada `scripts/importCustomerPartner.js`.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**: Target pemantauan trafik kini dapat dimiliki banyak layanan lewat `services[]`. Graph dan file RRD baru dihapus bila sudah tidak dipakai perangkat maupun layanan mana pun.
- **Langkah Penggunaan (Tutorial)**:
  1. Buka layanan Dedicated Internet atau Data Akses, lalu pada bagian Pemantauan Trafik pilih **Tambah Monitoring**.
  2. Pilih interface yang sudah dipantau agar dipakai bersama, atau buat graph baru.
  3. Untuk melepas, gunakan aksi lepas tautan pada layanan; halaman **Jaringan > Trafik Monitor** menampilkan penanda layanan yang memakai graph tersebut.
