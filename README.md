# Kamasan Analytics 🔨
**"Tajam Menganalisis, Bijak Menyimpulkan"**

Kamasan Analytics adalah alat analisis teks kualitatif offline-first yang dirancang untuk membantu akademisi, peneliti, dan praktisi dalam memetakan konsep dan hubungan antar-kata dari dokumen teks (PDF, Word, TXT). Terinspirasi dari keahlian "Kamasan" (pandai besi) dari Biak, aplikasi ini menempa data mentah menjadi wawasan yang tajam.

## Fitur Utama
1. **Ekstraksi Konsep Otomatis:** Menggunakan TF-IDF untuk menemukan konsep paling penting dalam dokumen.
2. **Peta Jaringan Konsep (PMI):** Visualisasi interaktif yang menunjukkan kata mana yang sering muncul bersamaan (berdasarkan Pointwise Mutual Information).
3. **Kategorisasi Warna:** Node berwarna **Emas** untuk konteks Politik/Hukum, dan **Merah** untuk konteks Adat/Budaya.
4. **Kamus Istilah Lokal Dinamis:** Pengguna dapat menambahkan istilah khusus (misal: nama marga, tempat) agar tidak dibuang oleh sistem.
5. **Pencarian Konteks:** Mencari kata spesifik dan melihat kalimat aslinya.
6. **Ekspor Laporan:** Menyimpan hasil analisis ke format Markdown, HTML (untuk graf), dan Word (.docx).
7. **Riwayat Lokal:** Menyimpan riwayat analisis di database SQLite (offline, data aman di laptop).

## Cara Menjalankan Aplikasi
1. Pastikan Python sudah terinstall.
2. Buka folder `kamasan-analytics`.
3. Klik 2x file **`run_kamasan.bat`**.
4. Aplikasi akan otomatis terbuka di browser (http://localhost:8501).

## Struktur Folder
- `app.py`: Antarmuka utama Streamlit.
- `src/`: Berisi mesin analisis (`preprocessing.py`, `extraction.py`, `visualization.py`, `database.py`, `reporting.py`).
- `assets/`: Berisi logo Kamasan.
- `kamasan_data.db`: Database riwayat (dibuat otomatis).

---
*Dibangun untuk mendukung riset politik dan adat istiadat di Tanah Papua.*

---

## Two Versions of Kamasan Analytics

This repository contains the **Streamlit prototype** for offline-first text analysis (TF-IDF concept extraction, PMI concept network, local term dictionary, export to Word/HTML/Markdown).

A **Django web version** is deployed for the Faculty of Law at Universitas Cenderawasih (FH Uncen) and approved by the Dean for university presentation. It adds journal templates (FH Uncen, Pena Justisia, IJMMU), DeepSeek API summarization, a local Biak dictionary module, and document translation (Word/PDF).

Live demo (temporary Cloudflare Tunnel):  
https://senate-seattle-investment-advisory.trycloudflare.com/masuk/

> Note: This is a temporary Cloudflare Quick Tunnel link and changes whenever the server restarts. For the latest link, contact the project owner. The Django version is also available locally at `127.0.0.1:8001`.

### Features in the Django Version
- **MATA KAMASAN** — local AI chat grounded in 10 FH Uncen constitutional documents, with two simple modes: **AI Lokal** (offline) and **AI Online** (DeepSeek).
- **Kamus Biak** — initial seed dictionary (Bahasa Biak → Indonesia/English/Belanda/China/Jepang), with daily/formal categories.
- **Terjemah Dokumen** — upload Word/PDF, translate between Biak and Indonesian/English/Belanda/China/Jepang, download as Word/PDF/TXT.
- **Template Jurnal** — FH Uncen, Pena Justisia, IJMMU.
- **Paket Submission** — cover letter, title page, response to reviewers.

### Known Limitations
- Kamus Biak masih berupa seed awal (puluhan entri); terjemahan ke/dari Biak masih terbatas pada isi kamus.
- Terjemahan otomatis perlu ditinjau ulang untuk istilah hukum/adat sebelum digunakan resmi.
- Link demo memakai Cloudflare Quick Tunnel, sehingga berubah saat server restart.

## Siadik

Siadik is a separate educational administrative system for schools in Papua, currently in development. It is not yet published in this repository.
