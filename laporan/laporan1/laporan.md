# Laporan Modul 1: Perkenalan Laravel
**Mata Kuliah:** Workshop Web Lanjut   
**Nama:** [Naiza Fitri]  
**NIM:** [2024573010104]  
**Kelas:** [TI 2B]  

---

## Abstrak 
Tuliskan ringkasan singkat tentang isi laporan ini dan tujuan Anda membuat laporan.
jawab :
Laporan ini membahas pengenalan framework Laravel mulai dari konsep dasar, struktur folder, komponen utama seperti Blade, Eloquent, Routing, sampai alur kerja MVC. Di dalamnya juga dijelaskan bagaimana cara kerja Laravel dalam menangani request dan response, serta kelebihan dan kekurangan framework ini jika dipakai untuk pengembangan aplikasi web.
Tujuannya adalah untuk memahami dasar-dasar penggunaan Laravel, mengenal struktur serta fitur-fitur yang ada di dalamnya, dan menjelaskan bagaimana alur kerja MVC berjalan pada framework ini.

---

## 1. Pendahuluan
- Tuliskan teori perkenalan tentang laravel
- Apa itu Laravel?
Laravel adalah framework PHP open-source yang dirancang untuk memudahkan pengembangan aplikasi web. Framework ini menyediakan berbagai fitur bawaan seperti sistem routing, template engine (Blade), ORM (Eloquent), dan alat bantu command line (Artisan) sehingga developer bisa membangun aplikasi dengan lebih cepat, rapi, dan terstruktur.

- Karakteristik utama (MVC, opinionated, dsb.)
Laravel menggunakan pola arsitektur Model-View-Controller (MVC), sehingga kode program bisa terorganisir dengan jelas antara logika bisnis, tampilan, dan data. Laravel juga termasuk framework yang opinionated, artinya ia membawa aturan dan konvensi tertentu agar developer menulis kode dengan cara yang konsisten. Selain itu, Laravel punya banyak fitur bawaan seperti sistem autentikasi, migrasi database, dan testing yang sangat membantu dalam proses development.

- Untuk jenis aplikasi apa Laravel cocok?
Laravel cocok digunakan untuk membangun berbagai macam aplikasi web, mulai dari yang sederhana seperti blog, website portofolio, hingga aplikasi berskala besar seperti sistem manajemen, e-commerce, maupun aplikasi enterprise. Fleksibilitas dan banyaknya paket/library pendukung membuat Laravel dapat diandalkan baik untuk project kecil maupun besar.

---

## 2. Komponen Utama Laravel (ringkas)
Tuliskan penjelasan singkat (1–3 kalimat) untuk tiap komponen berikut:
- Blade (templating)
Blade adalah engine templating bawaan Laravel yang memudahkan kita membuat tampilan dengan sintaks sederhana dan mendukung reuse komponen.

- Eloquent (ORM)
Eloquent berfungsi sebagai ORM (Object Relational Mapping) untuk mempermudah interaksi dengan database menggunakan model, tanpa perlu query SQL mentah.

- Routing
Routing mengatur jalur (URL) yang diakses user dan menentukan fungsi atau controller mana yang harus dijalankan.

- Controllers
Controller menjadi penghubung antara routing dengan logika aplikasi, sehingga kode lebih terstruktur dan rapi.

- Migrations & Seeders
Migration dipakai untuk mengatur struktur database secara versioning, sedangkan Seeder digunakan untuk mengisi data awal ke tabel.

- Artisan CLI
Artisan adalah command line tool di Laravel untuk menjalankan perintah otomatis, seperti membuat model, controller, atau migration.

- Testing (PHPUnit)
untuk menguji kode aplikasi agar lebih stabil dan bebas bug.

---

## 3. Berikan penjelasan untuk setiap folder dan files yang ada didalam struktur sebuah project laravel.
jawab :
app/ — Tempat kode aplikasi utama (Models, Http/Controllers, Http/Middleware). Di sinilah logika bisnis umumnya ditempatkan.

