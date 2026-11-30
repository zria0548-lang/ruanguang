# RuangUang

Aplikasi web pencatatan keuangan pribadi yang responsif untuk ponsel dan desktop.

## Fitur
- Catat pemasukan dan pengeluaran beserta tanggal, kategori, dan keterangan.
- Saldo berjalan: saldo awal + seluruh pemasukan - seluruh pengeluaran.
- Atur anggaran bulanan dan batas peringatan saldo menipis.
- Hitung jatah belanja harian dari sisa anggaran dan sisa hari dalam bulan.
- Tandai pengeluaran khusus saat jalan bersama pasangan, lalu lihat total dan riwayatnya.
- Grafik donat pengeluaran per kategori dan grafik arus kas enam bulan.
- Data tersimpan di browser pada perangkat, tanpa akun dan tanpa server.
- Ekspor cadangan JSON, ekspor transaksi CSV, dan pulihkan cadangan.

## Cara memakai di Android
1. Ekstrak folder `RuangUang` dari ZIP.
2. Untuk uji cepat, buka `index.html` dengan Chrome. Untuk penyimpanan yang lebih konsisten dan pemasangan sebagai aplikasi, gunakan cara hosting HTTPS di bawah.
3. Agar bisa dipasang seperti aplikasi, unggah isi folder ini ke hosting statis HTTPS (misalnya GitHub Pages atau Netlify).
4. Buka alamat HTTPS tersebut di Chrome Android, tekan menu ⋮, lalu pilih **Tambahkan ke layar utama** atau **Instal aplikasi** jika tersedia.
5. Atur saldo awal, anggaran bulan berjalan, dan batas peringatan di menu **Atur**.

## Penyimpanan data
Semua catatan berada di `localStorage` browser/perangkat yang digunakan. Data tidak otomatis tersinkron ke perangkat lain. Gunakan **Unduh cadangan JSON** secara berkala; simpan file tersebut di tempat aman. Jangan pilih Hapus data browser sebelum membuat cadangan.

## Catatan perhitungan
- Saldo saat ini = saldo awal + total pemasukan tercatat - total pengeluaran tercatat.
- Sisa anggaran = anggaran bulan terpilih - pengeluaran pada bulan tersebut.
- Jatah harian = nilai positif sisa anggaran / jumlah hari tersisa dalam bulan (termasuk hari ini).
- Peringatan saldo menipis aktif saat saldo berjalan sama dengan atau di bawah batas peringatan. Peringatan anggaran menipis aktif saat sisa anggaran 20% atau kurang.
