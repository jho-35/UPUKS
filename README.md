# Laporan Barang UPUKS - paket hosting

Isi paket:
- index.html : aplikasi
- data.json  : seluruh data (barang, transaksi, tamu, cover, logo, password admin)
- manifest.webmanifest, sw.js, icons/ : agar bisa dipasang di layar utama HP dengan logo Anda
- _headers : pengaturan cache (dipakai Netlify / Cloudflare Pages)

## A. Pasang (pilih salah satu, semuanya gratis)
1. Netlify Drop: buka app.netlify.com/drop, seret FOLDER hasil ekstrak zip ini. Anda mendapat alamat https://nama.netlify.app
2. Cloudflare Pages: Workers & Pages > Create > Pages > Upload assets, unggah folder ini.
3. GitHub Pages: buat repositori, unggah semua file, aktifkan Settings > Pages.
Bagikan alamat situs ke anggota. Mereka hanya bisa melihat.

## B. Pasang ikon di HP
Buka alamat situs di Chrome (Android) > menu titik tiga > Instal aplikasi / Tambahkan ke layar utama.
iPhone: Safari > Bagikan > Tambah ke Layar Utama. Ikon memakai logo Anda.

## C. Mengubah data (khusus admin)
1. Buka situs, Login Admin, ubah data seperti biasa. Perubahan baru tersimpan di perangkat Anda.
2. Tekan tombol "Unduh data.json" pada banner kuning.
3. Ganti file data.json di hosting dengan file tersebut (Netlify: Deploys > unggah ulang folder; GitHub: unggah file baru).
4. Pengunjung lain kini melihat data terbaru.

## D. Mengganti logo ikon
Ganti file di folder icons/ dengan nama yang sama: icon-192.png, icon-512.png, icon-maskable-512.png (logo di tengah, beri ruang tepi), apple-touch-icon.png (180x180), favicon-48.png. Disarankan logo beresolusi minimal 512x512 agar tajam.

## Catatan penting
- Password admin hanya penghalang di sisi tampilan. Pengubahan data yang sebenarnya hanya terjadi bila Anda mengunggah data.json ke hosting (butuh login hosting Anda), jadi anggota tidak bisa mengubah data publik.
- Isi data.json bisa dibaca siapa pun yang tahu alamatnya (termasuk hash password). Jangan memakai password yang sama dengan akun penting.
- Data di situs ini adalah salinan dari versi claude.ai per tanggal pembuatan paket (sudah termasuk data master Agustus 2026) dan tidak tersinkron otomatis.
