# Kamasan Analytics 🔨
**"Tajam Menganalisis, Bijak Menyimpulkan"**

Kamasan Analytics adalah alat analisis teks kualitatif offline-first yang dirancang untuk membantu akademisi, peneliti, dan praktisi dalam memetakan konsep dan hubungan antar-kata dari dokumen teks (PDF, Word, TXT). Terinspirasi dari keahlian "Kamasan" (pandai besi) dari Biak, aplikasi ini menempa data mentah menjadi wawasan yang tajam.

## Fitur Utama (Versi Streamlit)
1. **Ekstraksi Konsep Otomatis:** Menggunakan TF-IDF untuk menemukan konsep paling penting dalam dokumen.
2. **Peta Jaringan Konsep (PMI):** Visualisasi interaktif yang menunjukkan kata mana yang sering muncul bersamaan.
3. **Kategorisasi Warna:** Node berwarna Emas untuk konteks Politik/Hukum, Merah untuk Adat/Budaya.
4. **Kamus Istilah Lokal Dinamis.**
5. **Pencarian Konteks.**
6. **Ekspor Laporan:** Markdown, HTML, Word (.docx).
7. **Riwayat Lokal:** SQLite (offline, data aman di laptop).

## Cara Menjalankan
1. Pastikan Python terinstall.
2. Buka folder `kamasan-analytics`.
3. Klik 2x `run_kamasan.bat`.
4. Aplikasi terbuka di browser (http://localhost:8501).

---

## Two Versions of Kamasan Analytics

Repo ini berisi **prototipe Streamlit** untuk analisis teks offline-first.

**Versi Django (web)** — kode lengkap ada di repo terpisah:
👉 **https://github.com/KayGanas30/kamasan-django**

Versi Django dikembangkan untuk Fakultas Hukum Universitas Cenderawasih (FH Uncen) dan mencakup:
- **MATA KAMASAN** — AI chat lokal (AI Lokal via Ollama / AI Online via DeepSeek) dengan konteks 10 dokumen konstitusi FH Uncen.
- **Kamus Biak** — **2.430 entri** (Suparno 1977, Oxford Biak Database, seed Kejadian 1–4), multi-bahasa (Indonesia, Inggris, Belanda, China, Jepang), dengan kategori sehari-hari/formal dan status validasi.
- **Terjemah Dokumen** — unggah Word/PDF, terjemahkan dua arah (Biak ↔ Indonesia/Inggris/Belanda/China/Jepang), unduh Word/PDF/TXT, dilengkapi Cek Cakupan Kamus.
- **Template Jurnal** — FH Uncen, Pena Justisia, IJMMU.
- **Paket Submission** — cover letter, title page, response to reviewers.

### Live Demo (Django Version)
https://senate-seattle-investment-advisory.trycloudflare.com/masuk/

> Catatan: ini link Cloudflare Quick Tunnel sementara dan berubah setiap server restart. Untuk link terbaru, hubungi pemilik proyek.

### Known Limitations
- Kamus Biak masih dalam tahap validasi penutur asli (`status_validasi: belum`).
- Terjemahan otomatis perlu ditinjau ulang untuk istilah hukum/adat.
- Link demo memakai Quick Tunnel (sementara).

## Siadik
Sistem administrasi pendidikan pendukung/backup SIAKAD FH Uncen, masih dalam pengembangan, belum dipublikasikan di repo ini.

---
*Dibangun untuk mendukung riset hukum, politik, dan adat istiadat di Tanah Papua.*
