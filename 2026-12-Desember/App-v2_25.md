# 📝 Daily Work Report - Dedy S.N Putra (2026-12-25)

---

## 📅 Laporan Harian - 25 Desember 2026

---

## 🌿 Branch: `issue-664` — Perbaikan QR/Koneksi Baileys, Hapus Draft Payroll Run & Filter Kanal iPaymu

### 📌 Informasi Issue

- **Nomor Issue**: #664
- **Judul Issue**: Perbaikan QR/Koneksi Baileys, Hapus Draft Payroll Run & Filter Kanal iPaymu
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [9fb928d0] - resolve #664 - 2026-12-25 18:08:24 *(di-merge ke `master` 18:08:56)*

- **Komponen yang Berubah**:
  - `backend/src/config/ipaymuChannels.json`, `backend/src/services/paymentGateways/ipaymu.gateway.js`
  - `backend/src/config/privilegeDictionary.json`, `frontend/src/constants/privilegeDescriptions.*.json`
  - `backend/src/controllers/baileysAccount.controller.js`, `backend/src/services/baileysControl.service.js`, `backend/src/sockets/baileysAccount.controller.js`, `backend/src/sockets/socket-io.js`
  - `backend/src/controllers/payrollRun.controller.js`, `backend/src/routes/payrollRun.route.js`, `backend/src/services/payrollRun.service.js`
  - `backend/src/middlewares/logger.middleware.js`, `backend/test/unit/loggerSanitizer.test.js`
  - `backend/src/locales/en/translation.json`, `backend/src/locales/id/translation.json`
  - `backend/test/integration/baileysAccount.socket.test.js` [NEW], `ipaymuGateway.channels.test.js` [NEW], `payrollRun.workflow.test.js` [NEW]
  - `baileys-api/src/controllers/internal.controller.js`, `baileys-api/src/services/` (`authStatePersister.js`, `authStateStore.js`, `disconnectPolicy.js`, `sessionManager.service.js`)
  - `baileys-api/test/` (`authStatePersister.test.js`, `disconnectPolicy.test.js`, `sessionQrGuard.test.js` [NEW])
  - `frontend/src/app/contexts/` (`auth/Provider.jsx`, `socket/Provider.jsx`), `frontend/src/utils/` (`axios.js`, `jwt.js`)
  - `frontend/src/app/pages/customerService/baileysAccount/` (`components/ConnectAccountModal.jsx`, `utils/connectSubscription.js` [NEW], `utils/connectSubscription.test.js` [NEW])
  - `frontend/src/app/pages/finance/payroll/runs/` (`index.jsx`, `RunDetailDrawer.jsx`, `schema/columns.jsx`, `schema/columns.test.jsx` [NEW])
  - `frontend/src/i18n/locales/en/translations.json`, `frontend/src/i18n/locales/id/translations.json`
- **Deskripsi Perubahan & Fungsi**:
  - **Koneksi & QR Baileys**: memperbaiki `sessionManager.service.js` dan `disconnectPolicy.js` di `baileys-api` agar memiliki guard QR (`getPendingQr`, hentikan reconnect loop saat *QR refs attempts ended* bila belum pernah terhubung dengan pesan `QR_TIMEOUT_MESSAGE`), serta perbaikan `authStatePersister.js` dan `internal.controller.js`. Di backend & frontend, menambahkan `authorizeBaileysSubscribe` (superadmin, `allowed_admins`, atau privilege `baileysAccount.changeStatus`), ack callback pada `baileys:subscribe`, utilitas `connectSubscription.js` (`authenticateSocket`, `extractCachedQr`) pada `ConnectAccountModal.jsx`, serta perbaikan auth socket & JWT.
  - **Hapus Draft Payroll Run**: menambahkan endpoint `DELETE /payroll/run/delete/:run_id` (`deletePayrollRunHandler`, `deletePayrollRun` dengan klaim atomik `findOneAndDelete` khusus status `draft` non-V1 dan tanpa slip `paid`/`ledger_ref_key`, hard delete beserta slip-nya agar periode dapat digenerate ulang bersih) serta tombol & dialog konfirmasi hapus di `payroll/runs/` (`index.jsx`, `RunDetailDrawer.jsx`, `columns.jsx`).
  - **Kanal iPaymu**: memperbarui `ipaymu.gateway.js` (`cache key v2`) & `ipaymuChannels.json` agar kanal aktif yang sedang offline/maintenance (seperti VA BCA) tetap tampil dengan `healthStatus` di panel admin, sementara jalur publik (`getChannels`) hanya menampilkan kanal yang `healthStatus === 'online'`.
  - Menambahkan 6 suite test baru (`baileysAccount.socket.test.js`, `ipaymuGateway.channels.test.js`, `payrollRun.workflow.test.js`, `sessionQrGuard.test.js`, `connectSubscription.test.js`, `columns.test.jsx`) dan pembaruan `loggerSanitizer.test.js`.

---

