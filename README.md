# Latihan CBT Obgin

Bank latihan soal pilihan ganda untuk CBT UNAS PPDS Obstetri dan Ginekologi. Isinya 755 soal unik: 503 soal ujian dari 15 sitting UNAS (Januari 2023 sampai Oktober 2026), Kumpulan Bajawa 2025–2026, dan file KOMPILASI UNAS ALL, ditambah 247 soal dari bank latihan POGI dan INACOG serta 5 contoh soal (contoh.docx). Sebanyak 67 soal menampilkan gambarnya.

Sejak 20 Desember 2026 ada tambahan 6.712 soal latihan dari 6 buku (Lange Q&A, Blueprints, Williams Study Guide ed. 23 dan 25, MRCOG Part 1 dan Part 2) dengan 866 gambar. Pilih bukunya di filter **Sumber soal**. Soal buku disimpan terenkripsi dan hanya terbuka dengan password, yang diminta setiap kali halaman dibuka dan tidak disimpan di browser; aksesnya berakhir setelah 9 Januari 2027. Soal buku tidak masuk peta topik, target harian, dan simulasi UNAS.

Fiturnya:
- latihan per topik dan sitting, dengan mode flashcard;
- simulasi ujian berwaktu;
- peta topik, hitung mundur, dan target harian menuju ujian 8–9 Januari 2027.

Situs ini statis: hanya HTML, JSON, dan JavaScript, tanpa server dan tanpa build.

## Isi folder

| File | Fungsi |
| --- | --- |
| `index.html` | Seluruh tampilan dan logika aplikasi |
| `data.json` | Bank soal UNAS, kunci, catatan sumber, gambar, statistik topik |
| `buku.bin` | 6.712 soal latihan dari 6 buku, terenkripsi (perlu password) |
| `img-la.bin`, `img-mr1.bin`, `img-mr2.bin`, `img-w23.bin`, `img-w25.bin` | Gambar soal buku, terenkripsi, satu file per buku |
| `manifest.webmanifest`, `icons/` | Supaya bisa dipasang di layar utama HP seperti aplikasi |
| `sw.js` | Menyimpan halaman dan soal supaya tetap bisa dibuka tanpa internet |
| `.github/workflows/pages.yml` | Deploy otomatis ke GitHub Pages setiap kali ada push ke `main` |
| `.nojekyll` | Mencegah GitHub memproses situs dengan Jekyll |

## Deploy ke GitHub Pages

### Cara 1: lewat browser, tanpa git

1. Buka https://github.com/new. Beri nama repo, misalnya `latihan-cbt-obgin`, lalu klik **Create repository**.
2. Klik **uploading an existing file**, lalu seret **seluruh isi** folder ini ke halaman itu, termasuk folder `.github` dan file `.nojekyll`.
   - Folder dan file yang namanya diawali titik sering tersembunyi di Finder atau Explorer. Di Mac, tekan Cmd+Shift+. untuk menampilkannya.
3. Klik **Commit changes**.
4. Buka **Settings → Pages**. Di bagian **Build and deployment → Source**, pilih **GitHub Actions**.
5. Buka tab **Actions** dan tunggu workflow "Deploy ke GitHub Pages" berwarna hijau, sekitar 1 menit.
   - Bila workflow belum jalan, klik workflow itu lalu **Run workflow**.
6. Situs aktif di `https://<username>.github.io/latihan-cbt-obgin/`.

### Cara 2: lewat git

```bash
cd latihan-cbt-obgin
git init -b main
git add .
git commit -m "Latihan CBT Obgin"
git remote add origin https://github.com/<username>/latihan-cbt-obgin.git
git push -u origin main
```

Lalu lanjutkan dari langkah 4 di atas.

## Memperbarui situs yang sudah jalan

Lihat [UPDATE.md](UPDATE.md).

## Hal yang perlu diketahui

- **Situs GitHub Pages bisa dibuka siapa saja yang tahu alamatnya**, walaupun repo-nya private. Pages dari repo private juga butuh akun GitHub Pro.
  - Bank soal ini disusun dari file rekap dan kesepakatan teman-teman. Jangan sebar alamatnya bila file sumbernya tidak untuk umum.
- **Riwayat jawaban tersimpan di browser masing-masing** (localStorage).
  - Riwayat dari versi Claude tidak ikut pindah ke situs ini.
  - Riwayat di HP dan laptop juga terpisah.
- **Mode offline**: setelah situs dibuka sekali dengan internet, halaman dan soal tetap bisa dibuka tanpa koneksi.
  - Di HP, pilih **Add to Home Screen** supaya terbuka seperti aplikasi.
- **Memperbarui soal**: ganti `data.json` (dan `index.html` bila perlu), lalu naikkan angka di baris `const CACHE = 'cbt-obgin-v7'` pada `sw.js`, misalnya menjadi `v8`, supaya browser mengambil versi baru. Setelah itu commit.
- **Mencoba di komputer sendiri**: jalankan `python3 -m http.server` di folder ini, lalu buka http://localhost:8000. Membuka `index.html` langsung dengan klik ganda tidak bisa, karena browser memblokir pemuatan `data.json` dari file lokal.

## Tanda kunci

- **Kunci dari file sumber**: opsi yang distabilo di file rekap atau kesepakatan.
- **Kunci berbeda antar sumber**: semua versi kunci ditampilkan beserta sumbernya.
- **Inferensi Claude** (29 soal, semuanya Oktober 2026): jawaban berdasarkan pedoman, bukan kesepakatan forum. Cocokkan dengan kunci kesepakatan bila sudah ada.