bootstrap/ — File bootstraping aplikasi, termasuk app.php yang memuat autoload dan inisialisasi framework.

config/ — Berisi file konfigurasi aplikasi (database, mail, cache, dan lain-lain).

database/ — Berisi migration, seeders, dan factories untuk pengelolaan database dan data uji.

public/ — Root publik aplikasi (entry point index.php), tempat file statis seperti gambar, CSS, dan JS diletakkan.

resources/ — Berisi view (Blade), aset mentah (SASS/JS) dan file bahasa (translations).

routes/ — File definisi routing (web.php, api.php, dsb.) yang mengarahkan URL ke controller.

storage/ — Penyimpanan file sementara, logs, cache, dan file yang di-upload.

tests/ — Kumpulan kasus uji (feature & unit tests) untuk memastikan fungsi aplikasi berjalan benar.

vendor/ — Dependensi Composer (jangan di-commit kalau menggunakan gitignore).

.env — File environment untuk konfigurasi sensitif (database, API keys). Jangan dibagikan ke publik.

---

## 4. Diagram MVC dan Cara kerjanya

> Letakkan gambar di dalam folder `laporan1/gambar/`. Kemudian masukkan gambar tersebut ke laporan. 

![alt text](<gambar/alur kerja MVC.jpeg>)

cara kerja MVC
user 
ngirim request ke aplikasi lewat URL, misalnya buka halaman tertentu. Request ini pertama kali diterima sama Controller.

Controller 
kemudian contoller mengecek kebutuhan data. Kalau butuh data dari database, controller akan minta ke Model. Model inilah yang bertugas ngurusin interaksi ke database,Setelah Model kasih data ke Controller, data tersebut diproses sesuai logika aplikasi. Lalu Controller akan ngoper data itu ke View.

View 
bertugas menampilkan data dalam bentuk tampilan yang enak dilihat user (biasanya HTML, CSS, JS). Setelah itu hasilnya dikirim balik ke User.

---

## 6. Kelebihan & Kekurangan (refleksi singkat)
- Kelebihan Laravel menurut Anda
jawab :
Laravel punya banyak kelebihan yang bikin framework ini populer. Fitur-fiturnya lengkap banget sehingga kita nggak perlu ngerjain semuanya dari nol. Sintaksnya juga gampang dipahami, jadi enak buat dipelajari terutama untuk mahasiswa yang baru belajar. Selain itu, dokumentasi resminya jelas dan komunitasnya besar, jadi kalau kita nemu error atau bingung biasanya gampang cari solusinya. Laravel juga sudah support banyak hal modern kayak autentikasi, API, sampai queue, jadi lebih praktis kalau mau bikin aplikasi yang agak kompleks.

- Hal yang mungkin menjadi tantangan bagi pemula
jawab :
Tapi Laravel juga punya beberapa kekurangan. Kalau dipakai untuk project kecil yang simpel, framework ini sering terasa terlalu berat karena fiturnya terlalu banyak. Buat pemula juga kadang membingungkan, apalagi dengan istilah teknis seperti middleware, service container, atau relasi di Eloquent. Selain itu, performanya bisa lebih lambat dibanding framework yang lebih ringan, apalagi kalau server yang dipakai spesifikasinya pas-pasan.

---

## 7. Referensi
Cantumkan sumber yang Anda baca (buku, artikel, dokumentasi) — minimal 2 sumber. Gunakan format sederhana (judul — URL).
jawab :
Apa itu Laravel: fitur utama, contoh penggunaan, dan kelebihannya
https://www.hostinger.com/id/tutorial/apa-itu-laravel#Cara_kerja_Laravel

Apa Itu Laravel? Fitur, Kelebihan dan Kekurangannya
https://www.jagoanhosting.com/blog/framework-laravel/

