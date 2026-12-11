# 📝 Daily Work Report - Dedy S.N Putra (2026-12-11)

---

## 📅 Laporan Harian - 11 Desember 2026

---

## 🌿 Branch: `issue-627` — [Fix Bug] Tiket Survey

### 📌 Informasi Issue

- **Nomor Issue**: #627
- **Judul Issue**: [Fix Bug] Tiket Survey
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [19c1646b] - resolve #627 (tambahan lewat amend) - 11 Desember 2026, 16:09 & 18:32 WIB

> Commit ini ber-author Idham karena amend mempertahankan author awal. Bagian di bawah hanya selisih yang ditambahkan lewat amend Dedy (`8b90e441` → `19c1646b`); isi commit awal tidak dimasukkan.

- **Komponen yang Berubah**:
  - `backend/src/config/privilegeDictionary.json`
  - `backend/src/controllers/auth.controller.js`
  - `backend/src/controllers/document.controller.js`
  - `backend/src/controllers/miniApps.controller.js`
  - `backend/src/controllers/publicCustomerPKS.controller.js`
  - `backend/src/controllers/publicCustomerPO.controller.js`
  - `backend/src/controllers/publicCustomerSO.controller.js`
  - `backend/src/controllers/publicDocument.controller.js`
  - `backend/src/controllers/publicPO.controller.js`
  - `backend/src/controllers/publicPayment.controller.js`
  - `backend/src/controllers/publicQuotation.controller.js`
  - `backend/src/controllers/publicSO.controller.js`
  - `backend/src/controllers/registration.controller.js`
  - `backend/src/controllers/ticket.controller.js`
  - `backend/src/locales/en/translation.json`
  - `backend/src/locales/id/translation.json`
  - `backend/src/middlewares/publicFormLimiters.middleware.js` [NEW]
  - `backend/src/routes/document.route.js`
  - `backend/src/routes/miniApps.route.js`
  - `backend/src/routes/mobileCustomer.route.js`
  - `backend/src/routes/public.route.js`
  - `backend/src/routes/registration.route.js`
  - `backend/src/services/registration.service.js`
  - `backend/src/utils/baaSignInput.js` [NEW]
  - `backend/src/utils/plainId.js`
  - `backend/src/utils/registrationInput.js` [NEW]
  - `backend/src/utils/signatureInput.js`
  - `backend/test/integration/miniAppsHardening.test.js` [NEW]
  - `backend/test/integration/publicBadSignInput.test.js` [NEW]
  - `backend/test/integration/publicDocumentHardening.test.js` [NEW]
  - `backend/test/integration/publicOperatorInjection.test.js` [NEW]
  - `backend/test/integration/publicPayment.test.js`
  - `backend/test/integration/registrationHardening.test.js` [NEW]
  - `backend/test/integration/ticketAuthHardening.test.js` [NEW]
  - `backend/test/integration/ticketStatusCodes.test.js`
  - `backend/test/unit/plainId.test.js`
  - `backend/test/unit/publicRouteLimiters.test.js` [NEW]
  - `backend/test/unit/registrationInput.test.js` [NEW]
  - `frontend/src/app/pages/public/PublicCustomerPODocument.jsx`
  - `frontend/src/app/pages/public/PublicCustomerSODocument.jsx`
  - `frontend/src/app/pages/public/PublicPODocument.jsx`
  - `frontend/src/app/pages/public/PublicSODocument.jsx`
  - `frontend/src/app/pages/public/ReviewBAAPage.jsx`
  - `frontend/src/app/pages/users/registration/detail.jsx`
- **Deskripsi Perubahan & Fungsi**:
  - **Endpoint publik & tanpa login**: menambah batas laju (`publicFormLimiters.middleware.js`) serta validasi tipe input (`plainId.js`, `registrationInput.js`, `signatureInput.js`, `baaSignInput.js`) agar operator Mongo atau nilai bukan teks ditolak `400`.
  - **Dokumen publik**: tanda tangan SO/PO/PKS memeriksa format dan menolak jalur tanda tangan admin lain; respons BAA publik tidak lagi membawa id internal maupun isian yang disembunyikan, dan review internal dipindah ke `GET /documents/baa/review/:code`; penyimpanan BA dari link publik menurunkan pemilik dokumen dari tiket.
  - **Pendaftaran publik**: hanya field formulir yang disimpan, foto diperiksa, dan pencarian memakai regex yang di-escape.
  - **Mini App & login**: verifikasi Telegram menolak token bot kosong dan memakai `asyncHandler`; username/password wajib berupa teks.
  - **Tiket**: input tidak dipercaya divalidasi dan field status milik server diabaikan saat membuat tiket.
  - **Detail pendaftaran (frontend)**: pemuatan data bisa dibatalkan, data sensitif diambil setelah data dasar, dan menu aksi mengikuti hak akses.
  - **Test**: menambah test pengerasan untuk dokumen publik, injeksi operator, pendaftaran, Mini App, tiket, dan batas laju.

