# 📝 Daily Work Report - Dedy S.N Putra (2026-12-02)

---

## 📅 Laporan Harian - 2 Desember 2026

---

## 🌿 Branch: `issue-607` — Penerapan Maker-Checker (`allow_self_approval`) & Mutex Atomik Pelepasan Aset Tetap

### 📌 Informasi Issue

- **Nomor Issue**: #607
- **Judul Issue**: Penerapan Maker-Checker (`allow_self_approval`) & Mutex Atomik Pelepasan Aset Tetap
- **Status Branch**: `Belum di-merge`

### 📅 Rincian Commit

#### [57f93292] - resolve #607 - 2026-12-02 21:29:15

- **Komponen yang Berubah**:
  - `backend/src/controllers/financeSettings.controller.js`
  - `backend/src/locales/en/translation.json`
  - `backend/src/locales/id/translation.json`
  - `backend/src/models/financeFixedAsset.model.js`
  - `backend/src/services/financeBudgeting.service.js`
  - `backend/src/services/financeExpense.service.js`
  - `backend/src/services/financeExpenseOrder.service.js`
  - `backend/src/services/financeFixedAsset.service.js`
  - `backend/src/services/financeLedger.service.js`
  - `backend/src/services/financeSelfApproval.service.js` [NEW]
  - `backend/src/utils/finance-error.js`
  - `backend/test/helpers/factories.js`
  - `backend/test/integration/financeBudgeting.create.test.js`
  - `backend/test/integration/financeExpense.auditFixes.test.js`
  - `backend/test/integration/financeExpense.bulkPay.test.js`
  - `backend/test/integration/financeExpense.journalAudit.test.js`
  - `backend/test/integration/financeExpense.payment.race.test.js`
  - `backend/test/integration/financeExpense.payment.test.js`
  - `backend/test/integration/financeExpense.paymentCorrection.controller.test.js`
  - `backend/test/integration/financeExpense.paymentCorrection.test.js`
  - `backend/test/integration/financeExpense.paymentIntegrity.test.js`
  - `backend/test/integration/financeExpense.paymentVoid.test.js`
  - `backend/test/integration/financeExpenseAP.journal.test.js`
  - `backend/test/integration/financeExpenseFromBudgeting.test.js`
  - `backend/test/integration/financeExpenseOrder.multiBill.test.js`
  - `backend/test/integration/financeExpensePayableAging.test.js`
  - `backend/test/integration/financeFixedAsset.test.js`
  - `backend/test/integration/financeSelfApproval.test.js` [NEW]
  - `frontend/src/app/pages/settings/sections/Finance.jsx`
  - `frontend/src/i18n/locales/en/translations.json`
  - `frontend/src/i18n/locales/id/translations.json`
- **Deskripsi Perubahan & Fungsi**:
  - Menambahkan mekanisme **maker-checker** terpusat (`assertSelfApprovalAllowed` di `financeSelfApproval.service.js`) untuk menolak persetujuan pengeluaran (`financeExpense.service.js`), pengajuan anggaran (`financeBudgeting.service.js`), dan order pengeluaran (`financeExpenseOrder.service.js`) oleh admin yang sama dengan pengaju (`created_by`), kecuali pengaturan `finance_settings.allow_self_approval` diaktifkan (`FINANCE_ERROR.SELF_APPROVAL_FORBIDDEN`).
  - Menambahkan field boolean `allow_self_approval` pada `financeSettings.controller.js` dan saklar UI-nya beserta tooltip penjelasan pada halaman Pengaturan Keuangan (`frontend/src/app/pages/settings/sections/Finance.jsx`) serta terjemahan ID/EN di backend dan frontend.
  - Memperkuat keamanan konkurensi pelepasan aset tetap (`disposeFixedAsset` di `financeFixedAsset.service.js` & `financeFixedAsset.model.js`) menggunakan mutex atomik status sementara `disposing` (dengan `disposing_from` dan `disposing_at` serta batas kedaluwarsa `DISPOSING_STALE_MS = 5 menit`) sebelum membaca nilai buku dan memposting jurnal agar tidak terjadi jurnal pelepasan ganda saat permintaan bersamaan.
  - Menambahkan integration test baru `financeSelfApproval.test.js`, memperluas `financeFixedAsset.test.js`, serta memperbarui factory dan 15 test integrasi pengeluaran/anggaran agar kompatibel dengan aturan maker-checker.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul                                                                        | Dampak Utama                                                                                                                |
| ----- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| #607  | Penerapan Maker-Checker (`allow_self_approval`) & Mutex Pelepasan Aset Tetap | Pengajuan pengeluaran, anggaran, dan expense order terlindungi dari self-approval, serta pelepasan aset tetap aman dari race condition. |

### Kemampuan Baru Pengguna/Admin

- Admin Keuangan dapat mengaktifkan atau menonaktifkan kebijakan **Izinkan Persetujuan Sendiri** (`allow_self_approval`) melalui halaman **Pengaturan > Keuangan** (`Finance.jsx`). Secara bawaan (`false`), persetujuan oleh pembuat pengajuan ditolak sebelum status berubah.

### Bug Fix / Solusi Masalah

- Mencegah risiko race condition dan posting jurnal ganda pada `disposeFixedAsset` ketika dua permintaan pelepasan aset tetap dikirim bersamaan melalui mutex status atomik `disposing`.
- Menegakkan pemisahan tugas (maker-checker) pada alur persetujuan `FinanceExpense`, `FinanceBudgeting`, dan `FinanceExpenseOrder` sebelum klaim status dijalankan.

### Menu/Fitur Baru

- Saklar pengaturan baru `allow_self_approval` pada halaman **Pengaturan > Keuangan** (`frontend/src/app/pages/settings/sections/Finance.jsx`).

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**: Kebijakan **Maker-Checker (`allow_self_approval`)** memastikan bahwa admin yang membuat pengajuan biaya, anggaran, atau order pengeluaran tidak dapat menyetujui pengajuannya sendiri kecuali diizinkan secara eksplisit di Pengaturan Keuangan (aksi penolakan/decline tetap diperbolehkan).
- **Langkah Penggunaan (Tutorial)**:
  1. Buka menu **Pengaturan > Keuangan** di dashboard admin (`frontend`).
  2. Temukan saklar **Izinkan Persetujuan Sendiri** (`allowSelfApproval`); biarkan nonaktif untuk mewajibkan persetujuan oleh admin lain (maker-checker), atau aktifkan bila tim mengizinkan self-approval, lalu simpan pengaturan.
  3. Saat admin mencoba menyetujui pengajuan yang dibuat oleh dirinya sendiri ketika saklar nonaktif, sistem akan langsung menolak dengan pesan galat terkait dan tidak mengubah status dokumen.
