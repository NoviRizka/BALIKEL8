Perubahan: Memisahkan dokumentasi kunjungan menjadi halaman terpisah.

File baru yang ditambahkan:
- `makrab.html` - Dokumentasi Makrab (Jimbaran)
- `balai-diklat.html` - Dokumentasi Kunjungan ke Balai Diklat Industri Denpasar
- `gwk.html` - Dokumentasi Patung GWK
- `pandawa.html` - Dokumentasi Pantai Pandawa
- `ulundanu.html` - Dokumentasi Candi Ulundanu

Perubahan pada `index.html`:
- Tombol "selengkapnya" pada tiap item dokumentasi sekarang mengarah ke halaman masing-masing.

Cara menambah dokumentasi baru:
1. Tambah file HTML baru di root workspace (mis. `nama-lokasi.html`).
2. Gunakan header/footer yang sama seperti halaman lain (copy header/footer dari `index.html`).
3. Letakkan gambar ke `assets/images` dan referensikan melalui `assets/images/namafile.jpg`.
4. Tambahkan link dari `index.html` pada bagian dokumentasi (ubah bagian `venue-item` -> `main-white-button` untuk mengarah ke halaman baru).

Catatan:
- Tidak ada perubahan pada file CSS/JS utama; halaman baru memakai `assets/css/tooplate-artxibition.css` dan `assets/js/custom.js`.
- Jika ingin menambah lebih banyak gambar, gunakan kelas `img-fluid` untuk menjaga responsivitas.

Dibuat otomatis oleh alat bantu pengembangan.