---

## 🌿 Branch: `issue-629` — Pada daftar Riwayat Pembayaran tambahkan kolom catatan untuk filter pencarian

### 📌 Informasi Issue

- **Nomor Issue**: #629
- **Judul Issue**: Pada daftar Riwayat pembayar tambahkan kolom catatan untuk filter pencarian
- **Status Branch**: `Sudah di-merge`

### 📅 Rincian Commit

#### [a7f72932] - resolve #629 - 11 Desember 2026, 16:09 WIB

- **Komponen yang Berubah**:
  - `backend/src/controllers/customer.controller.js`
  - `backend/src/controllers/customerPartner.controller.js`
  - `backend/src/controllers/customerSDN.controller.js`
  - `backend/src/controllers/document.controller.js`
  - `backend/src/controllers/financeCoa.controller.js`
  - `backend/src/controllers/financeJournal.controller.js`
  - `backend/src/controllers/financeLedger.controller.js`
  - `backend/src/controllers/mobileServiceChange.controller.js`
  - `backend/src/controllers/productDataAccess.controller.js`
  - `backend/src/controllers/productDedicatedInternet.controller.js`
  - `backend/src/controllers/radiusAuthentication.controller.js`
  - `backend/src/controllers/radiusSession.controller.js`
  - `backend/src/controllers/warehouseMutation.controller.js`
  - `backend/src/controllers/warehouseRequest.controller.js`
  - `backend/src/services/financeExpense.service.js`
  - `backend/src/services/financePayment.service.js`
  - `backend/src/services/hotspotUser.service.js`
  - `backend/src/services/hotspotVoucher.service.js`
  - `backend/src/services/purchaseOrder.service.js`
  - `backend/src/services/radiusAuthentication.service.js`
  - `backend/src/services/radiusSession.service.js`
  - `backend/src/services/salesOrder.service.js`
  - `backend/src/services/warehouseLocation.service.js`
  - `backend/src/services/workOrder.service.js`
  - `backend/src/utils/party-search.js`
  - `backend/test/integration/financePayment.tableFilter.test.js`
  - `backend/test/integration/radiusAuthentication.tableFilter.test.js` [NEW]
  - `frontend/src/app/pages/dashboards/radius/schema/sessionColumns.jsx`
  - `frontend/src/app/pages/finance/coa/detail/schema/columns.jsx`
  - `frontend/src/app/pages/finance/invoices/payments/schema/columns.jsx`
  - `frontend/src/app/pages/finance/invoices/payments/schema/columns.test.jsx`
  - `frontend/src/app/pages/finance/journals/schema/columns.jsx`
  - `frontend/src/app/pages/finance/ledger/schema/columns.jsx`
  - `frontend/src/app/pages/mobileApp/serviceChange/schema/columns.jsx`
  - `frontend/src/app/pages/network/radiusNonCustomer/schema/columns.jsx`
  - `frontend/src/app/pages/network/radiusSession/schema/columns.jsx`
  - `frontend/src/app/pages/services/activation/schema/columns.jsx`
  - `frontend/src/app/pages/services/activation/schema/poColumns.jsx`
  - `frontend/src/app/pages/services/activation/schema/soColumns.jsx`
  - `frontend/src/app/pages/services/broadband/schema/columns.jsx`
  - `frontend/src/app/pages/services/dataAccess/schema/columns.jsx`
  - `frontend/src/app/pages/services/dedicatedInternet/schema/columns.jsx`
  - `frontend/src/app/pages/services/hotspotUser/schema/columns.jsx`
  - `frontend/src/app/pages/services/hotspotVoucher/schema/columns.jsx`
  - `frontend/src/app/pages/services/workOrder/schema/columns.jsx`
  - `frontend/src/app/pages/users/customerPartner/schema/columns.jsx`
  - `frontend/src/app/pages/users/document/sdn/schema/columns.jsx`
  - `frontend/src/app/pages/users/unsubscribe/schema/columns.jsx`
  - `frontend/src/app/pages/warehouse/history/schema/columns.jsx`
  - `frontend/src/app/pages/warehouse/items/schema/allItemsColumns.jsx`
  - `frontend/src/app/pages/warehouse/items/schema/itemColumnsAvailable.jsx`
  - `frontend/src/app/pages/warehouse/mutation/schema/columns.jsx`
  - `frontend/src/app/pages/warehouse/request/schema/columns.jsx`
  - `frontend/src/components/shared/table/allAutocompleteColumns.test.jsx`
  - `frontend/src/components/shared/table/autocompleteUtils.js`
