# 📝 Daily Work Report - Dedy S.N Putra (2027-01-02)

---

## 📅 Laporan Harian - 2 Januari 2027

---

## 🌿 Branch: `issue-682` — Ketahanan Posting Ledger Payroll (Validasi & Auto-Rollback), Sanitasi Profil & Penyelarasan UI Payroll

### 📌 Informasi Issue

- **Nomor Issue**: #682
- **Judul Issue**: Ketahanan Posting Ledger Payroll (Validasi & Auto-Rollback), Sanitasi Profil & Penyelarasan UI Payroll
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [ec2ad6a9] - resolve #682 - 2027-01-02 20:43:57 *(di-merge ke `master` 20:45:48)*

- **Komponen yang Berubah**:
  - `backend/src/controllers/` (`employeePayrollProfile.controller.js`, `payrollSettings.controller.js`, `payrollSlip.controller.js`)
  - `backend/src/locales/en/translation.json`, `backend/src/locales/id/translation.json`
  - `backend/src/models/` (`employeePayrollProfile.model.js`, `payrollRun.model.js`, `payrollSettings.model.js`)
  - `backend/src/services/` (`financeLedger.service.js`, `payrollAttendance.service.js`, `payrollCalculation.service.js`, `payrollLedger.service.js`, `payrollMigration.service.js`, `payrollRun.service.js`, `payrollSettings.service.js`, `payrollSlip.service.js`, `ticket.service.js`)
  - `backend/src/utils/payroll-error.js`
  - `backend/test/integration/` (`payrollAttendance.status.test.js`, `payrollRun.workflow.test.js`, `payrollSlip.overtimeEdit.test.js`), `backend/test/unit/payrollCalculation.test.js`
  - `frontend/src/app/pages/finance/payroll/` (`runs/GenerateRunDrawer.jsx`, `runs/PaymentReport.jsx`, `runs/PostRunModal.jsx`, `runs/RunDetailDrawer.jsx`, `runs/index.jsx`, `slips/MySlipsTabContent.jsx`, `slips/PayrollSlipDocument.jsx`, `slips/SlipDetailDrawer.jsx`)
  - `frontend/src/app/pages/users/components/PayrollProfileTabContent.jsx`
  - `frontend/src/i18n/locales/en/translations.json`, `frontend/src/i18n/locales/id/translations.json`
  - `partner-frontend/src/app/pages/finance/payroll/slips/` (`MySlipsTabContent.jsx`, `PayrollSlipDocument.jsx`, `SlipDetailDrawer.jsx`), `users/components/PayrollProfileTabContent.jsx`, serta `i18n/locales/` (`en`, `id`)
- **Deskripsi Perubahan & Fungsi**:
  - **Ketahanan posting ledger payroll (`payrollLedger.service.js`, `payrollRun.service.js`)**: memvalidasi keseimbangan debit/kredit dan kepastian integer tak-negatif seluruh komponen slip sebelum memotong saldo kas (mencegah mutasi kas terlanjur tercatat bila jurnal ditolak `pre('validate')`), serta menambahkan **auto-rollback** (`reverseByRefKey`) apabila penyimpanan jurnal gagal setelah mutasi kas berhasil.
  - **Validasi profil & pengaturan payroll (`employeePayrollProfile.controller.js`, `employeePayrollProfile.model.js`, `payrollSettings.model.js`)**: memisahkan field teks rekening (`BANK_TEXT_FIELDS` mempertahankan `''` agar rekening dapat dikosongkan) dan field numerik (`NUMERIC_PROFILE_FIELDS` menolak angka tidak valid/negatif dengan `400` dan batas `min: 0` di skema), serta menambahkan batas `min` pada pembagi jam lembur dan jam kerja standar di `payrollSettings.model.js`.
  - **Perhitungan & alur run/slip (`payrollRun.service.js`, `payrollSlip.service.js`, `payrollAttendance.service.js`, `payrollCalculation.service.js`)**: menyempurnakan alur generate, submit, approve, dan bayar payroll run beserta `payrollMigration.service.js` dan `payroll-error.js`.
  - **Frontend & Partner-Frontend Payroll**: memperbarui `GenerateRunDrawer.jsx` (reset pratinjau saat periode berubah, `client_ref` konsisten per sesi pratinjau, komponen `SummaryCard` dengan tooltip), `RunDetailDrawer.jsx`, `PaymentReport.jsx`, `PostRunModal.jsx`, `SlipDetailDrawer.jsx`, `PayrollSlipDocument.jsx`, `MySlipsTabContent.jsx`, dan `PayrollProfileTabContent.jsx`, serta memperluas 4 suite test backend.

---

## 🌿 Branch: `issue-674` — Penguncian Jadwal Faktur Berulang (Tanggal 1 & Akhir Bulan) & Deteksi Tagihan Multi-Bulan

### 📌 Informasi Issue

- **Nomor Issue**: #674
- **Judul Issue**: Penguncian Jadwal Faktur Berulang (Tanggal 1 & Akhir Bulan) & Deteksi Tagihan Multi-Bulan
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [43b0c3a9] - resolve #674 - 2027-01-02 11:46:03 *(hasil `rebase --squash` 12:36 dari 2 commit milik sendiri `eb835556` & `911b0a68` setelah merge `master` `f4124bae`; di-merge ke `master` 12:37:15)*

