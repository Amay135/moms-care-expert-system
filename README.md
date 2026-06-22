# Mom's Care - Sistem Pakar Kesehatan Ibu Hamil 

Mom's Care adalah platform kesehatan digital yang dirancang khusus untuk membantu ibu hamil dalam menjaga kesehatan mereka. Aplikasi ini dilengkapi dengan fitur sistem pakar berbasis *Artificial Intelligence* (menggunakan algoritma **Forward Chaining**) untuk mendiagnosa keluhan/penyakit selama masa kehamilan berdasarkan gejala dan trimester.

## Fitur Utama

* **Sistem Pakar Diagnosa:** Analisis penyakit berdasarkan gejala yang dialami ibu hamil menggunakan metode *Forward Chaining*.
* **Kalender Kehamilan Interaktif:** Kalender visual yang dapat diputar (interaktif) untuk menghitung dan melacak usia kandungan.
* **Unduh Hasil Diagnosa:** Pengguna dapat mengunduh hasil diagnosa dan saran penanganan dalam format PDF.
* **Artikel Edukasi:** Menyediakan informasi dan artikel bermanfaat seputar kesehatan kehamilan.
* **Antarmuka Responsif:** Dibangun menggunakan React dan Bootstrap untuk pengalaman pengguna yang nyaman di berbagai perangkat.

## Teknologi yang Digunakan

**Frontend:**
* React.js
* React Router DOM (Navigasi)
* Bootstrap (Styling & UI Components)
* Axios (HTTP Client)
* jsPDF (Eksport dokumen ke PDF)

**Backend:**
* Python 3
* Flask & Flask-CORS (REST API)
* MySQL Connector (Koneksi Database)

**Database:**
* MySQL

## Cara Instalasi dan Menjalankan Proyek Secara Lokal

Ikuti langkah-langkah di bawah ini untuk menjalankan aplikasi di komputer Anda.

### 1. Persiapan Database
1. Pastikan Anda telah menginstal MySQL Server dan berjalan di komputer Anda.
2. Buat database baru bernama `moms_care`:
   ```sql
   CREATE DATABASE moms_care;

**1. Import skema dan data awal menggunakan file migrations.sql yang tersedia di repositori ini.**

**2. Menjalankan Backend (Flask API)**
Buka terminal baru dan masuk ke direktori backend (tempat file app.py berada).

(Opsional namun disarankan) Buat virtual environment Python:
```
python -m venv venv
source venv/bin/activate  # Untuk Linux/Mac
venv\Scripts\activate     # Untuk Windows
```

**3. Install dependencies yang dibutuhkan:**
```
pip install flask flask-cors mysql-connector-python
```

**4. Sesuaikan konfigurasi database di dalam file app.py pada bagian DB_CONFIG (host, user, password) dengan kredensial MySQL Anda.**

**5. Jalankan server backend:**
```
python app.py
```

Buka browser dan akses URL yang diberikan (biasanya http://localhost:5173 atau http://localhost:3000).
