# Cara deploy update (versi Desember 2026, Kompilasi + gambar)

Update ini mengganti `index.html`, `data.json`, dan `sw.js`, serta menambah panduan `UPDATE.md` dan `README.md` yang diperbarui. File lain di repo (ikon, `.github/workflows/pages.yml`) tetap sama.

## Lewat browser (tanpa git)

1. Ekstrak `latihan-cbt-obgin-update.zip`. Isinya 5 file tadi.
2. Buka repo Anda di github.com, misalnya `github.com/<nama-anda>/latihan-cbt-obgin`.
3. Klik **Add file → Upload files**.
4. Seret kelima file ke halaman itu. File lama dengan nama yang sama otomatis tertimpa.
5. Di kolom pesan commit, tulis misalnya `Update: Kompilasi UNAS + gambar`, lalu klik **Commit changes**.
6. Buka tab **Actions**. Tunggu proses "Deploy to GitHub Pages" selesai dan bertanda centang hijau, biasanya 1–2 menit.
7. Buka situs Anda. Bila masih tampil versi lama (judul atas masih menyebut 498 soal):
   - di laptop, tekan **Ctrl+Shift+R** (Mac: **Cmd+Shift+R**);
   - di HP, tutup lalu buka lagi tab atau aplikasinya.
   Halaman yang benar menulis **503 soal unik … + Kompilasi**.

Riwayat jawaban Anda tidak hilang, karena tersimpan di browser dan kode soal lama tidak berubah.

## Lewat git

```bash
cd latihan-cbt-obgin
# salin index.html, data.json, sw.js dari zip update ke folder ini
git add index.html data.json sw.js
git commit -m "Update: Kompilasi UNAS + gambar"
git push
```

## Bila Actions gagal (tanda silang merah)

- Klik run yang gagal, lalu lihat langkah mana yang merah.
- Langkah **Validate data.json** gagal berarti `data.json` rusak atau terpotong saat upload. Upload ulang file dari zip.
- Langkah deploy gagal: pastikan **Settings → Pages → Source** masih **GitHub Actions**, lalu klik **Re-run all jobs**.

## Update berikutnya

Setiap kali mengganti soal, naikkan angka cache di `sw.js` (sekarang `cbt-obgin-v2`, berikutnya `v3`) supaya HP yang sudah menyimpan versi offline ikut mengambil versi baru.
