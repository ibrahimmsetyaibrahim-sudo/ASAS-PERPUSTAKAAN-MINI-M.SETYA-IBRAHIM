# Aplikasi Perpustakaan Mini (Console)

## 1. Deskripsi Aplikasi
Aplikasi Perpustakaan Mini adalah program berbasis console/terminal yang dibuat untuk membantu petugas perpustakaan dalam mengelola data buku (judul, penulis, dan status buku) serta mencatat proses peminjaman dan pengembalian buku secara terstruktur.

## 2. Use Case Diagram
Berikut adalah rancangan Use Case Diagram dari sistem Perpustakaan Mini:
![Use Case Diagram](nama-file-usecase.png)

## 3. Rancangan UI (Mockup)
Berikut adalah rancangan tampilan antarmuka (mockup) aplikasi:
* **Halaman Utama (Menu):**
  ![Mockup Menu](ui-menu.png)
* **Tambah Data Buku:**
  ![Mockup Tambah](ui-tambah.png)
* **Ubah Data Buku:**
  ![Mockup Ubah](ui-ubah.png)
* **Hapus Data Buku:**
  ![Mockup Hapus](ui-hapus.png)
* **Peminjaman & Pengembalian Buku:**
  ![Mockup Peminjaman](ui-peminjaman.png)

## 4. Cara Menjalankan Aplikasi
1. Pastikan compiler/JDK (Java/C) sudah terinstal di komputer.
2. Unduh file source code dari repository ini.
3. Buka terminal/CMD pada folder tempat file disimpan.
4. Jalankan perintah berikut:
   * **Jika menggunakan Java:**
     `javac PerpustakaanMini.java` lalu jalankan `java PerpustakaanMini`
   * **Jika menggunakan C:**
     `gcc perpustakaan_mini.c -o perpustakaan` lalu jalankan `./perpustakaan`

## 5. Cara Menggunakan Setiap Fitur
* **Menu Utama:** Ketik angka `1` sampai `6` untuk memilih fitur, atau `0` untuk keluar.
  ![Screenshot Menu Utama](ss-menu.png)
* **Tambah Data Buku:** Pilih menu `1`, lalu masukkan judul buku dan nama penulis. Status awal otomatis `Tersedia`.
  ![Screenshot Tambah](ss-tambah.png)
* **Tampilkan Data Buku:** Pilih menu `2` untuk melihat daftar seluruh buku beserta statusnya.
  ![Screenshot Tampil](ss-tampil.png)
* **Ubah Data Buku:** Pilih menu `3`, masukkan nomor buku yang ingin diubah, lalu masukkan judul dan penulis baru.
  ![Screenshot Ubah](ss-ubah.png)
* **Hapus Data Buku:** Pilih menu `4`, lalu masukkan nomor buku yang ingin dihapus (buku berstatus `Dipinjam` tidak dapat dihapus).
  ![Screenshot Hapus](ss-hapus.png)
* **Peminjaman Buku:** Pilih menu `5`, masukkan nomor buku berstatus `Tersedia` untuk meminjamnya hingga status berubah menjadi `Dipinjam`.
  ![Screenshot Peminjaman](ss-pinjam.png)
* **Pengembalian Buku:** Pilih menu `6`, masukkan nomor buku berstatus `Dipinjam` untuk mengembalikannya hingga status kembali `Tersedia`.
  ![Screenshot Pengembalian](ss-kembali.png)
