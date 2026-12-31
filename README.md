# Tugas Pemrograman Berbasis Web — Pertemuan Minggu 13 (Materi 13: Set Up with Git and GitHub)

## Identitas Mahasiswa

| Keterangan | Detail |
| --- | --- |
| **Nama** | Muhammad Handy Sebastian |
| **NIM** | A11.2025.16290 |
| **Kelas** | A11.43UG1 |
| **Mata Kuliah** | PEMROGRAMAN BERBASIS WEB |
| **Pertemuan** | Minggu 13 — Materi 13: Set Up with Git and GitHub |

## Deskripsi Projek

Website **My Daily Journal** yang dikelola menggunakan *version control* **Git** dan di-*hosting* pada repositori **GitHub**. Pada pertemuan ini projek disiapkan (*set up*) agar perubahan kode dapat dicatat melalui *commit*, dikelola dengan *branch*, dan disinkronkan ke repositori *remote* GitHub. Aplikasi menggunakan PHP dan database MySQL (`webdailyjournal`).

## Preview

Website dapat diakses melalui: [http://bastiandailyjournal.free.nf](http://bastiandailyjournal.free.nf)

### Credential Demo

| Keterangan | Detail |
| --- | --- |
| **Username** | `admin` |
| **Password** | `123456` |

## Penugasan

1. **Instalasi & Konfigurasi Git**
   - Memasang Git dan mengatur identitas pengguna (`git config --global user.name` dan `user.email`).
2. **Inisialisasi Repositori Lokal**
   - Menjalankan `git init` pada direktori projek, lalu menambahkan file dengan `git add` dan menyimpannya dengan `git commit`.
3. **Pembuatan Repositori GitHub**
   - Membuat repositori baru di GitHub sebagai *remote* penyimpanan projek.
4. **Sinkronisasi ke GitHub**
   - Menghubungkan repositori lokal ke GitHub dengan `git remote add origin` dan mengunggah kode menggunakan `git push`.
5. **Pengelolaan Perubahan**
   - Mencatat perubahan projek secara berkala melalui *commit* dan memantau riwayatnya dengan `git log` serta `git status`.
