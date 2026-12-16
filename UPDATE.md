# Cara deploy update (versi 16 Desember 2026: bank POGI + INACOG)

Update ini mengganti `index.html`, `data.json`, `sw.js`, `README.md`, dan `UPDATE.md`. File lain di repo (ikon, `.github/workflows/pages.yml`) tetap sama.

## Lewat browser (tanpa git)

1. Ekstrak `latihan-cbt-obgin-update.zip`. Isinya 5 file tadi.
2. Buka repo Anda di github.com, misalnya `github.com/<nama-anda>/latihan-cbt-obgin`.
3. Klik **Add file → Upload files**.
4. Seret kelima file ke halaman itu. File lama dengan nama yang sama otomatis tertimpa.
5. Di kolom pesan commit, tulis misalnya `Update: bank POGI + INACOG`, lalu klik **Commit changes**.
6. Buka tab **Actions**. Tunggu proses "Deploy to GitHub Pages" selesai dan bertanda centang hijau, biasanya 1–2 menit.
7. Buka situs Anda. Halaman yang benar menulis **750 soal unik … + bank POGI/INACOG**. Bila masih tampil versi lama:
   - di laptop, tekan **Ctrl+Shift+R** (Mac: **Cmd+Shift+R**);
   - di HP, tutup lalu buka lagi tab atau aplikasinya.

Riwayat jawaban Anda tidak hilang, karena tersimpan di browser dan kode soal lama tidak berubah.

## Lewat git

```bash
cd latihan-cbt-obgin
# salin 5 file dari zip update ke folder ini
git add index.html data.json sw.js README.md UPDATE.md
git commit -m "Update: bank POGI + INACOG"
git push
```

## Bila Actions gagal (tanda silang merah)

- Klik run yang gagal, lalu lihat langkah mana yang merah.
- Langkah **Validate data.json** gagal berarti `data.json` rusak atau terpotong saat upload. Upload ulang file dari zip.
- Langkah deploy gagal: pastikan **Settings → Pages → Source** masih **GitHub Actions**, lalu klik **Re-run all jobs**.

## Update berikutnya

Setiap kali mengganti soal, naikkan angka cache di `sw.js` (sekarang `cbt-obgin-v3`, berikutnya `v4`) supaya HP yang sudah menyimpan versi offline ikut mengambil versi baru.
