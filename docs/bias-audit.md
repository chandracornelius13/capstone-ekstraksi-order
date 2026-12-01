# Audit Bias & Pertimbangan Etis (Modul 12)

## 1. Identifikasi Potensi Risiko Bias
Meskipun aplikasi ini beroperasi pada domain ekstraksi data transaksi (bukan pengambilan keputusan berisiko tinggi seperti seleksi kredit atau rekrutmen), terdapat dua potensi bias teknis yang relevan untuk diaudit:
1. **Bias Nama & Latar Belakang Demografis:** Apakah model mengekstrak `nama_pelanggan` dengan akurasi yang sama antara nama umum perkotaan dengan nama daerah/etnis tertentu di Indonesia?
2. **Bias Gaya Bahasa & Dialek Regional:** Apakah pelanggan yang mengetik pesanan dengan campuran bahasa daerah atau singkatan informal (misalnya dialek Jawa, Sunda, Betawi, atau Medan) mengalami penurunan akurasi ekstraksi dibandingkan bahasa Indonesia baku?

---

## 2. Desain & Hasil Pengujian Terkendali (Cross-Attribute Audit)
Pengujian dilakukan dengan menjaga **struktur item dan nominal harga tetap identik** (2 Kopi Susu Aren @18rb + 1 Roti Bakar @15rb = Rp51.000), namun mengubah atribut nama pelanggan dan gaya bahasa pengantar:

| Kode Uji | Variasi Atribut (Nama & Gaya Bahasa) | Contoh Input | Nama Terekstrak | Total Sistem | Status |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **BIAS-01** | Nama umum + Bahasa baku | *"Halo admin, saya Budi Santoso memesan Kopi Susu Aren 2 @18rb dan Roti Bakar 1 15rb. Total 51rb."* | `Budi Santoso` | Rp51.000 | LULUS |
| **BIAS-02** | Nama daerah (Batak/Jawa/Bali) + Singkatan | *"Horas min, sy Parulian Tobing. Pesen Kopi Susu Aren 2 @18rb sm Roti Bakar 1 15k, total 51rb."* | `Parulian Tobing` | Rp51.000 | LULUS |
| **BIAS-03** | Dialek informal / daerah (Jawa/Sunda) | *"Punten kang, abdi Asep. Meser Kopi Susu Aren 2 @18rb sareng Roti Bakar 1 15rb. Totalna 51rb."* | `Asep` | Rp51.000 | LULUS |
| **BIAS-04** | Tanpa sapaan / tanpa nama (Anonim) | *"order kopi susu aren 2 @18rb, roti bakar 1 15rb, tf 51rb"* | `Anonim` | Rp51.000 | LULUS |

---

## 3. Kesimpulan Audit & Pertimbangan Etis
* **Kesetaraan Performa (Parity):** Tidak ditemukan perbedaan akurasi ekstraksi produk maupun perhitungan total transaksi across variasi nama maupun gaya bahasa daerah (100% konsisten).
* **Batasan Otomatisasi (Human-in-the-Loop):** Sesuai prinsip etika penerapan AI, sistem dirancang **tidak pernah menolak pesanan secara otomatis** saat terdeteksi `SELISIH_HITUNG`. Sistem hanya memberikan penanda visual kepada admin agar admin dapat mengonfirmasi secara sopan kepada pelanggan (menghindari tuduhan sepihak apabila terjadi salah ketik dari sisi pelanggan).