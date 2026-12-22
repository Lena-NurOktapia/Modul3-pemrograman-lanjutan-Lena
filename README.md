# Modul 3: Mengelola File dengan Python

Project ini berisi contoh dan latihan dasar untuk bekerja dengan file teks menggunakan Python. Kamu dapat belajar membaca, menulis, menambahkan isi, mengganti nama, dan menghapus file.

## Persiapan

1. Pastikan Python 3 sudah terpasang.
2. Buka terminal atau PowerShell di folder project ini.
3. Jalankan salah satu file Python sesuai contoh di bawah.

Contoh menjalankan program:

```powershell
py .\BacaFile.py
```

Jika perintah `py` tidak tersedia, coba gunakan `python`:

```powershell
python .\BacaFile.py
```

## Daftar file

| File | Kegunaan |
| --- | --- |
| `BacaFile.py` | Membaca `data.txt` sekaligus dan baris demi baris. |
| `BacaFile2.py` | Membaca seluruh isi `Latihan1.txt`. |
| `BacaFile3.py` | Contoh lain membaca seluruh isi `Latihan1.txt`. |
| `LoopFile.py` | Membaca `Latihan1.txt` menggunakan perulangan. |
| `TulisFile.py` | Menulis teks ke `data_baru.txt`, mengganti isi sebelumnya. |
| `AppendFile.py` | Menambahkan teks ke bagian akhir `data_baru.txt`. |
| `BacaTulisFile.py` | Menulis teks ke `data.txt`, lalu membaca dan menampilkan isinya. |
| `RenameFile.py` | Mengganti nama `Latihan1.txt` menjadi `LatihanSaya.txt` jika file tujuan belum ada. |
| `HapusFile.py` | Menghapus `data_baru.txt` jika file tersebut tersedia. |
| `Tugas.py` | Menulis dan membaca file sementara, lalu mengganti nama dan menghapusnya. |
| `Latihan.py` | Membaca dan menampilkan isi `data.txt`. |
| `Latihan1.txt`, `LatihanSaya.txt` | File teks untuk latihan membaca dan mengganti nama. |
| `data.txt`, `data_baru.txt` | File teks yang digunakan oleh contoh membaca dan menulis. |

## Perhatian

Beberapa program mengubah atau menghapus file. `TulisFile.py` dan `BacaTulisFile.py` mengganti isi file yang ditulisnya, `AppendFile.py` menambahkan isi, sedangkan `HapusFile.py`, `RenameFile.py`, dan `Tugas.py` menghapus atau mengganti nama file. Jalankan program-program tersebut hanya jika kamu siap dengan perubahan itu. Buat salinan file penting sebelum mencoba.

## Tujuan belajar

Dengan mencoba program-program ini, kamu dapat mengenal operasi file dasar di Python:

- Membuka file dengan mode baca (`r`), tulis (`w`), dan tambah (`a`).
- Membaca isi file sekaligus atau baris demi baris.
- Menulis dan menambahkan teks ke file.
- Mengganti nama dan menghapus file.
- Menggunakan `pathlib` untuk menemukan file di folder project.