## 🌿 Branch: `issue-662` — Normalisasi Input Kosong Enum/ObjectId, Edit Lembur Slip Payroll & Status Kehadiran

### 📌 Informasi Issue

- **Nomor Issue**: #662
- **Judul Issue**: Normalisasi Input Kosong Enum/ObjectId, Edit Lembur Slip Payroll & Status Kehadiran
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [04fb8352] - resolve #662 - 2026-12-25 12:07:28 *(hasil `rebase --squash` dari 2 commit milik sendiri `26eccb05` & `6bcde058`; di-merge ke `master` 12:49:41)*

- **Komponen yang Berubah**:
  - `backend/src/utils/lineItemInput.js` [NEW], `backend/src/utils/validation-data.js`, `backend/src/utils/payroll-error.js`
  - `backend/src/controllers/` (`attendance`, `customerQuotation`, `customerSO`, `financeRecurring`, `financeRegulatoryObligation`, `financeTransaction`, `hotspotVoucher`, `payrollSettings`, `payrollSlip`, `productBroadband`, `productDataAccess`, `productDedicatedInternet`, `purchaseOrder`, `radiusProfile`, `ticket`, `vendor`, `waBroadcast`)
  - `backend/src/services/` (`networkLatency.service.js`, `networkTraffic.service.js`, `payrollAttendance.service.js`, `payrollSlip.service.js`, `scheduler.service.js`, `waBroadcast.service.js`)
  - `backend/test/integration/` (`attendanceMonthlySummary.status.test.js` [NEW], `emptyEnumObjectIdAudit.test.js` [NEW], `payrollAttendance.status.test.js` [NEW], `payrollSlip.overtimeEdit.test.js` [NEW], `quotationManualLineItem.test.js` [NEW])
  - `backend/test/unit/` (`emptyInputSanitization.test.js` [NEW], `lineItemInput.test.js` [NEW])
  - `frontend/src/app/pages/activities/attendance/index.jsx`, `frontend/src/utils/attendanceExcelExporter.js`
  - `frontend/src/app/pages/finance/payroll/slips/SlipDetailDrawer.jsx`
  - `frontend/src/app/pages/services/purchaseOrder/` (`create.jsx`, `edit.jsx`), `users/customerSalesOrder/` (`create.jsx`, `edit.jsx`), `users/quotation/create.jsx`
  - `frontend/src/components/shared/form/FormInput.jsx`
- **Deskripsi Perubahan & Fungsi**:
  - **Audit & sanitasi input kosong (`emptyToUndefined` & `normalizeLineItem`)**: membuat utilitas `lineItemInput.js` dan menerapkannya pada seluruh controller/service terkait (Quotation, Customer SO, Vendor PO, Produk Broadband/Data Akses/Dedicated, Profil RADIUS, Ticket, Voucher Hotspot, WA Broadcast, Network Latency, Keuangan, dsb.) serta form frontend agar string kosong (`''`) pada field opsional bertipe `enum` atau `ObjectId` tidak memicu `CastError` atau `ValidationError` Mongoose saat menyimpan/memperbarui data.
  - **Edit nominal lembur pada slip `draft`**: memperluas `payrollSlip.service.js` (`overtime_amount` -> memperbarui `overtime.total_amount` dan `gross_salary` selagi slip berstatus `draft`), `payroll-error.js`, dan `SlipDetailDrawer.jsx` di frontend.
  - **Akurasi status izin/cuti pada kehadiran**: memperbarui `attendance.controller.js` dan `payrollAttendance.service.js` (serta `attendance/index.jsx` & `attendanceExcelExporter.js`) agar matriks kehadiran bulanan dan perhitungan payroll hanya menghitung pengajuan izin/cuti yang berstatus `accepted`, sehingga pengajuan `wait`/`rejected` tidak menutupi `accepted` di tanggal yang sama.
  - Menambahkan 7 suite unit & integration test baru untuk audit input kosong, status kehadiran, edit lembur slip, dan item baris manual.

---

## 🌿 Branch: `issue-656` — Pemantapan Layanan, Preview & UI Faktur Berulang (Recurring Invoice)

### 📌 Informasi Issue

- **Nomor Issue**: #656
- **Judul Issue**: Pemantapan Layanan, Preview & UI Faktur Berulang (Recurring Invoice)
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [86f236d9] - resolve #656 - 2026-12-25 19:48:00 *(commit milik sendiri di atas commit `665b42d5` milik `Idham`; di-merge ke `master` 12:48:33)*

- **Komponen yang Berubah**:
  - `backend/src/models/financeInvoice.model.js`
  - `backend/src/routes/financeInvoiceRecurring.route.js`
  - `backend/src/services/financeInvoiceRecurring.service.js`, `financeInvoiceRecurringRun.service.js`
  - `backend/test/integration/financeInvoiceRecurring.extras.test.js`, `financeInvoiceRecurring.service.test.js`
  - `frontend/src/app/pages/customers/components/CustomerRecurringInvoicesTab.jsx`
  - `frontend/src/app/pages/finance/invoiceRecurring/` (`InvoiceRecurringDrawer.jsx`, `RecurringInvoicePreviewModal.jsx`, `RecurringPreview.jsx`, `detail.jsx`, `schema/columns.jsx`, `schema/invoiceRecurringSchema.js`, `utils.js`, `utils.test.js`)
  - `frontend/src/components/shared/table/rows.jsx`
  - `frontend/src/i18n/locales/en/translations.json`, `frontend/src/i18n/locales/id/translations.json`
