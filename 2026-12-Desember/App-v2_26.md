# 📝 Daily Work Report - Dedy S.N Putra (2026-12-26)

---

## 📅 Laporan Harian - 26 Desember 2026

---

## 🌿 Branch: `issue-666` — Konversi Jenis Layanan Dedicated Internet ↔ Akses Data

### 📌 Informasi Issue

- **Nomor Issue**: #666
- **Judul Issue**: Konversi Jenis Layanan Dedicated Internet ↔ Akses Data
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [564f9160] - resolve #666 - 2026-12-26 12:24:32 *(di-merge ke `master` 12:25:53)*

- **Komponen yang Berubah**:
  - `AGENTS.md`
  - `backend/src/config/privilegeDictionary.json`
  - `backend/src/controllers/productDataAccess.controller.js`
  - `backend/src/controllers/productDedicatedInternet.controller.js`
  - `backend/src/locales/en/translation.json`, `backend/src/locales/id/translation.json`
  - `backend/src/routes/productDataAccess.route.js`
  - `backend/src/routes/productDedicatedInternet.route.js`
  - `backend/src/services/serviceTypeConversion.service.js` [NEW]
  - `backend/test/integration/serviceTypeConversion.test.js` [NEW]
  - `frontend/src/app/pages/services/components/ConvertServiceTypeButton.jsx` [NEW]
  - `frontend/src/app/pages/services/components/serviceKind.js` [NEW]
  - `frontend/src/app/pages/services/components/serviceKind.test.js` [NEW]
  - `frontend/src/app/pages/services/dataAccess/` (`changeLog.jsx`, `detail.jsx`)
  - `frontend/src/app/pages/services/dedicatedInternet/` (`changeLog.jsx`, `detail.jsx`)
  - `frontend/src/i18n/locales/en/translations.json`, `frontend/src/i18n/locales/id/translations.json`
- **Deskripsi Perubahan & Fungsi**:
  - Membuat layanan konversi jenis layanan `serviceTypeConversion.service.js` (`convertServiceType`, `SERVICE_KIND`, `SERVICE_CONVERTED_EVENT`) untuk mengubah satu layanan dua arah antara **Dedicated Internet** (`dedicated_internet`) dan **Akses Data** (`data_access`) pada koleksi yang sama (sehingga ID layanan, akun PPPoE, faktur, dan tiket tetap utuh).
  - Menerapkan pembaruan bersyarat `findOneAndUpdate` berdasarkan `is_dedicated_internet` asal agar permintaan bersamaan hanya mencatat satu entri riwayat (`history` event `service_type_converted`), serta menyelaraskan label jenis layanan secara idempoten (`syncRelations`) pada koleksi `NetworkMonitoring`, `IPv4Used` (tanpa menyentuh reservasi `use: 'radius'`), `NetworkTrafficTarget`, dan `NetworkLatencyTarget`.
  - Menambahkan endpoint `PATCH` konversi beserta dokumentasi Swagger pada `productDataAccess.route.js` / `productDataAccess.controller.js` (`convertDataAccessToDedicatedInternet`) dan `productDedicatedInternet.route.js` / `productDedicatedInternet.controller.js` (`convertDedicatedInternetToDataAccess`), serta mendaftarkannya di `privilegeDictionary.json` (mensyaratkan hak ubah jenis asal dan hak buat jenis tujuan).
  - Menambahkan komponen UI `ConvertServiceTypeButton.jsx` dan utilitas `serviceKind.js` pada halaman detail layanan Akses Data & Dedicated Internet (`detail.jsx`), menampilkan entri riwayat konversi jenis layanan di `changeLog.jsx`, menambahkan terjemahan ID/EN, dokumentasi di `AGENTS.md`, serta test `serviceTypeConversion.test.js` dan `serviceKind.test.js`.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul | Dampak Utama |
| ----- | ----- | ------------ |
| #666  | Konversi Jenis Layanan Dedicated Internet ↔ Akses Data | Admin dapat mengonversi layanan antara Dedicated Internet dan Akses Data tanpa kehilangan ID, akun PPPoE, faktur, tiket, atau relasi monitoring/IP. |

### Kemampuan Baru Pengguna/Admin

- Admin yang memiliki hak akses ubah pada jenis asal dan buat pada jenis tujuan dapat mengonversi layanan langsung dari halaman detail **Akses Data** atau **Dedicated Internet** menggunakan tombol konversi (`ConvertServiceTypeButton`).
- Riwayat perubahan jenis layanan tercatat dan ditampilkan pada tab/halaman **Change Log** layanan (`service_type_converted`).

### Bug Fix / Solusi Masalah

- Mengeliminasi kebutuhan hapus-lalu-buat-ulang saat layanan salah kategori antara Dedicated Internet dan Akses Data, serta menjaga konsistensi relasi di `NetworkMonitoring`, `IPv4Used`, `NetworkTrafficTarget`, dan `NetworkLatencyTarget`.

### Menu/Fitur Baru

- Tombol aksi konversi jenis layanan pada halaman detail **Layanan > Akses Data** dan **Layanan > Dedicated Internet**, beserta dua endpoint `PATCH` konversi di backend.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**: Karena Dedicated Internet dan Akses Data berbagi koleksi yang sama, konversi cukup memperbarui `is_dedicated_internet` dan `type` secara atomik, mencatat riwayat `service_type_converted`, lalu menyelaraskan label jenis di koleksi monitoring, IPv4, target trafik, dan latency secara idempoten.
- **Langkah Penggunaan (Tutorial)**:
  1. Buka halaman detail layanan di **Layanan > Akses Data** atau **Layanan > Dedicated Internet**.
  2. Klik tombol konversi jenis layanan (`ConvertServiceTypeButton`), lalu konfirmasi pada modal dialog yang muncul.
  3. Setelah konversi selesai, sistem mengarahkan ke halaman detail jenis layanan tujuan dan mencatat perubahan di **Change Log**.
