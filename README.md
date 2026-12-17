# HoaxLens ID — Chrome Extension (Manifest V3)

**HoaxLens ID** adalah ekstensi Google Chrome untuk mendeteksi indikasi berita hoaks berbahasa Indonesia secara instan langsung dari browser menggunakan model **SVM + TF-IDF**.

---

## Fitur Utama

1. **Analisis Halaman Aktif**
   - Mendeteksi URL artikel berita yang sedang dibuka di tab browser (`http://` / `https://`) dan menampilkan hasil verifikasi serta tingkat keyakinannya.
2. **Input Teks Manual**
   - Menempelkan judul (opsional) dan isi teks berita atau pesan berantai secara manual untuk dianalisis.
3. **Cek Cepat via Klik Kanan (*Context Menu*)**
   - Blok teks di halaman web mana pun, klik kanan, lalu pilih **"Periksa Hoaks dengan HoaxLens ID"** untuk melihat hasil melalui notifikasi Chrome.
4. **Pengaturan & Status Layanan**
   - Mendukung **Mode Gelap** (*Dark Mode*), pemantauan status server secara *real-time*, serta tautan langsung ke [Web Dashboard HoaxLens](https://hoaxlens-frontend.vercel.app).

---

## Cara Memasang Ekstensi

1. **Unduh repositori ini**
   - Klik **Code → Download ZIP** lalu ekstrak, atau jalankan:
     ```bash
     git clone <URL_REPO_GITHUB_ANDA>
     ```
2. **Buka halaman ekstensi Chrome**
   - Buka Google Chrome dan akses `chrome://extensions/`.
3. **Aktifkan Developer Mode**
   - Nyalakan sakelar **Developer mode** (Mode pengembang) di pojok kanan atas.
4. **Muat Ekstensi**
   - Klik tombol **Load unpacked** di pojok kiri atas, lalu pilih folder proyek ekstensi ini (folder yang berisi `manifest.json`).
5. **Pin ke Toolbar (Opsional)**
   - Klik ikon puzzle (*Extensions*) di pojok kanan atas Chrome dan sematkan **HoaxLens ID** agar mudah diakses.

---

## Cara Menggunakan

### 1. Memeriksa Halaman Berita yang Sedang Dibuka
1. Buka artikel berita di tab browser.
2. Klik ikon **HoaxLens ID** di toolbar Chrome.
3. Pada tab **Halaman Aktif**, klik tombol **Periksa Halaman Ini**.
4. Tunggu beberapa saat hingga hasil analisis dan skor probabilitas muncul.

### 2. Memeriksa Teks Secara Manual
1. Buka popup **HoaxLens ID**, lalu pilih tab **Input Teks**.
2. Masukkan **Judul Berita (Opsional)** dan tempelkan naskah pada kolom **Isi Berita**.
3. Klik **Analisis Teks Berita**.

### 3. Memeriksa Teks dengan Klik Kanan
1. Blok/seleksi teks mencurigakan di halaman web mana pun.
2. Klik kanan pada teks tersebut, lalu pilih **Periksa Hoaks dengan HoaxLens ID**.
3. Hasil analisis akan muncul melalui notifikasi Chrome dan dapat dilihat kembali di tab **Input Teks** saat popup dibuka.

---
