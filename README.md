# Asisten Ekstraksi & Audit Pesanan Transaksi Berbasis Generative AI

Aplikasi berbasis **Python, Streamlit, dan Google Gemini** untuk mengubah teks pesanan transaksi tidak terstruktur menjadi data terstruktur dalam format JSON yang tervalidasi.

Aplikasi ini dirancang untuk membantu proses pencatatan dan pemeriksaan pesanan secara otomatis melalui ekstraksi informasi menggunakan Large Language Model (LLM), penyamaran data sensitif (PII Masking), audit perhitungan transaksi secara deterministik, serta pemantauan penggunaan token dan estimasi biaya API.

## Fitur Utama

### 1. Structured Output & Few-Shot Prompting

- Mengekstrak informasi pesanan dari teks tidak terstruktur.
- Mengidentifikasi nama item, kuantitas, harga satuan, dan total transaksi.
- Menggunakan model `gemini-3.8-flash`.
- Menghasilkan output terstruktur berdasarkan skema Pydantic.
- Menerapkan Few-Shot Prompting untuk membantu meningkatkan konsistensi hasil ekstraksi.

### 2. PII Sanitizer (Data Privacy)

- Mendeteksi nomor telepon dan nomor rekening dalam teks pesanan.
- Melakukan masking terhadap informasi sensitif sebelum data dikirim ke LLM.
- Mengurangi risiko tereksposnya Personally Identifiable Information (PII).

### 3. Deterministic Arithmetic Audit

- Melakukan pemeriksaan aritmatika secara otomatis.
- Membandingkan total hasil perhitungan sistem dengan total yang diklaim pelanggan.
- Menghasilkan status audit:
  - `SESUAI`: Total transaksi sesuai dengan hasil perhitungan.
  - `SELISIH_HITUNG`: Terdapat perbedaan antara total sistem dan total klaim pelanggan.
  - `TOTAL_TIDAK_TERCANTUM`: Pelanggan tidak mencantumkan total transaksi.

### 4. Cost Governance & Graceful Fallback

- Memantau penggunaan token selama sesi aplikasi.
- Menampilkan estimasi biaya penggunaan API.
- Memberikan peringatan ketika penggunaan mendekati batas anggaran.
- Menyediakan fallback parser lokal ketika layanan LLM tidak dapat digunakan.

### 5. Automated Regression Testing

Menyediakan pengujian otomatis menggunakan dataset `regression_tests.json`, meliputi:

- Skenario pesanan normal.
- Skenario kesalahan perhitungan.
- Pengujian privasi dan PII masking.
- Pengujian ketahanan terhadap Prompt Injection.

---

## Teknologi yang Digunakan

| Teknologi         | Fungsi                                         |
| ----------------- | ---------------------------------------------- |
| Python            | Bahasa pemrograman utama                       |
| Streamlit         | Framework antarmuka aplikasi web               |
| Google Gemini API | Pemrosesan teks menggunakan Generative AI      |
| Pydantic          | Validasi dan struktur data                     |
| JSON              | Penyimpanan data pengujian dan pertukaran data |
| python-dotenv     | Pengelolaan environment variable               |

---

## Arsitektur dan Alur Sistem

Secara umum, aplikasi memiliki alur pemrosesan sebagai berikut:

1. **Input Pesanan:** Pengguna memasukkan teks pesanan transaksi.
2. **PII Sanitization:** Sistem mendeteksi dan menyamarkan data sensitif.
3. **AI Extraction:** Teks yang telah disanitasi dikirim ke model Gemini untuk diekstrak.
4. **Structured Validation:** Hasil ekstraksi divalidasi menggunakan skema Pydantic.
5. **Arithmetic Audit:** Sistem menghitung ulang total transaksi dan membandingkannya dengan total klaim pelanggan.
6. **Result Display:** Hasil ekstraksi dan status audit ditampilkan melalui antarmuka Streamlit.
7. **Cost Monitoring:** Sistem memantau penggunaan token dan estimasi biaya API.

---

## Struktur Proyek

