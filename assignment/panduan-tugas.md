# Panduan Tugas Mini-SLR
## AI dan Keamanan Ekosistem Open Source

### 1. Deskripsi dan tujuan
Susun tinjauan literatur sistematis skala mini mengenai pemanfaatan AI untuk menemukan, menganalisis, dan menangani kerentanan perangkat lunak, khususnya dalam ekosistem open source. Kajian juga membahas keamanan rantai pasok perangkat lunak dan tanggung jawab etis profesional.

Mahasiswa diharapkan mampu menyusun strategi pencarian, menyeleksi sumber ilmiah, membandingkan metode dan temuan, menyintesis literatur, serta menjelaskan implikasi etika profesi.

### 2. Pertanyaan penelitian
**Pilih 2 dari 4 RQ berikut.** Laporan cukup membahas dan menjawab dua RQ yang dipilih.

- **RQ1:** Bagaimana Artificial Intelligence dimanfaatkan untuk mendeteksi bug dan kerentanan keamanan perangkat lunak?
- **RQ2:** Apa saja jenis ancaman dan kerentanan keamanan yang dihadapi oleh ekosistem perangkat lunak open source?
- **RQ3:** Bagaimana AI dapat dimanfaatkan untuk meningkatkan keamanan perangkat lunak dan software supply chain?
- **RQ4:** Apa tantangan etika dan tanggung jawab profesional dalam penggunaan AI untuk menemukan dan menangani kerentanan keamanan?

Tuliskan pilihan RQ di `PRESENSI.md`. Pilihan masih boleh diganti setelah pencarian literatur awal, asalkan `search/search-strategy.md` dan laporan ikut disesuaikan. RQ boleh dikembangkan menjadi subpertanyaan yang lebih spesifik sesuai literatur yang ditemukan.

### 3. Sumber dan kata kunci
Gunakan IEEE Xplore, ACM Digital Library, ScienceDirect, SpringerLink, atau Google Scholar.

Contoh kata kunci:
- AI-assisted vulnerability detection
- machine learning for software security
- open source software vulnerabilities
- AI-based fuzzing
- software supply chain security
- AI and cybersecurity ethics
- automated vulnerability discovery

Catat tanggal pencarian, database, query, filter, dan jumlah hasil dalam `search/search-log.md`.

### 4. Kriteria seleksi
**Inklusi:** artikel jurnal/prosiding ilmiah; relevan dengan minimal satu RQ yang dipilih; metode atau temuan dapat dianalisis; utamakan tahun 2021–2026.

**Eksklusi:** artikel duplikat; tulisan populer tanpa dasar ilmiah memadai; artikel yang hanya menyebut AI/open source sepintas; sumber yang metadata atau isinya tidak dapat diverifikasi.

Target minimal **5 artikel ilmiah**. Laporan keamanan, dokumentasi teknis, dan situs resmi boleh menjadi pendukung, tetapi tidak dihitung dalam lima artikel tersebut.

### 5. Tahapan Mini-SLR
1. Pahami fokus, lalu pilih 2 RQ.
2. Susun kata kunci dan query.
3. Lakukan pencarian serta catat hasil.
4. Hapus duplikasi dan seleksi judul/abstrak.
5. Periksa teks lengkap artikel terpilih.
6. Ekstrak informasi ke matriks.
7. Sintesis temuan berdasarkan tema/RQ.
8. Tulis laporan dan verifikasi referensi.
9. Isi pernyataan penggunaan AI.
10. Commit dan push perubahan secara bertahap.

### 6. Struktur laporan (5–7 halaman)
Tidak termasuk sampul dan daftar pustaka.
1. **Pendahuluan:** latar belakang, masalah, tujuan, dan 2 RQ yang dipilih.
2. **Metode Mini-SLR:** database, query, tanggal pencarian, kriteria seleksi, proses pencarian.
3. **Hasil:** tabel ringkasan literatur (No., Penulis/Tahun, Fokus Penelitian, Metode, Temuan Utama), karakteristik artikel dan temuan tematik.
4. **Analisis dan Pembahasan:** sintesis lintas artikel untuk 2 RQ yang dipilih, perbedaan temuan, keterbatasan bukti, serta implikasi etika profesi secara singkat.
5. **Kesimpulan:** jawaban atas 2 RQ yang dipilih dan rekomendasi.
6. **AI Acknowledgement:** ditulis di dalam laporan, bukan hanya di file terpisah.
7. **Daftar pustaka.**

### 7. Format
- A4; Times New Roman 12 pt; spasi 1,5.
- Margin kiri/atas 3 cm; kanan/bawah 2,5 cm.
- Laporan akhir PDF dengan nama `NIM_Nama_MiniSLR_Pertemuan13.pdf`, disimpan di `report/`.
- Cara ekspor: `docs/panduan-ekspor-pdf.md`.
- Gunakan gaya sitasi **IEEE** secara konsisten: nomor dalam kurung siku di teks, misalnya [1], dan daftar pustaka diurutkan sesuai kemunculan pertama di teks.
- Kutipan dan parafrasa harus merujuk pada sumber asli.

### 8. Penggunaan AI
AI boleh membantu mengembangkan kata kunci, memahami konsep, mengorganisasi tabel ekstraksi, dan memeriksa bahasa.

AI **tidak boleh** digunakan untuk:
- membuat referensi, nama penulis, DOI, atau hasil penelitian fiktif;
- menghasilkan ringkasan artikel tanpa membaca dan memverifikasi artikel aslinya;
- menyerahkan hasil generasi AI sebagai analisis pribadi tanpa pemeriksaan dan pemahaman;
- membuat keseluruhan laporan tanpa kontribusi intelektual mahasiswa;
- mengutip informasi yang tidak dapat diverifikasi.

Mahasiswa wajib mengungkapkan penggunaan AI dan bertanggung jawab atas seluruh isi.

### 9. Pengumpulan melalui GitHub
1. Buat repository **privat** dari template dengan nama `mini-slr-NIM-nama`, pada organization kelas jika tersedia.
2. **Presensi:** pada branch `laporan`, isi `PRESENSI.md`, commit, push, lalu buka Pull Request ke `main` berjudul `Mini-SLR - NIM - Nama`.
3. Kerjakan tugas pada branch yang sama dengan commit bermakna di setiap tahap.
4. Simpan log pencarian, matriks, referensi, laporan Markdown dan PDF, serta AI acknowledgement.
5. Setelah selesai, centang daftar periksa di Pull Request tersebut.
6. Kirim tautan Pull Request, hash commit terakhir, dan PDF melalui email sebelum batas waktu (format di bawah).

Versi yang dinilai adalah commit dengan hash yang dikirimkan. Jangan melakukan merge sebelum tugas dinilai. Riwayat commit adalah dokumentasi proses, bukan satu-satunya bukti kepengarangan.

Panduan langkah demi langkah: `docs/panduan-git-dasar.md`.

**Presensi:** dihitung dari waktu Pull Request dibuka dan jawaban `PRESENSI.md` yang terisi lengkap.  
**Batas presensi:** Minggu, 27 Desember 2026, pukul 23.59 WIB  
**Batas pengumpulan:** Senin, 11 Januari 2027, pukul 23.59 WIB  
**Kanal pengumpulan:** email dosen yang telah dibagikan di grup WhatsApp kelas

Format email:
- **Subjek:** `[MiniSLR-P13] NIM - Nama`
- **Isi:** tautan Pull Request dan hash commit terakhir
- **Lampiran:** `NIM_Nama_MiniSLR_Pertemuan13.pdf`
