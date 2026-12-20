# Cara deploy update (versi 20 Desember 2026, tema dusty blue + tombol mode gelap)

Isi update ini:

- Tampilan baru warna dusty blue yang cerah, dengan aksen biru, teal, kuning dan hijau, serta kontras teks yang konsisten (semua memenuhi standar WCAG AA).
- Tombol **Mode gelap / Mode terang** di kanan atas. Bawaannya mode terang; pilihan Anda diingat di browser itu.
- Password soal buku (berhak cipta) sekarang **diminta setiap kali halaman dibuka**: setelah muat ulang, setelah tab ditutup lalu dibuka lagi, dan saat kembali dari soal UNAS ke soal buku. Password tidak lagi disimpan di browser; password yang sempat tersimpan dari versi sebelumnya otomatis dihapus.
- Ikon aplikasi ikut berganti warna.

Update ini berisi 8 file: `index.html`, `sw.js`, `manifest.webmanifest`, `README.md`, `UPDATE.md`, `icons/icon.svg`, `icons/icon-192.png`, `icons/icon-512.png`. Soal (`data.json`, `buku.bin`, `img-*.bin`) tidak berubah.

## Lewat browser (tanpa git)

1. Ekstrak `latihan-cbt-obgin-update-dustyblue.zip`.
2. Buka repo Anda di github.com, klik **Add file → Upload files**, seret `index.html`, `sw.js`, `manifest.webmanifest`, `README.md`, `UPDATE.md`, lalu **Commit changes**.
3. Masuk ke folder `icons` di repo, klik **Add file → Upload files**, seret ketiga file dari folder `icons` hasil ekstrak, lalu **Commit changes**.
4. Buka tab **Actions** dan tunggu tanda centang hijau, biasanya 1–2 menit.
5. Buka situs Anda. Bila masih tampil warna lama, tekan **Ctrl+Shift+R** (Mac: **Cmd+Shift+R**), atau di HP tutup lalu buka lagi tabnya. Ikon di layar utama HP baru berganti setelah aplikasi dipasang ulang.

Riwayat jawaban tidak hilang.

## Lewat git

```bash
cd latihan-cbt-obgin
# salin isi zip update ke folder ini (timpa file lama)
git add index.html sw.js manifest.webmanifest README.md UPDATE.md icons/
git commit -m "Tema dusty blue, password soal buku diminta tiap membuka"
git push
```

## Bila Actions gagal (tanda silang merah)

- Langkah **Cek data.json valid** gagal berarti `data.json` rusak atau terpotong saat upload. Upload ulang file dari paket lengkap.
- Langkah deploy gagal: pastikan **Settings → Pages → Source** masih **GitHub Actions**, lalu klik **Re-run all jobs**.

## Update berikutnya

Setiap kali mengganti soal atau tampilan, naikkan angka cache di `sw.js` (sekarang `cbt-obgin-v7`, berikutnya `v8`).
