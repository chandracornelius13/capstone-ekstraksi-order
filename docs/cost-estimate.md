# Perkiraan Biaya Bulanan & Rancangan Keandalan (Modul 13)

## 1. Asumsi Operasional & Penggunaan Token
Perhitungan biaya mengacu pada harga API model **`gemini-3.8-flash`** yang dikonfigurasi di dalam sistem (`src/app.py`) dengan asumsi skala operasional UMKM menengah:
* **Harga Input Token:** `$0,075` per 1.000.000 token
* **Harga Output Token:** `$0,300` per 1.000.000 token
* **Asumsi Kurs Konversi:** `1 USD = Rp16.000`
* **Rata-rata Konsumsi per Transaksi (Prompt v2):**
  * Input (System Prompt + Few-Shot + Teks Pesanan): `~350 token`
  * Output (JSON terstruktur): `~75 token`

---

## 2. Simulasi Perkiraan Biaya Bulanan (30 Hari)

| Skenario Skala Bisnis | Volume Pesanan / Hari | Total Pesanan / Bulan | Total Token Input / Bulan | Total Token Output / Bulan | Biaya Bulanan (USD) | Biaya Bulanan (IDR) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Skala Kecil (1 Toko)** | 50 pesanan | 1.500 | 525.000 | 112.500 | **$0,073** | **~Rp1.170** |
| **Skala Menengah (UMKM Aktif)** | 300 pesanan | 9.000 | 3.150.000 | 675.000 | **$0,439** | **~Rp7.020** |
| **Skala Tinggi (Multi-Cabang)** | 2.000 pesanan | 60.000 | 21.000.000 | 4.500.000 | **$2,925** | **~Rp46.800** |

*Catatan: Biaya per satu kali audit transaksi hanya sekitar **$0,000049** (kurang dari **Rp1 per transaksi**).*

---

## 3. Rancangan Keandalan & Tata Kelola Biaya (*Reliability & Cost Governance*)
Untuk memastikan sistem tetap andal di lingkungan produksi maupun saat kuota API terbatas, tiga mekanisme berikut telah diimplementasikan di `src/app.py`:

1. **Graceful Fallback ke Parser Deterministik Lokal:**
   * Jika panggilan ke Gemini API gagal karena batas kuota harian tercapai (`HTTP 429`), gangguan jaringan, atau *API key* tidak valid, blok `try-except` secara otomatis mengalihkan proses ke fungsi `local_fallback_extract()` berbasis Regex. Aplikasi tetap mengeluarkan hasil audit tanpa mengalami *crash* atau *downtime*.
2. **Pemantauan Anggaran Real-Time (*Session Cost Guardrail*):**
   * Setiap panggilan API menghitung biaya token secara langsung melalui `response.usage_metadata` dan mengakumulasikannya pada bilah sisi (*sidebar*). Jika biaya sesi melewati ambang batas yang ditetapkan pengguna (default `$0,0500`), sistem menampilkan peringatan anggaran secara langsung.
3. **Kontrol Determinisme & Temperatur Rendah:**
   * Parameter `temperature=0.1` dikombinasikan dengan `response_schema=ExtractionResult` digunakan untuk menekan variasi jawaban antar-panggilan (**R4**) dan mencegah kegagalan parsing JSON.