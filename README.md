# 🔔 Web Alarm Bersuara

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

> Aplikasi alarm berbasis web yang dapat berbunyi pada waktu yang telah ditentukan, langsung di browser tanpa perlu instalasi tambahan.

---

## 📋 Deskripsi

**Web Alarm Bersuara** adalah aplikasi alarm sederhana yang dibangun menggunakan teknologi web (HTML, CSS, dan JavaScript). Pengguna dapat mengatur waktu alarm, dan aplikasi akan memberikan notifikasi suara secara otomatis ketika waktu yang ditentukan tiba. Proyek ini memanfaatkan Web Audio API bawaan browser sehingga tidak memerlukan plugin atau library eksternal.

---

## ✨ Fitur

- ⏰ **Set Alarm** — Atur jam dan menit sesuai kebutuhan
- 🔊 **Suara Alarm** — Bunyi alarm otomatis menggunakan Web Audio API
- 🛑 **Stop Alarm** — Hentikan alarm dengan satu klik
- 🌙 **Tampilan Jam Digital** — Menampilkan waktu saat ini secara real-time
- 📱 **Responsif** — Dapat digunakan di desktop maupun smartphone

---

## 🖥️ Demo

Buka file `index.html` langsung di browser, atau jalankan dengan live server.

---

## 📁 Struktur Proyek

```
web-alarm-bersuara/
├── index.html       # Halaman utama aplikasi
├── style.css        # Tampilan dan desain UI
├── script.js        # Logika alarm dan Web Audio API
└── README.md        # Dokumentasi proyek
```

---

## 🚀 Cara Penggunaan

1. **Clone atau unduh** repositori ini:
   ```bash
   git clone https://github.com/username/web-alarm-bersuara.git
   ```

2. **Buka folder** proyek:
   ```bash
   cd web-alarm-bersuara
   ```

3. **Jalankan** file `index.html` di browser favorit kamu (Chrome, Firefox, Edge, dll.)

4. **Set waktu alarm** menggunakan input waktu yang tersedia

5. Klik tombol **"Aktifkan Alarm"** dan tunggu hingga alarm berbunyi!

---

## 🛠️ Teknologi yang Digunakan

| Teknologi | Kegunaan |
|-----------|----------|
| HTML5 | Struktur halaman web |
| CSS3 | Desain dan tampilan antarmuka |
| JavaScript | Logika alarm dan manipulasi waktu |
| Web Audio API | Menghasilkan suara alarm di browser |

---

## 📸 Tampilan Aplikasi

```
┌─────────────────────────────┐
│        🔔 Web Alarm         │
│                             │
│         14 : 30 : 05        │
│                             │
│   Set Alarm: [__:__]        │
│                             │
│   [ Aktifkan Alarm ]        │
│   [  Stop Alarm   ]         │
└─────────────────────────────┘
```

---

## ⚙️ Cara Kerja

1. Aplikasi menampilkan jam digital yang diperbarui setiap detik menggunakan `setInterval()`
2. Pengguna memilih waktu alarm melalui input `<input type="time">`
3. Setiap detik, waktu saat ini dibandingkan dengan waktu alarm yang diset
4. Jika waktu cocok, **Web Audio API** akan membangkitkan gelombang suara (oscillator) sebagai bunyi alarm
5. Pengguna dapat menekan tombol **Stop** untuk menghentikan alarm

---

## 🤝 Kontribusi

Kontribusi sangat terbuka! Silakan:

1. Fork repositori ini
2. Buat branch fitur baru (`git checkout -b fitur/nama-fitur`)
3. Commit perubahan (`git commit -m 'Menambahkan fitur baru'`)
4. Push ke branch (`git push origin fitur/nama-fitur`)
5. Buat Pull Request

---

## 👤 Pembuat

**Nama:** Muhammad Dihar  
**NIM:** 125300004  
**Mata Kuliah:** Bahasa Indonesia

---

## 📄 Lisensi

Proyek ini dibuat untuk keperluan tugas akademik.  
© 2026 — Web Alarm Bersuara
