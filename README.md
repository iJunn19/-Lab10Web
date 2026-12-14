# Praktikum 12: Integrasi API dan Web Dinamis (REST API, JSON, Fetch/AJAX)

**Nama:** Afriza Zaenul Haqi  
**Kelas:** I251c  
**NIM:** 312510392  
**Mata Kuliah:** Pemrograman Web — S1 Teknik Informatika

---

## Deskripsi Proyek

Pengembangan lanjutan dari aplikasi modular PHP OOP (**Praktikum 10**) dan Sistem Autentikasi & Manajemen Sesi (**Praktikum 11**). Pada Praktikum 12 ini ditambahkan fitur pertukaran data secara _asynchronous_ menggunakan **REST API** berformat **JSON** serta **Fetch API (AJAX)** pada sisi frontend agar proses membaca dan menambah data dapat berjalan tanpa memuat ulang (_reload_) seluruh halaman.

---

## Struktur Direktori

```text
lab10_php_oop/
├── api/
│   └── artikel.php          # Endpoint REST API (GET, POST, PUT/PATCH, DELETE)
├── assets/
│   └── js/
│       └── artikel-api.js   # Script Fetch API untuk load & submit data secara dinamis
├── class/
│   ├── database.php         # Class koneksi database (MySQLi)
│   ├── form.php             # Class pembantu pembuatan form
│   └── Auth.php             # Class autentikasi & session
├── config/
│   └── database.php         # Konfigurasi koneksi database lokal
├── module/
│   ├── artikel/
│   │   └── api-demo.php     # Halaman frontend pemanggil API
│   ├── auth/
│   └── dashboard/
├── template/
├── index.php                # Routing utama aplikasi
├── .htaccess
└── README.md
```
