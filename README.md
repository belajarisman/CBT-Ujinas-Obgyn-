# Latihan CBT Obgin

Bank latihan soal pilihan ganda untuk CBT PPDS Obstetri dan Ginekologi. Isinya 498 soal unik.

Fiturnya:
- latihan per topik dan sitting, dengan mode flashcard;
- simulasi ujian berwaktu;
- peta topik, hitung mundur, dan target harian menuju ujian 8–9 Januari 2027.


## Hal yang perlu diketahui

- **Situs GitHub Pages bisa dibuka siapa saja yang tahu alamatnya**, walaupun repo-nya private. Pages dari repo private juga butuh akun GitHub Pro.
- **Riwayat jawaban tersimpan di browser masing-masing** (localStorage).
  - Riwayat di HP dan laptop juga terpisah.
- **Mode offline**: setelah situs dibuka sekali dengan internet, halaman dan soal tetap bisa dibuka tanpa koneksi.
  - Di HP, pilih **Add to Home Screen** supaya terbuka seperti aplikasi.
- **Memperbarui soal**: ganti `data.json` (dan `index.html` bila perlu), lalu naikkan angka di baris `const CACHE = 'cbt-obgin-v1'` pada `sw.js`, misalnya menjadi `v2`, supaya browser mengambil versi baru. Setelah itu commit.
- **Mencoba di komputer sendiri**: jalankan `python3 -m http.server` di folder ini, lalu buka http://localhost:8000. Membuka `index.html` langsung dengan klik ganda tidak bisa, karena browser memblokir pemuatan `data.json` dari file lokal.

## Tanda kunci
- **Kunci dari file sumber**: opsi yang distabilo di file rekap atau kesepakatan.
- **Kunci berbeda antar sumber**: semua versi kunci ditampilkan beserta sumbernya.
- **Inferensi Claude** (29 soal, semuanya Oktober 2026): jawaban berdasarkan pedoman, bukan kesepakatan forum. Cocokkan dengan kunci kesepakatan bila sudah ada.
