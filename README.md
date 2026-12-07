# MKSI - Manajemen Keamanan Sistem Informasi
## Studi Implementasi Manajemen Risiko: Jaya Sengon Gebang (SENGONIS)

---

### 📋 Ringkasan Proyek

| Item | Detail |
|------|--------|
| **Mata Kuliah** | Manajemen Keamanan Sistem Informasi (KSF 1408) |
| **Semester** | Gasal 2026-2027 |
| **Kelompok** | Kelompok 3 |
| **Anggota** | David Dwi Wahyudi (252410103005), Vincent Alexander (252410103018), Rafael Ababil Ainur Hadi (252410103027), Andro Mahesha Aprian (252410103057) |
| **Organisasi** | Jaya Sengon Gebang (Owner: Ibu Siti Robiatul Laili) |
| **Lokasi** | Dusun Krajan, Klungkung, Kec. Patrang, Kab. Jember, Jawa Timur |
| **Sistem** | SENGONIS (Laravel) - Aplikasi web pengelolaan perkebunan sengon |
| **Metode** | Observasi langsung, wawancara terstruktur, studi dokumen |

---

### 📁 Struktur Direktori

```
mksi/
├── docs/
│   ├── PANDUAN_TUGAS.pdf          # Panduan RTM dari dosen
│   ├── LAPORAN_Kelompok_3.pdf     # Laporan akhir (PDF final)
│   ├── RTM_Kelompok_3.docx        # RTM dalam format Word
│   └── Sengonis_Manajemen_Risiko.pptx  # Presentasi
├── notebooks/
│   └── analisis_risiko.ipynb      # Notebook analisis & revisi laporan
├── src/                           # (Opsional) Kode pendukung analisis
├── data/                          # (Opsional) Data mentah observasi/wawancara
└── README.md                      # File ini
```

---

### 📄 Deliverables

| File | Deskripsi | Status |
|------|-----------|--------|
| `docs/LAPORAN_Kelompok_3.pdf` | Laporan lengkap 6 bab + lampiran | ✅ Selesai |
| `docs/RTM_Kelompok_3.docx` | RTM format Word (template pengumpulan) | ✅ Selesai |
| `docs/Sengonis_Manajemen_Risiko.pptx` | Slide presentasi 19 halaman | ✅ Selesai |

---

### 🔍 Ringkasan Temuan Utama

**Organisasi**: Jaya Sengon Gebang - usaha budidaya sengon & penjualan kayu milik Ibu Siti

**Sistem**: SENGONIS (Laravel) - masih tahap pengembangan, dirancang untuk:
- Pencatatan tanaman, pemeliharaan, kematian, panen
- Transaksi pembelian & pembayaran kayu
- Prediksi volume panen (Random Forest Regression)
- Estimasi kerugian kematian tanaman

**8 Aset Informasi (A1–A8)**:
- A1: Inventaris blok & data tanaman
- A2: Catatan kematian pohon
- A3: Pembelian & pembayaran (keuangan)
- A4: Akun, kredensial, jejak perubahan
- A5: Basis data, salinan, ekspor
- A6: Data historis & model prediksi
- A7: Internet & API cuaca (Open-Meteo)
- A8: Ponsel & perangkat petugas

**8 Risiko (R1–R8)**:
| ID | Risiko | Likelihood | Dampak | Skor | Prioritas |
|----|--------|------------|--------|------|-----------|
| R1 | Akses tidak sah ke akun | 4 | 5 | 20 | 🔴 Tinggi |
| R2 | Data hilang/rusak (no backup) | 3 | 5 | 15 | 🔴 Tinggi |
| R3 | Data keuangan salah/dimanipulasi | 3 | 4 | 12 | 🟡 Sedang |
| R4 | Kesalahan input petugas | 3 | 4 | 12 | 🟡 Sedang |
| R5 | Salah konfigurasi produksi | 3 | 3 | 9 | 🟡 Sedang |
| R8 | Kebocoran data ekspor CSV | 3 | 3 | 9 | 🟡 Sedang |
| R6 | Gangguan koneksi/API cuaca | 2 | 3 | 6 | 🟢 Rendah |
| R7 | Prediksi menyesatkan | 2 | 3 | 6 | 🟢 Rendah |

**Strategi Pengendalian**:
- **Segera (1-2 minggu)**: Hapus akun contoh, batasi login, APP_DEBUG=false, HTTPS, ekspor CSV hanya Owner
- **Menengah (1-3 bln)**: Backup harian 3-2-1, jejak audit, SOP harian, pelatihan, verifikasi mingguan
- **Panjang (3-12 bln)**: Kebijakan formal, risk register, 2FA Owner, audit internal tahunan

---

### 🛠️ Setup Environment

```bash
# Masuk ke direktori proyek
cd /home/podi/Projects/03-projects/cysec/mksi

# Buat virtual environment (opsional)
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies untuk notebook
pip install jupyter pandas numpy matplotlib seaborn pymupdf python-docx python-pptx

# Jalankan notebook
jupyter notebook notebooks/analisis_risiko.ipynb
```

---

### 📓 Notebook Analisis (`notebooks/analisis_risiko.ipynb`)

Notebook ini memudahkan:
- Ekstrak & analisis teks dari PDF/DOCX/PPTX
- Visualisasi matriks risiko (heatmap likelihood vs dampak)
- Perbandingan skor risiko sebelum/sesudah kontrol
- Revisi laporan dengan version control yang jelas
- Generate ulang tabel/figur untuk presentasi

---

### 📚 Referensi Teori

1. **NIST SP 800-30 Rev.1** - Guide for Conducting Risk Assessments
2. **NIST CSF 2.0** - Cybersecurity Framework (6 fungsi: Govern, Identify, Protect, Detect, Respond, Recover)
3. **NIST AI RMF 1.0** - AI Risk Management Framework (validasi model Random Forest)
4. **ISO/IEC 27005** - Information security risk management (referensi tambahan)

---

### 📅 Timeline Pengumpulan

| Acara | Tanggal |
|-------|---------|
| RTM Dirilis | 12 November 2026 |
| Deadline Upload PDF | Jumat, 27 November 2026, 22:00 WIB |
| Presentasi Kelas | 30 Nov - 7 Des 2026 |

---

### 👥 Kontak

- **Dosen Pengampu**: Antonius CP, Fadhel, Rizky Atmoko
- **Owner Organisasi**: Ibu Siti Robiatul Laili (Jaya Sengon Gebang)

---

*Dibuat untuk memudahkan revisi, kolaborasi, dan pengumpulan tugas MKSI Kelompok 3.*