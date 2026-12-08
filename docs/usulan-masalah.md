# Usulan Masalah: Program Pencatatan Utang Teman

## 1. Masalah dan Cara Saat Ini
Dalam keseharian, seseorang sering menalangi keperluan teman—seperti makan bersama, beli barang kecil, atau patungan kegiatan. Selama ini pencatatan sering mengandalkan ingatan atau riwayat obrolan yang tercecer, sehingga nominal mudah lupa, status lunas atau belum lunas kurang jelas, dan pengguna maupun teman yang berutang sama-sama sering lupa apakah masih ada tanggungan yang tersisa.

## 2. Calon Pengguna
Mahasiswa, anak kos, atau anggota kelompok/kegiatan yang sering menalangi kebutuhan teman dan membutuhkan pencatatan serta rekap utang secara cepat melalui terminal.

## 3. Bukti Konteks (Empathize)
Berdasarkan pengamatan obrolan sehari-hari, seorang teman pernah bertanya dengan nada ragu, *"ehh gua punya utang ke lu ga ya? lupa"*. Kondisi ini menunjukkan bahwa pencatatan informal tanpa rekap yang terstruktur membuat pihak yang berutang maupun yang menalangi rawan lupa detail tanggungan, sehingga menyulitkan konfirmasi dan penagihan secara jelas.

## 4. Solusi dan Pengolahan Data
Program berbasis terminal bahasa C untuk mencatat data utang teman, menampilkan daftar catatan, melakukan pengolahan data berupa rekapitulasi (total utang belum lunas, total utang sudah lunas, jumlah catatan belum lunas, dan nominal utang terbesar), mengurutkan data, serta mencari catatan tertentu.

## 5. Batasan
- Program berjalan di terminal berbasis teks tanpa antarmuka grafis (GUI), basis data, maupun koneksi internet.
- Fitur ubah/hapus data serta penyimpanan file eksternal tidak dimasukkan agar cakupan tetap realistis dan fokus pada pemrosesan data di memori[cite: 2].
- Seluruh data contoh dan demonstrasi menggunakan data simulasi/anonim[cite: 3].

## 6. Rencana Data
- Penyimpanan menggunakan array of struct dengan kapasitas minimal 20 data dan dilengkapi minimal 5 data contoh awal untuk demonstrasi[cite: 2].
- Tiap catatan memuat atribut: ID catatan, nama teman, keterangan utang, nominal (rupiah), dan status pelunasan (belum lunas / lunas).

## 7. Rencana Sorting
Mengurutkan data berdasarkan nominal utang (misalnya dari nominal terbesar ke terkecil) menggunakan algoritma Bubble Sort buatan sendiri agar tanggungan dengan nominal besar mudah diprioritaskan[cite: 2].

## 8. Rencana Searching
Mencari catatan berdasarkan nama teman (atau ID) menggunakan algoritma Linear Search buatan sendiri untuk menelusuri data satu per satu secara langsung tanpa bergantung pada urutan array[cite: 2].