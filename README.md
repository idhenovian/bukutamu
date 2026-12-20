## 📸 Tampilan Aplikasi

| Halaman Utama & Pilih Kategori | Validasi GPS & Geofencing (100m) |
| :---: | :---: |
| ![Halaman Utama](screenshots/home.png) | ![Validasi GPS](screenshots/verifikasi.png) |

| Form Tamu Khusus (Dinas/Instansi) | Form Tamu Umum (Wali Murid/Alumni) |
| :---: | :---: |
| ![Form Tamu Khusus](screenshots/tamu-khusus.png) | ![Form Tamu Umum](screenshots/tamu-umum.png) |
# 📖 Buku Tamu Digital - SD Negeri Cancung 1 Bubulan

Aplikasi web buku tamu digital berbasis **QR Code** untuk **SD Negeri Cancung 1 Bubulan** (Dukuh Rejo, Desa Cancung, Kecamatan Bubulan, Kabupaten Bojonegoro, Jawa Timur 62172). Aplikasi ini mempermudah pencatatan kunjungan tamu secara *paperless*, terstruktur, dan terverifikasi lokasi secara *real-time*.

🌐 **Akses Aplikasi:** [https://bukutamu.sdncancung1.sch.id](https://bukutamu.sdncancung1.sch.id)

---

## ✨ Fitur Utama

* **Dual Kategori Tamu:**
  * **Tamu Khusus:** Dikhususkan bagi tamu dinas/instansi (seperti Dinas, Puskesmas, SMP/MTs, Pengawas,dll.) dengan isian **NIP/NIK** dan **Instansi Asal**.
  * **Tamu Umum:** Dikhususkan bagi pengunjung umum dengan pilihan kategori (*Wali Murid*, *Alumni*, dan *Umum*).
* **Validasi Input Otomatis:**
  * Validasi NIP/NIK khusus angka (**16 digit** untuk NIK atau **18 digit** untuk NIP).
  * Validasi Nomor Telepon/WhatsApp khusus angka (minimal **11 digit**).
* **Verifikasi Lokasi (Geofencing GPS):**
  * Pembatasan radius lokasi maksimal **100 meter** dari titik koordinat SD Negeri Cancung 1 Bubulan untuk memastikan pengisian dilakukan di area sekolah.
  * Integrasi *reverse geocoding* menggunakan **OpenStreetMap (Nominatim API)** untuk menampilkan nama lokasi/sekolah secara otomatis bersama koordinat GPS.
* **Dokumentasi Foto Selfie:** Pengambilan foto langsung menggunakan kamera depan perangkat *(opsional)*.
* **Tanda Tangan Digital:** *Signature pad* responsif untuk tanda tangan langsung di layar ponsel/tablet *(opsional)*.
* **Integrasi Spreadsheet Otomatis:** Data kunjungan langsung tersimpan dan terpisah ke dalam *sheet* **`Tamu_Khusus`** dan **`Tamu_Umum`** melalui Google Apps Script.

---

## 🛠️ Teknologi yang Digunakan

* **Frontend:** HTML5, CSS3, JavaScript (Vanilla JS)
* **Backend & Database:** Google Apps Script & Google Sheets
* **Peta & Lokasi:** Geolocation API & OpenStreetMap Nominatim API
* **Hosting & Domain:** GitHub Pages + Custom Domain (`bukutamu.sdncancung1.sch.id`)

---

## 📂 Struktur File Utama

* `index.html` — Antarmuka utama form buku tamu, logika GPS, kamera selfie, *signature pad*, dan validasi input.
* `favicon` / ikon — Identitas visual aplikasi di tab browser dan *shortcut* perangkat.
* `README.md` — Dokumentasi proyek.

---

## 🚀 Pengaturan Backend (Google Apps Script)

1. Google Sheets **Extensions > Apps Script**.
2. Kode *backend* Apps Script **`setupSpreadsheet`** untuk membuat *sheet* **`Tamu_Khusus`** dan **`Tamu_Umum`** secara otomatis beserta *header* kolomnya.
3. **Deploy > New deployment > Web app** akses **Anyone** (*Siapa saja*).
4. Salin URL Web App yang dihasilkan dan hubungkan ke konfigurasi endpoint pada `index.html`.

---

## 🏫 Pengembang & Institusi

* **Institusi:** SD Negeri Cancung 1 Bubulan  
* **Alamat:** Desa Cancung Bubulan 62172
