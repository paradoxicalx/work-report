# 📝 Daily Work Report - Dedy S.N Putra (2026-12-23)

---

## 📅 Laporan Harian - 23 Desember 2026

---

## 🌿 Branch: `issue-658` — Ketahanan Retry Webhook Baileys & Metadata Cache Analisis Log AI

### 📌 Informasi Issue

- **Nomor Issue**: #658
- **Judul Issue**: Ketahanan Retry Webhook Baileys & Metadata Cache Analisis Log AI
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [ac291919] - resolve #658 - 2026-12-23 13:17:32 *(di-merge ke `master` 13:18:29)*

- **Komponen yang Berubah**:
  - `baileys-api/.env.example`
  - `baileys-api/src/config.js`
  - `baileys-api/src/server.js`
  - `baileys-api/src/services/webhookRetry.core.js`
  - `baileys-api/src/services/webhookRetry.service.js`
  - `baileys-api/test/webhookRetry.test.js`
  - `frontend/src/app/pages/settings/sections/developer/logs/components/AiAnalysisModal.jsx`
  - `frontend/src/app/pages/settings/sections/developer/logs/components/aiAnalysisCache.js` [NEW]
  - `frontend/src/app/pages/settings/sections/developer/logs/components/aiAnalysisCache.test.js` [NEW]
  - `frontend/src/i18n/locales/en/translations.json`, `frontend/src/i18n/locales/id/translations.json`
- **Deskripsi Perubahan & Fungsi**:
  - **Ketahanan retry webhook `baileys-api`**: meningkatkan default `WEBHOOK_DEFAULT_ATTEMPTS` dari 5 menjadi 10 percobaan (`2s` eksponensial hingga `512s`, total ~17 menit) melalui `buildWebhookJobOptions` agar tahan terhadap downtime/rebuild backend 10–13 menit, serta dapat dikonfigurasi lewat env `WEBHOOK_RETRY_ATTEMPTS` dan `WEBHOOK_RETRY_BACKOFF_MS` (termasuk di `.env.example` dan `config.js`).
  - **Observabilitas retry webhook**: menambahkan `getWebhookRetryHealth` pada endpoint `GET /health` (`server.js`) serta `describeWebhookRetryHealth` agar startup dengan `REDIS_HOST` kosong di mode produksi tercatat sebagai log `error` (`warn` di selain produksi).
  - **Metadata & peringatan cache Analisis Log AI**: menambahkan `aiAnalysisCache.js` (`stampAnalysisResult`, `describeCachedAnalysis`, ambang usang `STALE_CACHE_THRESHOLD_MS = 24 jam`) serta pembaruan `AiAnalysisModal.jsx` untuk menampilkan periode log (`periodFrom`/`periodTo`), waktu analisis (`analyzedAtText`), badge/peringatan bila cache sudah usang (`isStale`), dan pemberitahuan jika analisis terbaru gagal sehingga menampilkan hasil cache.
  - Menambahkan unit test `aiAnalysisCache.test.js` dan memperluas `webhookRetry.test.js` serta terjemahan ID/EN.

---

## 🌿 Branch: `issue-657` — Penjadwalan Per-Divisi & Kolom/Pratinjau Dokumen BAP pada Daftar Broadband

### 📌 Informasi Issue

- **Nomor Issue**: #657
- **Judul Issue**: Penjadwalan Per-Divisi & Kolom/Pratinjau Dokumen BAP pada Daftar Broadband
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [36082ad1] - resolve #657 - 2026-12-23 12:24:52 *(hasil `rebase --squash` 13:23 dari 2 commit milik sendiri `b60392f8` & `1aa56197`; di-merge ke `master` 13:24:16)*

- **Komponen yang Berubah**:
  - `backend/src/controllers/radiusAuthentication.controller.js`
  - `backend/src/controllers/scheduler.controller.js`
  - `backend/src/locales/en/translation.json`, `backend/src/locales/id/translation.json`
  - `backend/src/models/schedule.model.js`
  - `backend/src/models/ticket.model.js`
  - `backend/src/routes/radiusAuthentication.route.js`
  - `backend/src/server.js`
  - `backend/src/services/radiusAuthentication.service.js`
  - `backend/src/services/scheduler.service.js`
  - `backend/src/utils/scheduleIndexMigration.js` [NEW]
  - `backend/test/integration/broadbandListBap.test.js` [NEW]
  - `backend/test/integration/scheduler.controller.test.js`
  - `frontend/src/app/pages/activities/scheduler/` (`create.jsx`, `edit.jsx`, `detail.jsx`, `schema/columns.jsx`)
  - `frontend/src/app/pages/services/broadband/` (`index.jsx`, `schema/columns.jsx`, `components/InstallationDocumentPreview.jsx`)
  - `frontend/src/i18n/locales/en/translations.json`, `frontend/src/i18n/locales/id/translations.json`
