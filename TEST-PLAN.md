# Test plan (CHECK)

Tes sendiri dengan klik di app.

| No | Langkah | Hasil yang diharapkan |
|---|---|---|
| 1 | Isi 3 faktur: 2 untuk PBF A, 1 untuk PBF B (bulan sama) | Nomor PBF A = 1, 2; PBF B = 1. Total PBF A = jumlah 2 fakturnya |
| 2 | Tekan "Sudah dibayar" di salah satu faktur | Faktur pindah ke "Sudah dibayar", total hutang langsung berkurang |
| 3 | Tekan "Sudah dicek" | Baris jadi ungu, hitungan "Sudah dicek" bertambah |
| 4 | Kosongkan nilai lalu tekan Tambah | Muncul pesan "Isi dulu: nilai hutang." |
| 5 | Isi nilai -5 lalu tekan Tambah (nakal) | Muncul pesan "Nilai hutang harus angka lebih dari 0." |
| 6 | Tekan tombol Tambah dua kali cepat (nakal) | Faktur hanya masuk satu kali |
| 7 | Buka dari HP | Semua bisa dibaca; tabel lebar bisa digeser ke samping |

Hasil uji otomatis sebelum diserahkan: ketujuh poin lolos.