- **Deskripsi Perubahan & Fungsi**:
  - **Kolom Catatan di Riwayat Pembayaran**: menambah kolom `notes` yang bisa difilter pada daftar Riwayat Pembayaran faktur (`notes` ditambahkan ke daftar field di `financePayment.service.js`). Kolom penyetor dan catatan memakai tampilan teks terpotong (`TruncatedTextCell`).
  - **Filter autocomplete pada kolom relasi**: mengganti atau menambah filter `text-autocomplete` pada tabel-tabel layanan (broadband, akses data, dedicated internet, hotspot, aktivasi, work order), pengguna (pelanggan mitra, berhenti berlangganan, dokumen SDN), gudang (item, riwayat, mutasi, permintaan), keuangan (pembayaran, jurnal, buku besar, detail COA), radius, dan perubahan layanan mobile. Sumber pilihan baru di `autocompleteUtils.js`: profil broadband, titik POP, profil/lokasi/grup hotspot, dan lokasi gudang.
  - **Pencocokan persis di backend**: pilihan dari dropdown dicocokkan lewat kode/ID persis, sedangkan teks bebas tetap dicari dengan regex. Helper baru `resolvePartnerFilterIds`, `resolveAdminFilterIds`, dan `resolveVendorFilterIds` di `party-search.js` menggantikan pencarian yang sebelumnya ditulis ulang di banyak controller.
  - **Filter akun RADIUS**: filter `customer`, `pop`, `profile`, dan `bind_product` dipindah ke `buildAuthenticationTableFilter` di `radiusAuthentication.service.js`, dipakai daftar akun pelanggan dan non-pelanggan.
  - **Filter lain di service**: filter vendor pada daftar PO/SO vendor, pelanggan/nama tujuan pada work order, pencatat pada daftar pengeluaran, dan profil pada sesi RADIUS aktif.
  - **Pengamanan regex**: kata kunci pencarian profil hotspot dan lokasi gudang kini di-escape sebelum dipakai sebagai regex.
  - **Test**: menambah `radiusAuthentication.tableFilter.test.js` serta kasus uji pada `financePayment.tableFilter.test.js`, `columns.test.jsx` (Riwayat Pembayaran), dan `allAutocompleteColumns.test.jsx`.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul | Dampak Utama |
| ----- | ----- | ------------ |
| #627  | [Fix Bug] Tiket Survey | Endpoint publik, dokumen tanda tangan, pendaftaran, login Mini App, dan tiket lebih aman terhadap input tidak sah. |
| #629  | Kolom catatan pada Riwayat Pembayaran & filter pencarian | Pembayaran bisa dicari lewat catatan, dan filter kolom relasi di banyak tabel kini berupa pilihan autocomplete yang lebih akurat. |

### Kemampuan Baru Pengguna/Admin

- Admin dapat melihat dan menyaring Riwayat Pembayaran berdasarkan isi catatan.
- Admin dapat memilih pelanggan, mitra, vendor, karyawan, profil, paket, POP, atau lokasi langsung dari dropdown saat menyaring tabel.

### Bug Fix / Solusi Masalah

- Input operator atau bertipe salah pada endpoint publik, login, dan tiket kini ditolak, bukan diproses.
- Respons BAA publik tidak lagi membocorkan id internal dan isian yang disembunyikan.
- Filter kolom relasi yang memilih satu data kini tidak ikut mencocokkan data lain bernama mirip.
- Karakter khusus pada pencarian profil hotspot dan lokasi gudang tidak lagi diperlakukan sebagai pola regex.

### Menu/Fitur Baru

- Tidak ada menu baru. Fitur baru berupa kolom **Catatan** pada Riwayat Pembayaran dan filter autocomplete pada tabel yang sudah ada.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**: Filter autocomplete menawarkan pilihan data saat mengetik di kolom filter. Memilih satu pilihan menyaring tabel tepat ke data tersebut, sedangkan teks bebas tetap berfungsi sebagai pencarian sebagian.
- **Langkah Penggunaan (Tutorial)**:
  1. Buka daftar Riwayat Pembayaran faktur di menu Keuangan.
  2. Isi filter pada kolom **Catatan** untuk mencari pembayaran berdasarkan catatannya.
  3. Pada kolom **Pelaksana**, ketik nama lalu pilih karyawan dari dropdown.
