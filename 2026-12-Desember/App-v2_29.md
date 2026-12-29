# 📝 Daily Work Report - Dedy S.N Putra (2026-12-29)

---

## 📅 Laporan Harian - 29 Desember 2026

---

## 🌿 Branch: `issue-670` — Pengamanan Socket.IO, Tautan Publik Berita Acara (BAP/BAD), Tanda Tangan Admin & Verifikasi Webhook WhatsApp

### 📌 Informasi Issue

- **Nomor Issue**: #670
- **Judul Issue**: Pengamanan Socket.IO, Tautan Publik Berita Acara (BAP/BAD), Tanda Tangan Admin & Verifikasi Webhook WhatsApp
- **Status Branch**: `Belum di-merge` *(sudah di-push ke `origin/issue-670`)*

### 📅 Rincian Commit

#### [448de908] - resolve #670 - 2026-12-29 22:32:25

- **Komponen yang Berubah**:
  - `AGENTS.md`, `documentations/AUDIT_FITUR_2026-12-28.md`
  - `backend/src/config/privilegeDictionary.json`, `backend/src/locales/` (`en`, `id`)
  - `backend/src/controllers/` (`document`, `files`, `publicDocument`, `publicCustomerPKS`, `publicCustomerPO`, `publicCustomerSO`, `publicPO`, `publicQuotation`, `publicSO`)
  - `backend/src/middlewares/adminSignature.middleware.js` [NEW], `publicTicketDocumentLimiter.middleware.js` [NEW], `publicBapSignLimiter.middleware.js` *(dihapus)*
  - `backend/src/models/ticketDocumentLink.model.js` [NEW], `backend/src/services/ticketDocumentLink.service.js` [NEW], `backend/src/utils/shareToken.js` [NEW], `backend/src/utils/bapSignInput.js`
  - `backend/src/routes/` (`document.route.js`, `files.route.js`, `public.route.js`)
  - `backend/src/services/` (`serviceChangeDocument.service.js`, `syslog.service.js`)
  - `backend/src/sockets/` (`socket-io.js`, `socketAccess.js` [NEW], `admin.controller.js`, `liveInvoice.controller.js`, `waChat.controller.js`), `backend/src/utils/waChatAccess.js`
  - `backend/test/helpers/` (`routerServer.js` [NEW], `socketClient.js` [NEW])
  - `backend/test/integration/` (`adminSignAccess.test.js` [NEW], `documentBaDraftSign.test.js`, `publicDocumentBap.test.js`, `publicDocumentHardening.test.js`, `socketAuth.test.js` [NEW], `syslog.service.test.js`, `ticketDocumentLink.test.js` [NEW], `waChatSocket.access.test.js` [NEW])
  - `backend/test/unit/` (`bapSignInput.test.js`, `publicRouteLimiters.test.js`)
  - `frontend/src/app/contexts/socket/Provider.jsx`, `frontend/src/utils/socketAuth.js` [NEW], `socketAuth.test.js` [NEW]
  - `frontend/src/app/pages/dashboards/radius/hooks/useRadiusStream.js`, `network/syslog/hooks/useSyslogStream.js`
  - `frontend/src/app/pages/public/` (`PublicBADDocument.jsx`, `PublicBAPDocument.jsx`), `frontend/src/components/shared/DocumentPreviewModal.jsx`, `partner-frontend/src/components/shared/DocumentPreviewModal.jsx`
  - `whatsapp-api/` (`.env.example`, `DOCUMENTATION.md`, `scripts/sim-webhook.sh`, `src/config.js`, `src/server.js`, `src/routes/webhook.route.js`, `src/middleware/verifyWebhookSignature.js` [NEW], `src/middleware/webhookSignature.factory.js` [NEW], `test/webhookSignature.test.js` [NEW])