- **Deskripsi Perubahan & Fungsi**:
  - Menambahkan indeks komposit `{ recurring_invoice: 1, recurring_month: -1 }` (sparse) pada `FinanceInvoiceSchema` untuk pencarian faktur terakhir per jadwal Faktur Berulang tanpa sort di memori.
  - Memperkuat `financeInvoiceRecurring.service.js` dan `financeInvoiceRecurringRun.service.js`: menjaga pengecekan `hasProcessedMonth` saat `start_month` diubah, menambahkan `try-catch` dengan logging terstruktur dan error yang aman pada operasi `preview`/`update`, serta merapikan proyeksi `DETAIL_FIELDS` (`__v` untuk optimistic locking).
  - Menyempurnakan tampilan & validasi Faktur Berulang di frontend (`InvoiceRecurringDrawer.jsx`, `detail.jsx`, `CustomerRecurringInvoicesTab.jsx`, `RecurringPreview.jsx`, `RecurringInvoicePreviewModal.jsx`, `columns.jsx`, `invoiceRecurringSchema.js`, `utils.js`) beserta penambahan kasus uji di `utils.test.js`, `financeInvoiceRecurring.extras.test.js`, dan `financeInvoiceRecurring.service.test.js`.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul | Dampak Utama |
| ----- | ----- | ------------ |
| #664  | Perbaikan Baileys QR/Socket, Hapus Draft Payroll Run & Kanal iPaymu | Pairing QR WhatsApp Baileys stabil (tidak loop QR tanpa henti), draft payroll run bisa dihapus bersih, dan status kanal iPaymu akurat. |
| #662  | Normalisasi Input Kosong Enum/ObjectId, Edit Lembur & Kehadiran | Menghilangkan `CastError`/`ValidationError` akibat string kosong di banyak modul, nominal lembur slip `draft` dapat diedit, dan izin/cuti hadir akurat. |
| #656  | Pemantapan Layanan, Preview & UI Faktur Berulang | Pencarian faktur terakhir berulang lebih cepat (berindeks), penanganan error/optimistic lock lebih solid, dan UI Faktur Berulang lebih rapi. |

### Kemampuan Baru Pengguna/Admin

- Admin Payroll dapat menghapus `PayrollRun` yang masih berstatus `draft` (beserta seluruh slip di dalamnya) langsung dari daftar atau detail run agar periode dapat digenerate ulang bersih.
- Admin Payroll dapat mengubah nominal lembur (`overtime_amount`) pada slip gaji berstatus `draft` di `SlipDetailDrawer`.
- Admin dapat melihat badge status kesehatan kanal iPaymu di panel pengaturan sambil tetap menyembunyikan kanal yang sedang offline dari jalur pembayaran publik.

### Bug Fix / Solusi Masalah

- Mengatasi loop pembuatan kode QR Baileys tanpa henti saat QR kedaluwarsa sebelum dipindai, serta memperbaiki otorisasi & langganan socket `baileys:subscribe`.
- Mencegah `CastError` / `ValidationError` Mongoose ketika field opsional `enum` atau `ObjectId` (item manual Quotation/SO/PO, WA Broadcast, Latency, dsb.) dikirim sebagai string kosong.
- Memastikan hanya izin/cuti berstatus `accepted` yang dihitung pada rekap kehadiran bulanan & payroll agar pengajuan `wait`/`rejected` tidak menutupi izin yang sudah disetujui.

### Menu/Fitur Baru

- Endpoint `DELETE /api/v1/payroll/run/delete/:run_id` dan aksi hapus draft pada halaman **Keuangan > Payroll > Run**.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**:
  - **Hapus Draft Payroll Run (`#664`)**: Run penggajian yang masih berstatus `draft` (belum diajukan/dibayar) dapat dihapus keras beserta slipnya melalui klaim atomik sehingga admin bisa memperbaiki data kehadiran dan menggenerate ulang periode yang sama.
  - **Edit Lembur Slip Draft (`#662`)**: Nominal lembur pada slip berstatus `draft` dapat disesuaikan langsung tanpa memengaruhi `overtime.total_hours`.
- **Langkah Penggunaan (Tutorial)**:
  1. Buka **Keuangan > Payroll > Run**, pilih run berstatus **Draft**, lalu klik tombol **Hapus** dan konfirmasi bila ingin mengulang generate periode tersebut.
  2. Untuk menyesuaikan lembur sebelum diajukan, buka detail slip berstatus **Draft**, ubah nominal lembur di `SlipDetailDrawer`, lalu simpan.
