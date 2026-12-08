# Rancangan Program: Pencatatan Utang Teman

## 1. Rancangan Struct dan Data
- Kapasitas maksimum array: `20` data (`#define MAKS_DATA 20`).
- Data awal bawaan saat program mulai: `5` data simulasi/anonim.
- Atribut `struct Utang`:
  - `int id`: nomor catatan utang.
  - `char nama[50]`: nama teman.
  - `char keterangan[60]`: keperluan talangan (misal: bensin, makan, patungan).
  - `long nominal`: besar nominal utang.
  - `int status`: `0` = Belum Lunas, `1` = Lunas.

## 2. Daftar Fungsi
- `void tampilkanMenu(void)`: menampilkan daftar menu utama.
- `int tambahData(Utang daftar[], int jumlah)`: menambah data baru bila `jumlah < MAKS_DATA` dan mengembalikan jumlah data terbaru.
- `void tampilkanData(const Utang daftar[], int jumlah)`: menampilkan seluruh catatan yang tersimpan menggunakan perulangan `for`.
- `void rekapUtang(const Utang daftar[], int jumlah)`: menghitung total utang belum lunas, total utang sudah lunas, banyak catatan belum lunas, dan nominal terbesar.
- `void urutkanNominal(Utang daftar[], int jumlah)`: mengurutkan data berdasarkan `nominal` dari terbesar ke terkecil menggunakan algoritma Bubble Sort.
- `void cariNama(const Utang daftar[], int jumlah)`: mencari catatan berdasarkan `nama` menggunakan algoritma Linear Search.

## 3. Pseudocode Alur Program
1. Siapkan array `daftar[20]` terisi 5 data awal dan variabel `jumlah = 5`.
2. Jalankan perulangan menu (`do-while`) hingga pengguna memilih `0` (Keluar).
3. Validasi input menu serta cek kondisi data kosong sebelum menjalankan fitur tampil, rekap, urutkan, atau cari.
4. Selesaikan program setelah pengguna memilih keluar.

## 4. Kendala Awal dan Upaya Perbaikan
- **Kendala:** Input string dengan spasi pada `keterangan` atau `nama` serta sisa karakter newline (`\n`) dari `scanf` sering membuat input terlewati atau berantakan.
- **Upaya perbaikan:** Membersihkan buffer input dengan membaca sisa karakter sampai `\n` dan memakai format pembacaan string yang aman sesuai kebutuhan agar input tidak nyangkut.