- **Deskripsi Perubahan & Fungsi**:
  - **Autentikasi & otorisasi Socket.IO (temuan T-1 & T-2)**: mewajibkan JWT admin di `socket.handshake.auth.token` saat koneksi (`io.use` + `resolveSocketAdmin` di `socketAccess.js`), menggantikan event `who-are-you`; mengunci room sensitif (`radius`, `syslog` lewat `registerGatedRoom`, `liveInvoice` lewat `authorizeSocket`, dan `waChat` lewat `loadAccessibleConversation` yang memeriksa `whatsappChat.read` + akses Baileys serta pembungkus anti-unhandled-rejection). Frontend memakai `socketAuth.js` (`Provider.jsx`, `useRadiusStream.js`, `useSyslogStream.js`) agar token dikirim saat handshake dan diperbarui saat refresh.
  - **Tautan publik Berita Acara BAP/BAD bertoken (temuan T-3)**: mengganti parameter publik `ticketId`/`userId` yang mudah ditebak menjadi tautan bertoken acak (`TicketDocumentLink` di `ticketDocumentLink.model.js` & `ticketDocumentLink.service.js`, `shareToken.js`, rate limiter `publicTicketDocumentLimiter.middleware.js`). Token diturunkan ke tiket instalasi/dismantle dan admin pembuatnya di server (`resolveSignableTicket` di `publicDocument.controller.js`); frontend `PublicBAPDocument.jsx` & `PublicBADDocument.jsx` serta `DocumentPreviewModal.jsx` (`frontend` & `partner-frontend`) diselaraskan.
  - **Proteksi tanda tangan tersimpan admin (temuan T-4)**: endpoint `/file/admin-sign` kini dilindungi `protectedAdmin`; dokumen publik menyisipkan tanda tangan admin secara aman lewat `embedAdminSigns` (`files.controller.js`), dan `requireAdminSignOwner` (`adminSignature.middleware.js`) memastikan tanda tangan tersimpan `/admin-sign/<admin_id>` pada seluruh endpoint tanda tangan publik (`publicCustomerPKS`, `publicCustomerPO`, `publicCustomerSO`, `publicDocument`, `publicPO`, `publicQuotation`, `publicSO`) hanya boleh dibubuhkan pemiliknya yang login (`403` bila tidak cocok).
  - **Verifikasi tanda tangan webhook Meta di `whatsapp-api` (temuan T-5)**: menambahkan `captureWebhookRawBody` dan `createVerifyWebhookSignature` (`webhookSignature.factory.js`, `verifyWebhookSignature.js`) yang memverifikasi `X-Hub-Signature-256` (`HMAC-SHA256` dengan `META_APP_SECRET` memakai `crypto.timingSafeEqual`), menolak tanda tangan tidak sah dengan `401`, dan memberi log peringatan berkala jika `META_APP_SECRET` belum diisi; memperbarui `sim-webhook.sh`, `.env.example`, dan `DOCUMENTATION.md`.
  - Menambahkan 7 suite test baru (`adminSignAccess.test.js`, `socketAuth.test.js`, `ticketDocumentLink.test.js`, `waChatSocket.access.test.js`, `socketAuth.test.js` frontend, `webhookSignature.test.js` whatsapp-api) dan memperbarui dokumen audit `AUDIT_FITUR_2026-12-28.md` serta `AGENTS.md`.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul | Dampak Utama |
| ----- | ----- | ------------ |
| #670  | Pengamanan Socket.IO, Tautan Publik BAP/BAD, Tanda Tangan Admin & Webhook WhatsApp | Menutup 5 temuan keamanan tinggi (T-1 s.d. T-5): Socket.IO terautentikasi & terotorisasi, BAP/BAD publik bertoken acak, tanda tangan admin terlindungi, dan webhook Meta terverifikasi HMAC. |

### Kemampuan Baru Pengguna/Admin

- Admin yang membagikan berita acara BAP/BAD dari tiket instalasi/dismantle kini mendapatkan tautan publik bertoken unik (`TicketDocumentLink`) yang otomatis membawa identitas dan tanda tangan petugas pembuatnya.
- Operator `whatsapp-api` dapat mengaktifkan verifikasi `X-Hub-Signature-256` cukup dengan mengisi `META_APP_SECRET` di environment.

### Bug Fix / Solusi Masalah

- Menutup akses Socket.IO tanpa token dan mencegah klien sembarang bergabung ke room `radius`, `syslog`, `liveInvoice`, maupun obrolan WhatsApp tanpa hak akses.
- Mencegah enumerasi tiket/pegawai dan penyalahgunaan tanda tangan tersimpan `/admin-sign/<admin_id>` pada formulir tanda tangan publik.
- Mencegah pemalsuan payload webhook WhatsApp masuk ketika `META_APP_SECRET` dikonfigurasi.

### Menu/Fitur Baru

- Koleksi & layanan `TicketDocumentLink` (`ticket_document_links`) untuk manajemen tautan publik BAP/BAD bertoken.
- Middleware `requireAdminSignOwner` dan `createVerifyWebhookSignature`.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**:
  - **Socket.IO Terotorisasi**: Koneksi Socket.IO wajib membawa JWT admin di `handshake.auth.token`, dan setiap langganan room sensitif memverifikasi privilege/akses di database.
  - **Tautan Publik BAP/BAD Bertoken**: Alih-alih mengirim `ticket_id` dan `admin_id` di URL publik, sistem menerbitkan token acak per `(tiket, jenis, admin)` sehingga identitas tiket & petugas selalu diturunkan di server.
- **Langkah Penggunaan (Tutorial)**:
  1. Untuk mengaktifkan verifikasi webhook WhatsApp di produksi, atur `META_APP_SECRET` di `whatsapp-api/.env` lalu restart layanan `whatsapp-api`.
  2. Saat membagikan berita acara BAP/BAD kepada pelanggan, gunakan tautan bertoken yang dihasilkan dari modal pratinjau dokumen pada tiket terkait.
