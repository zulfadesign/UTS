markdown

# Sistem Informasi Perpustakaan Digital (PBO - Java)

Aplikasi berbasis console untuk mengelola layanan pengembalian koleksi perpustakaan (Buku dan Majalah) serta menghitung denda keterlambatan secara otomatis menggunakan konsep Pemrograman Berorientasi Objek (PBO).

## Fitur Utama
- Menampilkan katalog koleksi perpustakaan beserta aturan peminjaman masing-masing.
- Input data pengembalian koleksi oleh anggota dengan validasi data.
- Perhitungan denda keterlambatan otomatis sesuai kategori koleksi.
- Perulangan transaksi sehingga pengguna dapat memproses beberapa pengembalian sekaligus sebelum keluar dari aplikasi.

## Penerapan Konsep PBO
1. **Class & Object**: Terdiri dari 5 *class* (`KoleksiPerpustakaan`, `Buku`, `Majalah`, `Peminjaman`, `MainPerpustakaan`) dan 1 *interface* (`DapatDipinjam`).
2. **Attribute & Method**: Menggunakan atribut dan *method* berparameter untuk memproses data koleksi dan transaksi.
3. **Encapsulation**: Seluruh atribut menggunakan modifier `private` dengan akses melalui *getter* dan *setter* yang dilengkapi validasi `IllegalArgumentException`.
4. **Inheritance**: `Buku` dan `Majalah` mewarisi atribut dan *method* dari *superclass* `KoleksiPerpustakaan` menggunakan kata kunci `extends`.
5. **Abstraction**: `KoleksiPerpustakaan` dideklarasikan sebagai `abstract class` dengan `abstract method` `getJenisKoleksi()`.
6. **Interface**: `DapatDipinjam` diimplementasikan oleh `KoleksiPerpustakaan` untuk kontrak perilaku `hitungDenda()` dan `getAturanPinjam()`.
7. **Polymorphism**: Array `KoleksiPerpustakaan[]` menampung objek `Buku` dan `Majalah`, di mana pemanggilan `hitungDenda()` menghasilkan perhitungan yang berbeda saat *runtime* (*method overriding*).

## Cara Menjalankan Program
1. Pastikan JDK (Java Development Kit) sudah terpasang di perangkat Anda.
2. Buka terminal/CMD pada folder proyek, lalu kompilasi semua file Java:
   ```bash
   javac *.java
   ```
3. Jalankan program utama:
   ```bash
   java MainPerpustakaan
   ```
