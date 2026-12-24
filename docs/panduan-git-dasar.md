# Panduan Git dan GitHub Dasar

## Istilah
- **Repository:** tempat menyimpan file dan riwayat perubahan.
- **Git:** sistem version control.
- **GitHub:** layanan hosting repository.
- **Clone:** menyalin repository ke komputer.
- **Branch:** jalur kerja terpisah dari versi utama (`main`).
- **Commit:** rekaman perubahan.
- **Push:** mengirim commit lokal ke GitHub.
- **Pull Request (PR):** pengajuan agar perubahan di suatu branch ditinjau dan digabungkan.

## 1. Persiapan (sekali saja)
Pasang Git dari https://git-scm.com, lalu atur identitas. Gunakan email yang terdaftar di akun GitHub.

```bash
git config --global user.name "Nama Lengkap"
git config --global user.email "email@contoh.com"
```

GitHub tidak menerima kata sandi akun saat `git push`. Di Windows, Git akan membuka browser untuk masuk. Di macOS/Linux, pasang GitHub CLI lalu jalankan `gh auth login`.

## 2. Membuat repository dari template
Terima dulu undangan organization `rsk-etika-profesi` melalui email atau https://github.com/orgs/rsk-etika-profesi/invitation.

1. Buka https://github.com/rsk-etika-profesi/mini-slr-template.
2. Klik **Use this template** → **Create a new repository**.
3. Pada **Owner**, ganti akun pribadi menjadi **`rsk-etika-profesi`**. GitHub otomatis memilih akun pribadi, jadi jangan sampai terlewat.
4. Beri nama `mini-slr-NIM-nama` (huruf kecil, tanpa spasi).
5. Pilih visibilitas **Private**.
6. Klik **Create repository**.

Setelah selesai, pastikan alamatnya diawali `github.com/rsk-etika-profesi/`.

### Jika Owner telanjur salah
- **Belum mengerjakan apa pun:** buat ulang repository dengan Owner yang benar.
- **Sudah mengerjakan:** buka **Settings → General → Danger Zone → Transfer ownership**, lalu pindahkan ke `rsk-etika-profesi`. Setelah itu, perbarui alamat di komputer:

```bash
git remote set-url origin URL-REPOSITORY-BARU
```

Jika `rsk-etika-profesi` tidak muncul di pilihan Owner, pastikan undangan sudah diterima. Jika tetap tidak muncul, hubungi dosen.

## 3. Clone dan membuat branch
```bash
git clone URL-REPOSITORY
cd mini-slr-NIM-nama
git switch -c laporan
```

Kerjakan semuanya di branch `laporan`. Jangan mengubah `main` secara langsung.

## 4. Presensi: commit dan Pull Request pertama
Isi `PRESENSI.md`, lalu jalankan:

```bash
git status
git add PRESENSI.md
git commit -m "Mengisi presensi pertemuan 13"
git push -u origin laporan
```

Kemudian di GitHub:
1. Pilih **Pull requests → New pull request**.
2. Pilih **base: `main`** dan **compare: `laporan`**.
3. Beri judul `Mini-SLR - NIM - Nama`.
4. Klik **Create pull request**. Centang bagian presensi saja; daftar periksa akhir dibiarkan kosong dulu.

Waktu yang dihitung sebagai presensi adalah waktu Pull Request dibuka di GitHub, bukan tanggal commit. **Jangan klik Merge atau Close**, karena PR ini dipakai sampai tugas dikumpulkan.

### Alternatif: presensi lewat browser
Gunakan cara ini jika Git di komputer belum siap.

1. Buka repository milikmu di GitHub, lalu klik `PRESENSI.md`.
2. Klik ikon pensil di kanan atas isi file, lalu isi presensinya.
3. Klik **Commit changes...**. Sebuah jendela kecil akan muncul.
4. Isi pesan commit, misalnya `Mengisi presensi pertemuan 13`.
5. Pilih **Create a new branch for this commit and start a pull request**.
6. Pada kolom nama branch, ganti isinya menjadi `laporan`. Kolom ini **bukan** untuk judul Pull Request.
7. Klik **Propose changes**.
8. Pada halaman berikutnya, ganti judul `Update PRESENSI.md` menjadi `Mini-SLR - NIM - Nama`.
9. Klik **Create pull request**.

Untuk melanjutkan di komputer setelah itu, clone repository lalu jalankan `git switch laporan` (tanpa `-c`, karena branch-nya sudah ada).

**Jika ada yang keliru:**
- **Telanjur commit ke `main`:** ubah `PRESENSI.md` sekali lagi, lalu ulangi mulai langkah 3.
- **Nama branch bukan `laporan`:** presensi tetap sah. Lanjutkan memakai branch itu, dan ganti kata `laporan` pada perintah Git dengan nama branch tersebut.
- **Judul PR belum diganti:** buka PR, klik ikon pensil atau **Edit** di sebelah judul, lalu perbaiki.

## 5. Menyimpan perubahan berikutnya
```bash
git status
git add search/search-strategy.md
git commit -m "Menambahkan strategi pencarian literatur"
git push
```

Ulangi untuk setiap kelompok perubahan yang bermakna. PR akan diperbarui otomatis.

### Contoh pesan commit
- `Mengisi identitas dan strategi pencarian`
- `Mencatat hasil pencarian IEEE Xplore`
- `Menambahkan hasil seleksi artikel`
- `Memperbarui matriks ekstraksi`
- `Menyusun analisis dan pembahasan RQ pertama`
- `Menambahkan laporan PDF dan pernyataan AI`

Hindari pesan seperti `update`, `revisi`, atau `fix` tanpa keterangan.

## 6. Mengumpulkan laporan akhir
1. Pastikan semua perubahan sudah di-push ke branch `laporan`.
2. Buka PR yang dibuat saat presensi, lalu centang daftar periksanya.
3. Ambil hash commit terakhir dengan `git rev-parse HEAD`.
4. Kirim tautan PR, hash commit, dan PDF ke email dosen yang dibagikan di grup WhatsApp kelas. Format email ada di `assignment/panduan-tugas.md`.

Jika ada masukan dosen, perbaiki di branch `laporan`, commit, lalu push. **Jangan klik Merge sebelum tugas dinilai.**

## 7. Masalah yang sering muncul
| Gejala | Yang dilakukan |
|---|---|
| `Author identity unknown` | Jalankan `git config` pada langkah 1 |
| `Authentication failed` | Masuk ulang melalui browser atau `gh auth login` |
| `rejected ... fetch first` | Jalankan `git pull --rebase origin laporan`, lalu `git push` |
| Salah menambahkan file, belum commit | `git restore --staged NAMA-FILE` |
| Dosen tidak dapat melihat repository | Periksa Owner, lihat "Jika Owner telanjur salah" pada langkah 2 |
| Tidak ada perubahan saat membuat PR | Pastikan sudah commit dan push di branch `laporan` |

Mahasiswa yang belum terbiasa dengan terminal dapat mengedit file melalui browser GitHub (tetap pilih branch `laporan`). Namun, untuk latihan Git, cobalah clone, add, commit, dan push.

**Keamanan:** jangan menyimpan password, access token, atau data rahasia dalam repository. Jika token terlanjur ter-push, segera cabut token itu di GitHub; menghapus filenya saja tidak cukup karena riwayatnya masih tersimpan.
