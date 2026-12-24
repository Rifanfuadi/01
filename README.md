# Website MI Ma'arif Gandrungmanis

Website profil MI Ma'arif Gandrungmanis, Kecamatan Gandrungmangu, Kabupaten Cilacap, Jawa Tengah.

**Alamat publik:** https://rifanfuadi.github.io/01/

## Status isi

Struktur dan tampilan website sudah online melalui GitHub Pages. Sebagian teks masih bersifat umum dan perlu dilengkapi data resmi madrasah sebelum dijadikan rujukan resmi, terutama:

- foto asli madrasah, kepala madrasah, guru, dan kegiatan;
- nomor telepon/WhatsApp dan email resmi;
- alamat lengkap dan tautan peta;
- jadwal serta syarat PPDB tahun ajaran berjalan;
- nama dan jabatan pengelola yang boleh ditampilkan publik.

Jangan memasukkan data siswa, data guru yang tidak untuk publik, password, token, file `.env`, backup database, atau dokumen internal ke repository publik ini.

## Struktur file

- `index.html` — halaman utama website.
- `404.html` — halaman khusus bila alamat yang dibuka tidak ditemukan.
- `favicon.svg` — ikon website.
- `robots.txt` dan `sitemap.xml` — petunjuk dasar untuk mesin pencari.
- `.nojekyll` — penanda agar GitHub Pages menyajikan file statis apa adanya.
- `.gitignore` — daftar file sensitif dan file sementara yang tidak boleh ikut terunggah.
- `CHANGELOG.md` — catatan perubahan penting.

## Melihat website secara lokal

Buka `index.html` langsung di browser, atau jalankan server lokal sederhana dari folder ini:

```bash
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Cara memperbarui

1. Buat branch baru dari `main` untuk perubahan besar.
2. Ubah file dan periksa tampilannya di HP serta komputer.
3. Buat pull request ke `main` dan periksa perbedaan file.
4. Setelah digabung ke `main`, GitHub Pages menerbitkan versi terbaru dari folder root repository.

Branch `main` adalah versi yang sedang tampil publik, jadi jangan mengunggah file percobaan atau data yang belum disetujui ke branch tersebut.

## Catatan alamat

Nama repository saat ini masih `01`, sehingga alamat publiknya berakhiran `/01/`. Mengganti nama repository akan mengubah alamat tersebut. Bila nanti memakai domain/subdomain resmi, perbarui juga alamat canonical, Open Graph, `404.html`, `robots.txt`, dan `sitemap.xml`.

## Lisensi

Repository ini belum memakai lisensi open-source. Kode, teks, foto, dan aset madrasah tidak otomatis boleh disalin atau dipakai ulang tanpa izin pengelola.
