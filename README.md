# Survey Kepuasan Fasilitas Kampus ITSB 2026

> Exploratory Data Analysis (EDA) hasil survey kepuasan fasilitas Kampus Institut Teknologi Sains Bandung (ITSB) — Kelompok 7, Program Studi Sains Data.

---

## Anggota Kelompok 7

| Nama | NIM |
|------|-----|
| Putri Adria Garini | 52250002 |
| Yosef Teofani Tamba | 52250007 |
| Jihan Ramadhani Deandri | 52250024 |
| Hanafi Malik Rifai | 52250032 |

---

## Deskripsi Project

Survey ini mengukur tingkat kepuasan civitas akademika terhadap **15 indikator fasilitas kampus ITSB** menggunakan skala Likert 1–5. Data dikumpulkan secara online pada periode **April – Mei 2026** dengan total **127 responden** dari 4 segmen: Mahasiswa, Tamu/Pengunjung, Orang Tua Mahasiswa, dan Calon Mahasiswa.

---

## Temuan Utama

| Metrik | Nilai |
|--------|-------|
| Total Responden | 127 |
| Rata-rata Keseluruhan | 3.69 / 5.00 |
| Skor Tertinggi | Q12: Mushola (3.95) |
| Skor Terendah | Q8: WiFi & Internet (3.07) |

- **WiFi** adalah keluhan terbesar — kata "wifi" muncul **26 kali** dalam kolom saran
- **eCampuz / Portal Akademik** (3.28) sering error saat pengumpulan ujian
- **Tamu/Pengunjung** lebih puas dari mahasiswa, terutama di aspek WiFi (3.91 vs 2.90)

---

## Isi Repository

```
📁 survey-fasilitas-itsb-2026/
├── 📊 Dataset_Kuesioner.xlsx       # Dataset mentah hasil Google Forms
├── 📓 EDA_Survey_ITSB.ipynb        # Notebook EDA lengkap (Python, Google Colab)
├── 📄 Laporan_Survey_ITSB.docx     # Laporan penelitian lengkap
└── 📽️ PPT_TSS_KEL_7.pptx           # Slide presentasi
```

---

## Cara Menjalankan Notebook

1. Buka [Google Colab](https://colab.research.google.com)
2. Upload file `EDA_Survey_ITSB.ipynb`
3. Jalankan cell pertama → upload `Dataset_Kuesioner.xlsx` saat diminta
4. **Run All** untuk menghasilkan semua visualisasi

### Library yang digunakan

```python
pandas
numpy
matplotlib
seaborn
scipy
collections
```

---

## 15 Indikator Survey

| Kode | Indikator |
|------|-----------|
| Q1 | Kebersihan Kampus |
| Q2 | Ruang Kelas |
| Q3 | Laboratorium |
| Q4 | Peralatan Laboratorium |
| Q5 | Perpustakaan |
| Q6 | Kantin & Kafetaria |
| Q7 | Toilet & Kamar Mandi |
| Q8 | WiFi & Internet |
| Q9 | eCampuz / Portal Akademik |
| Q10 | Area Parkir |
| Q11 | Ruang Diskusi |
| Q12 | Mushola / Tempat Ibadah |
| Q13 | Fasilitas Olahraga |
| Q14 | Keamanan Kampus |
| Q15 | Layanan Administrasi |

---

## Rekomendasi

| Prioritas | Rekomendasi |
|-----------|-------------|
| Tinggi | Upgrade infrastruktur WiFi kampus & server eCampuz |
| Sedang | Tambah ruang kelas / gedung baru |
| Sedang | Perbaikan rutin toilet: tisu, kebersihan, loker |
| Jangka Panjang | Bangun fasilitas olahraga (lapangan multifungsi) |

---

## Referensi

1. Sugiyono. (2019). *Metode Penelitian Kuantitatif, Kualitatif, dan R&D*. Alfabeta, Bandung.
2. Likert, R. (1932). A technique for the measurement of attitudes. *Archives of Psychology*, 22(140), 1–55.
3. Briyantoro, M., et al. (2023). Analisis Pengaruh Fasilitas Kampus dan Pelayanan Akademik Terhadap Kepuasan Mahasiswa. *CEMERLANG*, 3(1), 131–140.
4. Meilida, E. S., et al. (2025). Pendekatan Statistik Deskriptif: Analisis Kepuasan Mahasiswa terhadap Fasilitas Kampus. *JURRIPEN*. https://prin.or.id/index.php/JURRIPEN/article/view/5419

---

*Institut Teknologi Sains Bandung · Sains Data · 2026*