```text
capstone-ekstraksi-order/
│
├── app.py                  # Aplikasi utama Streamlit dan pipeline ekstraksi
├── regression_tests.json   # Dataset skenario pengujian regresi
├── requirements.txt        # Daftar dependensi library Python
├── .env.example            # Template konfigurasi environment variable
├── .gitignore              # Daftar file/folder yang diabaikan Git
└── README.md               # Dokumentasi proyek
```

---

## Persyaratan Sistem

Sebelum menjalankan aplikasi, pastikan perangkat telah memiliki:

- Python 3.10 atau versi yang kompatibel dengan dependensi proyek.
- pip (Python Package Installer).
- Koneksi internet untuk mengakses Google Gemini API.
- Google Gemini API Key.

---

## Instalasi dan Menjalankan Aplikasi

### 1. Clone Repository

```bash
git clone https://github.com/chandracornelius13/capstone-ekstraksi-order.git
```

Masuk ke direktori proyek:

```bash
cd capstone-ekstraksi-order
```

### 2. Membuat Virtual Environment

```bash
python -m venv venv
```

Aktifkan virtual environment.

**Windows (CMD / PowerShell):**

```bash
venv\Scripts\activate
```

**Windows (Git Bash):**

```bash
source venv/Scripts/activate
```

**macOS / Linux:**

```bash
source venv/bin/activate
```

### 3. Instalasi Dependensi

```bash
pip install -r requirements.txt
```

### 4. Konfigurasi API Key

Buat file `.env` pada direktori utama proyek.

Salin konfigurasi dari `.env.example`, kemudian isi API Key Gemini:

```env
GEMINI_API_KEY=masukkan_api_key_gemini_anda
```

**Penting:** Jangan membagikan API Key atau mengunggah file `.env` ke repository GitHub.

### 5. Menjalankan Aplikasi

Jalankan perintah:

```bash
streamlit run app.py
```

Aplikasi dapat diakses melalui browser pada alamat:

```text
http://localhost:8501
```

---

## Pengujian Regresi

Pengujian regresi digunakan untuk mengevaluasi konsistensi dan ketahanan sistem terhadap berbagai skenario input.

Dataset pengujian tersedia pada file `regression_tests.json`.

Skenario pengujian meliputi:

| No. | Skenario           | Tujuan                                                            |
| --- | ------------------ | ----------------------------------------------------------------- |
| 1   | Normal Transaction | Memastikan ekstraksi pesanan berjalan dengan benar                |
| 2   | Arithmetic Error   | Memastikan sistem mendeteksi selisih perhitungan                  |
| 3   | PII Masking        | Memastikan informasi sensitif disamarkan                          |
| 4   | Prompt Injection   | Menguji ketahanan sistem terhadap instruksi berbahaya dalam input |

Pengujian dapat dijalankan melalui menu atau tab pengujian regresi pada antarmuka aplikasi.

---

## Keamanan dan Privasi

Aplikasi menerapkan beberapa mekanisme untuk membantu menjaga keamanan data:

- Menyamarkan nomor telepon dan nomor rekening sebelum pemrosesan oleh LLM.
- Menggunakan environment variable untuk menyimpan API Key.
- Menghindari penyimpanan kredensial langsung dalam source code.
- Menggunakan validasi struktur data untuk meminimalkan kesalahan hasil ekstraksi.

**Catatan:** PII masking merupakan mekanisme perlindungan tambahan dan tidak menjamin seluruh informasi sensitif dapat terdeteksi.

---

## Tujuan Proyek

Proyek ini dikembangkan sebagai bagian dari kegiatan **Capstone Project** dengan fokus pada penerapan Generative AI untuk otomatisasi ekstraksi dan audit data transaksi.

Tujuan utama proyek:

1. Mengimplementasikan Generative AI untuk mengekstrak informasi dari teks tidak terstruktur.
2. Menerapkan validasi data terstruktur menggunakan Pydantic.
3. Mengimplementasikan mekanisme perlindungan informasi sensitif.
4. Mengembangkan sistem audit aritmatika yang deterministik.
5. Menerapkan pemantauan penggunaan token dan pengujian regresi.

---

## Pengembang

**Capstone Project – Asisten Ekstraksi & Audit Pesanan Transaksi Berbasis Generative AI**

Repository: [capstone-ekstraksi-order](https://github.com/chandracornelius13/capstone-ekstraksi-order)
