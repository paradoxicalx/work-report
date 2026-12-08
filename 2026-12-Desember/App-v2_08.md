# 📝 Daily Work Report - Dedy S.N Putra (2026-12-08)

---

## 📅 Laporan Harian - 8 Desember 2026

---

## 🌿 Branch: `issue-621` — Kriteria Lanjutan & Pemilihan Kandidat pada Isolir Massal (Isolir Batch)

### 📌 Informasi Issue

- **Nomor Issue**: #621
- **Judul Issue**: Kriteria Lanjutan & Pemilihan Kandidat pada Isolir Massal (Isolir Batch)
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [bb8fdc59] - resolve #621 - 2026-12-08 14:37:28 *(hasil `rebase --squash` dari 9 commit milik sendiri `37320267` s.d. `0601eb21`, 14:37–15:33; di-merge ke `master` 15:40:25)*

- **Komponen yang Berubah**:
  - `backend/src/config/privilegeDictionary.json`
  - `backend/src/controllers/isolirBatch.controller.js`
  - `backend/src/locales/en/translation.json`
  - `backend/src/locales/id/translation.json`
  - `backend/src/models/isolirBatch.model.js`
  - `backend/src/routes/isolirBatch.route.js`
  - `backend/src/services/isolirBatch.service.js`
  - `backend/src/services/isolirCandidate.service.js` [NEW]
  - `backend/src/services/radiusAuthentication.service.js`
  - `backend/src/utils/isolirCandidateInput.js` [NEW]
  - `backend/test/integration/isolirBatch.controller.test.js` [NEW]
  - `backend/test/integration/isolirCandidate.service.test.js` [NEW]
  - `backend/test/unit/isolirCandidateInput.test.js` [NEW]
  - `frontend/src/app/pages/utilities/isolirBatch/candidateUtils.js` [NEW]
  - `frontend/src/app/pages/utilities/isolirBatch/candidateUtils.test.js` [NEW]
  - `frontend/src/app/pages/utilities/isolirBatch/components/CandidateCriteriaForm.jsx` [NEW]
  - `frontend/src/app/pages/utilities/isolirBatch/components/CandidateTable.jsx` [NEW]
  - `frontend/src/app/pages/utilities/isolirBatch/components/CandidateTableFilters.jsx` [NEW]
  - `frontend/src/app/pages/utilities/isolirBatch/create.jsx`
  - `frontend/src/app/pages/utilities/isolirBatch/detail.jsx`
  - `frontend/src/app/pages/utilities/isolirBatch/helpers.js`
  - `frontend/src/app/pages/utilities/isolirBatch/helpers.test.js` [NEW]
  - `frontend/src/i18n/locales/en/translations.json`
  - `frontend/src/i18n/locales/id/translations.json`
- **Deskripsi Perubahan & Fungsi**:
  - Menambahkan parser/validator kriteria kandidat isolir `parseCandidateCriteria` (`isolirCandidateInput.js`) yang menyaring tipe dan nilai input klien (`overdueDays`, `oldestDays`, `minAmount`, `area`, `product`, `online`, `excludeOpenTicket`, `paySupport`, `partner`) dan dipakai baik di endpoint pencarian kandidat maupun pembuatan batch.
  - Memindahkan pencarian kandidat dari `radiusAuthentication.service.js` ke layanan baru `isolirCandidate.service.js` (`findIsolirCandidates`, `findProductIdByCode`) dengan pipeline agregasi yang mendukung filter umur tunggakan, umur faktur tertua, nominal minimum sisa tagihan, wilayah, paket, status online, dan pengecualian akun yang memiliki tiket terbuka.
  - Memperluas `isolirBatch.controller.js`, `isolirBatch.route.js` (Swagger), dan `isolirBatch.model.js` agar kriteria baru tersimpan di riwayat batch (`overdue_days`, `oldest_days`, `min_amount`, `area`, `product`, `online`, `exclude_open_ticket`).
  - Membangun ulang halaman buat isolir massal (`create.jsx`) dengan komponen `CandidateCriteriaForm`, `CandidateTable` (filter, checkbox pilihan, ringkasan), dan `CandidateTableFilters`, serta utilitas `candidateUtils.js`; halaman detail (`detail.jsx`, `helpers.js` `formatCriteriaSummary`) kini menampilkan kriteria baru pada ringkasan riwayat.
  - Menyinkronkan `apiEndpoints` kamus hak akses `financeCoa.readSensitive` di `privilegeDictionary.json` dengan endpoint `finance/coa/audit-logs` (tindak lanjut #618).
  - Menambahkan test: `isolirCandidateInput.test.js`, `isolirCandidate.service.test.js`, `isolirBatch.controller.test.js`, `candidateUtils.test.js`, `helpers.test.js`, serta terjemahan ID/EN.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul | Dampak Utama |
| ----- | ----- | ------------ |
| #621  | Kriteria Lanjutan & Pemilihan Kandidat Isolir Massal | Admin dapat menyaring kandidat isolir lebih presisi dan memilih akun secara selektif sebelum isolir massal dijalankan. |

### Kemampuan Baru Pengguna/Admin

- Admin dapat mencari kandidat isolir massal berdasarkan umur tunggakan, umur faktur tertua, nominal minimum tagihan, wilayah, paket, status online, serta mengecualikan akun yang memiliki tiket terbuka.
- Admin dapat memfilter tabel kandidat, memilih akun dengan checkbox, dan melihat ringkasan sebelum menjalankan isolir.
- Detail riwayat isolir massal menampilkan seluruh kriteria yang dipakai.

### Bug Fix / Solusi Masalah

- Kriteria dari klien kini disaring tipe dan nilainya di server (`parseCandidateCriteria`) sebelum ada akun yang diubah, baik saat pencarian kandidat maupun saat pembuatan batch.
- Melengkapi `apiEndpoints` kamus hak akses `financeCoa.readSensitive` untuk endpoint audit log COA.

### Menu/Fitur Baru

- Form kriteria & tabel kandidat baru pada halaman **Utilitas > Isolir Massal > Buat**.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**: Pencarian kandidat isolir massal kini memakai layanan `isolirCandidate.service.js` yang mengelompokkan faktur belum lunas per pemilik akun lalu menyaringnya menurut jumlah faktur, umur tunggakan, umur faktur tertua, dan nominal sisa tagihan, ditambah filter wilayah, paket, status online, dan tiket terbuka.
- **Langkah Penggunaan (Tutorial)**:
  1. Buka menu **Utilitas > Isolir Massal** lalu klik **Buat**.
  2. Isi kriteria pencarian (jenis, jumlah faktur minimum, serta filter lanjutan yang diperlukan), lalu cari kandidat.
  3. Saring tabel kandidat, centang akun yang akan diisolir, periksa ringkasannya, kemudian jalankan isolir. Kriteria yang dipakai tersimpan di halaman detail riwayat.
