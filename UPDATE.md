# Cara deploy update (versi 20 Desember 2026: tambahan 6.712 soal dari 6 buku)

Update ini menambah 6 file baru (`buku.json`, `img-la.json`, `img-mr1.json`, `img-mr2.json`, `img-w23.json`, `img-w25.json`) dan mengganti `index.html`, `sw.js`, `README.md`, `UPDATE.md`. Jadi totalnya 10 file. `data.json`, ikon, dan `.github/workflows/pages.yml` tidak berubah.

## Lewat browser (tanpa git)

1. Ekstrak `latihan-cbt-obgin-update.zip`. Isinya 10 file tadi.
2. Buka repo Anda di github.com, misalnya `github.com/<nama-anda>/latihan-cbt-obgin`.
3. Klik **Add file → Upload files**.
4. Seret kesepuluh file ke halaman itu. File lama dengan nama yang sama otomatis tertimpa. File terbesar, `img-w25.json`, sekitar 16 MB, masih di bawah batas upload browser GitHub (25 MB).
5. Di kolom pesan commit, tulis misalnya `Update: soal buku`, lalu klik **Commit changes**.
6. Buka tab **Actions**. Tunggu proses deploy selesai dan bertanda centang hijau, biasanya 1–2 menit.
7. Buka situs Anda. Judul atas yang benar menulis **ditambah 6.712 soal dari 6 buku**, dan di tab Latihan ada filter **Sumber soal**. Bila masih tampil versi lama:
   - di laptop, tekan **Ctrl+Shift+R** (Mac: **Cmd+Shift+R**);
   - di HP, tutup lalu buka lagi tab atau aplikasinya.

Riwayat jawaban Anda tidak hilang, karena tersimpan di browser dan kode soal lama tidak berubah.

## Lewat git

```bash
cd latihan-cbt-obgin
# salin 10 file dari zip update ke folder ini
git add index.html sw.js README.md UPDATE.md buku.json img-*.json
git commit -m "Update: soal buku"
git push
```

## Bila Actions gagal (tanda silang merah)

- Klik run yang gagal, lalu lihat langkah mana yang merah.
- Langkah **Cek data.json valid** gagal berarti `data.json` rusak atau terpotong saat upload. Upload ulang file dari zip.
- Langkah deploy gagal: pastikan **Settings → Pages → Source** masih **GitHub Actions**, lalu klik **Re-run all jobs**.

## Update berikutnya

Setiap kali mengganti soal, naikkan angka cache di `sw.js` (sekarang `cbt-obgin-v5`, berikutnya `v6`) supaya HP yang sudah menyimpan versi offline ikut mengambil versi baru.