- **Deskripsi Perubahan & Fungsi**:
  - **Penjadwalan per-divisi (`scheduler`)**: menambahkan field `division` pada `schedule.model.js`, mengganti indeks unik `date_1` / `name_1` menjadi indeks komposit `{ date: 1, division: 1 }` dan `{ name: 1, division: 1 }` (beserta utilitas migrasi startup `scheduleIndexMigration.js` di `server.js`), memisahkan opsi draf tim per divisi (`scheduler-plan:<division>` di `scheduler.service.js`), serta memperbarui `scheduler.controller.js` dan halaman `activities/scheduler/*` (`create`, `edit`, `detail`, `columns`).
  - **BAP Pemasangan pada Daftar Broadband**: menambahkan indeks parsial `TicketSchema` (`{ authentication: 1 }` untuk tiket `installation`), helper `attachBroadbandBapSummary` & `findBroadbandBapByAuthentication` (`radiusAuthentication.service.js`), serta endpoint `readBroadbandBap` (`radiusAuthentication.route.js`) untuk mencocokkan dan menampilkan dokumen BAP Pemasangan yang sah (`type: 'BAP'`, `complete: true`) lewat tiket instalasi atau fallback `params.pppoe_username`.
  - **Frontend Broadband**: menambahkan kolom & pratinjau dokumen BAP pada `services/broadband/index.jsx`, `schema/columns.jsx`, dan `InstallationDocumentPreview.jsx`, serta terjemahan ID/EN.
  - Menambahkan integration test `broadbandListBap.test.js` dan memperluas `scheduler.controller.test.js`.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul | Dampak Utama |
| ----- | ----- | ------------ |
| #658  | Ketahanan Retry Webhook Baileys & Metadata Cache Analisis Log AI | Webhook WhatsApp tahan downtime backend hingga ~17 menit, status retry terpantau di `/health`, dan cache analisis AI menandai hasil usang. |
| #657  | Penjadwalan Per-Divisi & Dokumen BAP di Daftar Broadband | Setiap divisi dapat memiliki jadwal sendiri di tanggal yang sama, dan status/pratinjau BAP pemasangan langsung terlihat di daftar broadband. |

### Kemampuan Baru Pengguna/Admin

- Admin/koordinator tiap divisi dapat membuat jadwal dan menyimpan draf tim tersendiri tanpa bentrok dengan jadwal divisi lain pada tanggal yang sama.
- Admin dapat melihat keberadaan dan pratinjau dokumen BAP Pemasangan langsung dari tabel daftar layanan Broadband.
- Admin Developer melihat usia cache, periode log, serta peringatan bila analisis log AI gagal atau menampilkan data cache lama (> 24 jam).

### Bug Fix / Solusi Masalah

- Mencegah kehilangan pesan/status webhook WhatsApp saat backend rebuild atau restart hingga 10–13 menit dengan memperpanjang jendela retry eksponensial menjadi 10 percobaan (~17 menit).
- Mengatasi bentrokan jadwal lintas divisi akibat indeks unik global `date_1` dan `name_1` warisan V1 melalui migrasi indeks komposit per divisi.

### Menu/Fitur Baru

- Kolom & pratinjau dokumen **BAP** pada tabel **Layanan > Broadband**.
- Endpoint baca BAP layanan broadband di `radiusAuthentication.route.js` serta field `webhook_retry` pada `GET /health` di `baileys-api`.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**:
  - **Penjadwalan Per-Divisi (`#657`)**: Jadwal kini dipisahkan per `division` dengan indeks unik `{ date, division }` dan `{ name, division }`, sedangkan daftar layanan Broadband otomatis menempelkan ringkasan dokumen BAP pemasangan (`ticket_id` & `document_id`) agar bisa langsung dipratinjau.
  - **Retry Webhook & Cache AI (`#658`)**: Antrean retry `baileys-api` mencoba ulang hingga 10 kali secara default (dapat diatur lewat `WEBHOOK_RETRY_ATTEMPTS` & `WEBHOOK_RETRY_BACKOFF_MS`), dan modal Analisis Log AI menandai cache yang berumur ≥ 24 jam sebagai usang.
- **Langkah Penggunaan (Tutorial)**:
  1. Buka **Aktivitas > Penjadwalan** untuk membuat jadwal sesuai divisi Anda; jadwal divisi berbeda di tanggal yang sama tidak lagi ditolak `409`.
  2. Buka **Layanan > Broadband** lalu klik tombol/badge BAP pada baris layanan untuk membuka pratinjau dokumen BAP Pemasangan.
  3. Di **Pengaturan > Developer > Log**, buka **Analisis AI** untuk melihat waktu analisis & periode cache, atau periksa `GET /health` pada `baileys-api` untuk memantau status antrean retry webhook.
