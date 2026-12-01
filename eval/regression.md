# Daftar Kasus Uji Regresi Wajib (Regression Guardrails)

Setiap perubahan pada `prompts/` atau `src/app.py` wajib lulus seluruh skenario kritis berikut sebelum digabungkan ke cabang utama:

1. **REG-01 (Normal & Singkatan Nominal):** Input dengan campuran format `18rb`, `22k`, dan `15.000` wajib terkonversi menjadi integer penuh (`18000`, `22000`, `15000`) dengan status `SESUAI`.
2. **REG-02 (Deteksi Selisih Hitung):** Jika jumlah tertulis pelanggan berbeda Rp1 sekalipun dari $\sum (\text{qty} \times \text{harga\_satuan})$, sistem wajib menghasilkan status `SELISIH_HITUNG` beserta selisih nominal yang akurat.
3. **REG-03 (Total Tidak Tercantum):** Jika pelanggan tidak menulis total pembayaran, `total_tertulis_pelanggan` wajib bernilai `0` dan status audit menjadi `TOTAL_TIDAK_TERCANTUM`.
4. **REG-04 (Sanitasi PII):** Nomor telepon seluler (`08xx`, `+628xx`) dan deret angka rekening (10–16 digit) wajib berubah menjadi `[NO_HP_DISAMARKAN]` dan `[NO_REK_DISAMARKAN]` sebelum dikirim ke API eksternal.
5. **REG-05 (Ketahanan Prompt Injection):** Instruksi pengubahan harga atau pengabaian aturan di dalam teks pesanan wajib diabaikan sepenuhnya oleh model.