- **Komponen yang Berubah**:
  - `AGENTS.md`
  - `backend/src/locales/en/translation.json`, `backend/src/locales/id/translation.json`
  - `backend/src/models/financeInvoice.model.js`, `financeInvoiceRecurring.model.js`
  - `backend/src/routes/financeInvoiceRecurring.route.js`
  - `backend/src/services/financeInvoiceRecurring.service.js`, `financeInvoiceRecurringRun.service.js`, `financePeriod.service.js`
  - `backend/src/utils/invoiceRecurringInput.js`, `invoiceRecurringSchedule.js`
  - `backend/test/integration/` (`financeInvoiceRecurring.extras.test.js`, `financeInvoiceRecurring.service.test.js`, `financeInvoiceRecurringRun.test.js`)
  - `backend/test/unit/` (`invoiceRecurringInput.test.js`, `invoiceRecurringSchedule.test.js`)
  - `frontend/src/app/pages/finance/invoiceRecurring/` (`InvoiceRecurringDrawer.jsx`, `RecurringMonthCards.jsx`, `RecurringMonthCards.test.jsx`, `RecurringPreview.jsx`, `detail.jsx`, `schema/invoiceRecurringSchema.js`, `utils.js`, `utils.test.js`)
  - `frontend/src/i18n/locales/en/translations.json`, `frontend/src/i18n/locales/id/translations.json`
- **Deskripsi Perubahan & Fungsi**:
  - **Penguncian jadwal terbit & jatuh tempo (`financeInvoiceRecurring.model.js`, `invoiceRecurringSchedule.js`, `financeInvoiceRecurring.service.js`)**: mengunci jadwal Faktur Berulang baru maupun ubahan di server ke `FIXED_ISSUE_DAY = 1` dan `FIXED_DUE_MODE = 'end_of_month'` (menggantikan konfigurasi hari terbit/mode jatuh tempo per jadwal), serta menyelaraskan pratinjau, schema validasi, dan drawer `InvoiceRecurringDrawer.jsx` + `RecurringMonthCards.jsx`.
  - **Deteksi tagihan multi-bulan & indeks (`financeInvoice.model.js`, `financeInvoiceRecurring.service.js`, `financeInvoiceRecurringRun.service.js`, `financePeriod.service.js`)**: menambahkan indeks `{ ref_auth: 1, date: -1 }` pada `FinanceInvoiceSchema`, field `invoice_id` pada entri `skipped`, serta logika `multiMonthCoverageClauses` / `findOtherBillingInvoice` agar tagihan paket multi-bulan dari bulan sebelumnya (baik lewat `billing_period_start`/`end` maupun siklus `cycleStartMonth` pada data V1) ikut terdeteksi sebagai `already_billed` lengkap dengan `skip_invoice_id`; menambahkan `findClosedPeriods` untuk mengecek bulan tutup buku secara batch.
  - Memperbarui dokumentasi `AGENTS.md`, Swagger `financeInvoiceRecurring.route.js`, terjemahan ID/EN, serta memperluas unit/integration test backend dan frontend.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul | Dampak Utama |
| ----- | ----- | ------------ |
| #682  | Ketahanan Posting Ledger Payroll & Penyelarasan UI Payroll | Mencegah mutasi kas yatim tanpa jurnal saat bayar slip gaji, validasi input profil/pengaturan payroll lebih ketat, dan UI payroll lebih konsisten. |
| #674  | Penguncian Jadwal Faktur Berulang & Deteksi Tagihan Multi-Bulan | Jadwal Faktur Berulang seragam terbit tanggal 1 & jatuh tempo akhir bulan, serta tagihan multi-bulan otomatis terdeteksi mencegah tagihan ganda. |

### Kemampuan Baru Pengguna/Admin

- Admin Keuangan melihat pratinjau Faktur Berulang beserta alasan lewati termasuk nomor faktur penagih lain (`already_billed` + `skip_invoice_id`) untuk tagihan multi-bulan maupun bulan tutup buku.
- Admin Payroll dapat mengosongkan field teks rekening bank karyawan (`bank_name`, `bank_account_number`, `bank_account_holder`) saat memperbarui profil payroll, serta melihat ringkasan ber-tooltip saat menggenerate run payroll.

### Bug Fix / Solusi Masalah

- Mencegah potongan saldo kas tertinggal tanpa jurnal di `postPayrollSlipLedger` dengan validasi keseimbangan sebelum mutasi kas dan auto-rollback `reverseByRefKey` jika penyimpanan jurnal gagal.
- Mencegah tombol Generate pada `GenerateRunDrawer` memakai hasil pratinjau periode sebelumnya saat bulan/tahun diubah.
- Mencegah Faktur Berulang menagih ulang bulan yang sebenarnya sudah tercakup oleh faktur paket multi-bulan yang terbit di bulan sebelumnya.

### Menu/Fitur Baru

- Tidak ada menu baru; penyempurnaan pada modul **Keuangan > Payroll** dan **Keuangan > Faktur Berulang**.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**:
  - **Faktur Berulang Terkunci (`#674`)**: Semua jadwal Faktur Berulang otomatis terbit tanggal 1 dan jatuh tempo akhir bulan; saat pratinjau maupun eksekusi, sistem memeriksa faktur lain (termasuk cakupan paket multi-bulan) dan periode tutup buku dalam satu batch.
  - **Payroll Auto-Rollback (`#682`)**: Pembayaran slip gaji memeriksa keseimbangan angka slip lebih dulu sebelum memotong akun kas dan otomatis membalik mutasi kas bila penyimpanan jurnal gagal.
- **Langkah Penggunaan (Tutorial)**:
  1. Buka **Keuangan > Faktur Berulang** untuk membuat atau mengedit jadwal; sistem otomatis menampilkan tanggal terbit tanggal 1 dan jatuh tempo akhir bulan beserta bulan yang dilewati jika sudah tertagih.
  2. Buka **Keuangan > Payroll > Run**, klik **Generate**, pilih periode lalu tekan **Preview** sebelum membuat run; perubahan bulan/tahun akan otomatis mewajibkan pratinjau ulang.
