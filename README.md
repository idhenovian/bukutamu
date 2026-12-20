![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![Google Apps Script](https://img.shields.io/badge/Backend-Google%20Apps%20Script-4285F4?logo=google&logoColor=white)
![Geofencing](https://img.shields.io/badge/Geofencing-Radius%20100m-brightgreen)
![Maintained?](https://img.shields.io/badge/Maintained%3F-yes-green)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-bukutamu.sdncancung1.sch.id-blue)](https://bukutamu.sdncancung1.sch.id)
## 📸 Tampilan Aplikasi

| Halaman Utama | Tamu Khusus  |
| :---: | :---: |
| <img src="screenshot1.jpg" width="260" alt="Screenshot 1"> | <img src="screenshot2.jpg" width="260" alt="Screenshot 2"> |

| Tamu Umum | Tanda Tangan & Foto Selfie |
| :---: | :---: |
| <img src="screenshot3.jpg" width="260" alt="Screenshot 3"> | <img src="screenshot4.jpg" width="260" alt="Screenshot 4"> |

<p align="center">
  <b>Tanda Tangan Digital & Kamera Selfie</b><br>
  <img src="screenshot5.jpg" width="260" alt="Screenshot 5">
</p>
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
