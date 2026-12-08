# Usulan Masalah: Program Pencatatan Utang Teman

## 1. Latar Belakang
Dalam keseharian, seseorang sering nalangin teman seperti bensin, makan, beli barang, atau pt pt (patungan). Pengguna maupun teman yang berutang sama sama sering lupa.

## 2. Calon Pengguna
Mahasiswa, anak kos yang sering menalangi kebutuhan teman dan membutuhkan pencatatan serta rekap utang secara cepat melalui terminal.

## 3. Empathize
Berdasarkan pengamatan obrolan sehari-hari, pengguna dengan temannya pernah berkomunikasi seperti, *"ehh gua punya utang ke lu ga ya? lupa"* *"gatau gua juga lupa"*. Kondisi ini menunjukkan bahwa pencatatan tanpa rekap membuat pihak yang berutang maupun yang menalangi rawan lupa, sehingga menyulitkan konfirmasi dan penagihan secara jelas.

## 4. Solusi dan Pengolahan Data
Program berbasis terminal bahasa C untuk mencatat data utang teman, menampilkan daftar catatan, melakukan pengolahan data berupa rekapitulasi (total utang belum lunas, total utang sudah lunas, jumlah catatan belum lunas, dan nominal utang terbesar), mengurutkan data, serta mencari catatan tertentu.

## 5. Batasan
- Program berjalan di terminal berbasis teks tanpa GUI, basis data, maupun koneksi internet.
- Fitur data tidak ada penyimpanan file eksternal txt.
- Hanya diperuntukan untuk simulasi

## 6. Rencana Data
- Penyimpanan menggunakan array of struct dengan kapasitas minimal 20 data dan dilengkapi minimal 5 data contoh awal untuk demonstrasi
- Pencatatan berupa: ID, nama, keterangan, nominal, dan status (lunas / belum lunas).

## 7. Rencana Sorting
Mengurutkan data berdasarkan nominal dari yang terbesar, menggunakan algoritma Bubble Sort agar utang dengan nominal besar mudah diprioritaskan.

## 8. Rencana Searching
Mencari catatan berdasarkan nama menggunakan algoritma Linear Search untuk menelusuri data satu per satu secara langsung tanpa bergantung pada urutan array.