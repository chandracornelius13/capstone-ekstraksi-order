# Asisten Ekstraksi & Audit Pesanan Transaksi (Generative AI)

Aplikasi berbasis Python & Streamlit untuk mengekstrak teks pesanan tidak terstruktur menjadi data JSON tervalidasi, menyamarkan data sensitif (PII Masking), melakukan audit aritmatika secara deterministik, serta memantau biaya token secara real-time.

## Fitur Utama
- **Structured Output & Few-Shot Prompting:** Ekstraksi rincian item, kuantitas, dan harga menggunakan `gemini-3.8-flash` dengan skema Pydantic.
- **PII Sanitizer:** Penyamaran otomatis nomor HP dan nomor rekening sebelum dikirim ke LLM.
- **Deterministic Arithmetic Audit:** Verifikasi otomatis antara total hitungan sistem dan total klaim pelanggan (`SESUAI`, `SELISIH_HITUNG`, `TOTAL_TIDAK_TERCANTUM`).
- **Cost Governance & Graceful Fallback:** Pemantauan biaya sesi real-time dengan peringatan anggaran serta cadangan parser lokal otomatis.
- **Automated Regression Testing:** Pengujian otomatis terhadap skenario normal, salah hitung, privasi, dan *prompt injection*.

## Cara Menjalankan Lokal
1. Clone repositori ini dan masuk ke folder proyek.
2. Buat virtual environment & aktifkan:
   ```bash
   python -m venv venv
   venv\Scripts\activate