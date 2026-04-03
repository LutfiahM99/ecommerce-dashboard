# Proyek Analisis Data: E-Commerce Public Dataset

## Deskripsi
Proyek ini merupakan hasil analisis data dari dataset publik E-Commerce Olist. Fokus utama dari analisis ini adalah untuk memahami performa penjualan produk, tren pendapatan perusahaan pada tahun 2018, serta melakukan segmentasi pelanggan menggunakan teknik Analisis RFM (Recency, Frequency, Monetary).

## Struktur Folder
- `dashboard/`: Berisi file `dashboard.py` dan `main_data.csv` yang digunakan untuk membuat dashboard interaktif.
- `data/`: Berisi dataset asli dalam format CSV yang digunakan dalam proses analisis.
- `notebook.ipynb`: Dokumentasi lengkap proses analisis data mulai dari Gathering, Assessing, Cleaning, hingga Exploratory Data Analysis (EDA).
- `README.md`: Instruksi proyek.
- `requirements.txt`: Daftar library Python yang dibutuhkan untuk menjalankan proyek.

## Setup Environment - Shell/Terminal
Jika Anda ingin menjalankan proyek ini di komputer lokal, ikuti langkah berikut:

1. **Membuat Virtual Environment (Opsional namun disarankan)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Untuk Mac/Linux
   venv\Scripts\activate     # Untuk Windows
2. **Instalasi Library**
   Pastikan Anda berada di direktori proyek, lalu jalankan:
   ```bash
   pip install -r requirements.txt