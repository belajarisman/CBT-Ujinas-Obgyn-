# Cara deploy update (versi 20 Desember 2026: soal buku dikunci password)

Soal dari 6 buku sekarang disimpan terenkripsi. Isinya hanya bisa dibuka dengan password, dan akses berakhir setelah 9 Januari 2027.

Update ini berisi 10 file: `index.html`, `sw.js`, `README.md`, `UPDATE.md`, `buku.bin`, `img-la.bin`, `img-mr1.bin`, `img-mr2.bin`, `img-w23.bin`, `img-w25.bin`. `data.json`, ikon, dan `.github/workflows/pages.yml` tidak berubah.

## Penting: hapus file .json buku bila sudah sempat diupload

Kalau Anda sudah mengupload update sebelumnya, di repo ada `buku.json` dan `img-la.json`, `img-mr1.json`, `img-mr2.json`, `img-w23.json`, `img-w25.json`. Keenam file itu **tidak terenkripsi** dan masih bisa dibuka siapa saja. Hapus semuanya:

1. Di github.com, buka file itu di repo Anda.
2. Klik ikon **⋯** di kanan atas, lalu **Delete file**, lalu **Commit changes**.
3. Ulangi untuk keenam file.

File itu tetap tersimpan di riwayat commit. Bila repo Anda publik, ubah menjadi private lewat **Settings → General → Danger Zone → Change visibility**, atau buat repo baru dari paket lengkap.

## Lewat browser (tanpa git)

1. Ekstrak `latihan-cbt-obgin-update.zip`. Isinya 10 file tadi.
2. Buka repo Anda di github.com.
3. Klik **Add file → Upload files**, seret kesepuluh file, lalu klik **Commit changes**.
4. Buka tab **Actions** dan tunggu tanda centang hijau, biasanya 1–2 menit.
5. Buka situs Anda, lalu pilih salah satu buku di filter **Sumber soal**. Situs meminta password. Password diminta sekali saja, lalu diingat di browser itu.
   - Bila masih tampil versi lama, tekan **Ctrl+Shift+R** (Mac: **Cmd+Shift+R**), atau di HP tutup lalu buka lagi tabnya.

Riwayat jawaban tidak hilang.

## Lewat git

```bash
cd latihan-cbt-obgin
git rm -q --ignore-unmatch buku.json img-*.json
# salin 10 file dari zip update ke folder ini
git add index.html sw.js README.md UPDATE.md buku.bin img-*.bin
git commit -m "Update: soal buku dikunci password"
git push
```

## Bila Actions gagal (tanda silang merah)

- Langkah **Cek data.json valid** gagal berarti `data.json` rusak atau terpotong saat upload. Upload ulang file dari zip.
- Langkah deploy gagal: pastikan **Settings → Pages → Source** masih **GitHub Actions**, lalu klik **Re-run all jobs**.

## Update berikutnya

Setiap kali mengganti soal, naikkan angka cache di `sw.js` (sekarang `cbt-obgin-v6`, berikutnya `v7`).
