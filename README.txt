MONKEY MONEY — PANDUAN SINGKAT

Isi folder:
- index.html: aplikasi utama
- manifest.json: identitas aplikasi yang bisa dipasang di layar utama
- sw.js: cache agar aplikasi bisa dibuka offline setelah kunjungan pertama
- icon.svg: ikon aplikasi

CARA MENJALANKAN:
1. Ekstrak ZIP ini.
2. Untuk mencoba cepat, buka index.html di browser komputer. Sebagian fitur berjalan, tetapi pemasangan PWA dan mode offline memerlukan hosting HTTPS.
3. Untuk dipakai di HP, unggah semua isi folder ke satu repository GitHub, aktifkan GitHub Pages dari Settings > Pages > Deploy from a branch > main > /(root).
4. Buka alamat GitHub Pages dari HP menggunakan Chrome.
5. Pilih menu browser (tiga titik) > Add to Home screen / Install app.

PENTING TENTANG DATA:
- Transaksi disimpan otomatis menggunakan localStorage pada browser/perangkat yang dipakai.
- Data tidak otomatis tersinkron ke perangkat lain.
- Jangan hapus data situs/browser jika ingin mempertahankan catatan.
- Versi awal ini belum memiliki backup/ekspor atau sinkronisasi cloud. Sebaiknya tambahkan fitur ekspor/cadangan sebelum dipakai untuk catatan penting.

Jika mengubah file aplikasi, unggah ulang file yang sudah diperbarui ke GitHub Pages.

UPDATE MASKOT MOMO:
Ekspresi Momo berubah otomatis berdasarkan selisih pemasukan dan pengeluaran bulan berjalan.
- Pengeluaran lebih besar: Momo terlihat makin murung saat defisit makin besar.
- Pemasukan lebih besar: Momo makin ceria, percaya diri, dan cheeky saat surplus makin besar.
Ekspresi menggunakan rentang proporsi selisih terhadap total transaksi bulan itu.
