# BRIEF – Rekap Konsinyasi

**Masalah:** Input dan rekap tagihan konsinyasi per PBF butuh 20 menit lebih secara manual, dan aturannya harus diingat setiap kali (nomor per PBF, tandai yang sudah dicek, yang sudah dibayar tidak dihitung).

**Pemakai:** Staf finance apotek.

**Fitur inti:**
1. Input faktur konsinyasi (bulan, no. faktur, PBF, nilai, jatuh tempo, cabang). Nomor otomatis mulai 1 untuk tiap PBF.
2. Tombol "Sudah dicek" (baris jadi ungu) dan "Sudah dibayar" (faktur keluar dari rekap).
3. Rekap total hutang per PBF, per bulan, dan total keseluruhan.

**Non-goals:** tanpa login · tanpa koneksi ke Google Sheets · tanpa membaca foto faktur · tanpa fitur pembayaran/transfer · tanpa server (data disimpan di browser masing-masing).

**Teknis:** satu file index.html, tanpa framework, tanpa library baru. Isi app untuk demo memakai data contoh (fiktif), bukan data PBF sungguhan.

**Definisi selesai:**
1. Isi 3 faktur dari 2 PBF → nomor per PBF mulai dari 1 dan total per PBF benar.
2. Tandai satu faktur "sudah dibayar" → total langsung berkurang.
3. Tandai "sudah dicek" → baris jadi ungu.
4. Nilai dikosongkan atau minus → muncul pesan error yang jelas.
5. Dibuka dari HP → tetap nyaman dipakai.

**Satu kalimat:** Aplikasi ini adalah alat rekap tagihan konsinyasi **untuk** staf finance apotek **yang** ingin tahu total hutang per PBF tanpa menghitung manual.

## Checklist Tugas
- [x] 1. Form input faktur + tabel per bulan dan per PBF dengan nomor mulai 1 per PBF
- [x] 2. Total per PBF di baris pertama tiap PBF + kotak ringkasan total hutang
- [x] 3. Tombol "Sudah dicek" (ungu) dan "Sudah dibayar" (pindah ke daftar terpisah, tidak dihitung)
- [x] 4. Rekap per PBF dan per bulan
- [x] 5. Validasi input (kosong, minus, duplikat, klik dua kali) + data tersimpan di browser
- [x] 6. Tampilan nyaman di HP + tombol data contoh dan unduh CSV
