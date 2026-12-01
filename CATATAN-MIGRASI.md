# Rencana Catatan Migrasi (CATATAN-MIGRASI.md)

> **Status:** Rencana / Draf Catatan Migrasi
> **Basis Referensi:** Hasil Uji Tabel Tujuh Database (Review Husain Jumat)

## 1. Tindakan Pencegahan Pengguna

Sebelum menjalankan skrip migrasi, pengguna **wajib membuat cadangan (backup) file database** terlebih dahulu untuk mengantisipasi hal-hal yang tidak diinginkan pada data asli.

## 2. Apa yang Dijamin oleh Skrip

- Skrip menjamin bahwa tabel pelanggan dan file berukuran 0 byte tetap aman serta tidak mengalami perubahan data apa pun selama proses berjalan.
- Proses migrasi akan membatalkan eksekusi secara aman jika kondisi struktur database tidak memenuhi kriteria yang ditentukan.

## 3. Apa yang Tidak Dijamin oleh Skrip

- Skrip tidak memberikan jaminan keamanan pada database yang memiliki struktur tabel lain di luar ketentuan utama.
- Kondisi seperti tabel soal yang kosong serta skenario gabungan soal dan pelanggan tetap akan diproses/termigrasi, sehingga pengguna perlu memeriksa kembali hasil akhirnya secara manual.

## 4. Jumlah soal dummy pada tabel soal kosong

- Pada skenario database dengan tabel soal yang kosong, proses migrasi menambahkan 2 baris soal dummy ke dalam tabel soal saat inisialisasi/pengisian data awal.
