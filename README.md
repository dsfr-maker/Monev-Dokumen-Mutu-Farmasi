# Pengendalian Dokumen Jurusan

Dashboard web untuk mengunggah, menelaah, dan memonitor dokumen jurusan.

- **Tampilan:** `index.html` (statis, di-host di GitHub Pages)
- **Backend:** `apps-script/Code.gs` (Google Apps Script)
- **Data:** Google Sheets. **Berkas:** Google Drive, bersifat privat dan hanya bisa diunduh lewat aplikasi sesuai peran.

## Peran dan alur

| Peran | Mengunggah | Menelaah | Melihat |
|---|---|---|---|
| Dosen (daftar sendiri) | RPS, Kontrak Kuliah, Bahan Ajar | - | Dokumennya sendiri |
| Kaprodi | Kurikulum, SK Jabatan Dosen, Ijazah, Laporan Pendidikan/Penelitian/Pengabdian | Dokumen dosen di prodinya | Semua dokumen prodinya + Monev |
| Kajur | - | Dokumen yang diunggah kaprodi | Semua dokumen + Monev |

Dokumen baru berstatus **Diajukan**. Penelaah memilih **Disetujui** atau **Perlu revisi** (dengan catatan). Unggah perbaikan menaikkan versi dan mengajukan ulang. Versi lama tetap tersimpan di Drive.

## Pemasangan

1. **Buat Google Sheet** baru (mis. "Pengendalian Dokumen") di akun Google institusi/jurusan. Buka **Ekstensi > Apps Script**.
2. Tempel isi `apps-script/Code.gs`. Di bagian `CFG` sesuaikan `PRODI` dan `SEMESTER`.
3. Pilih fungsi `setup` lalu **Jalankan**, dan setujui izin akses. Ini membuat tab `Users`, `Dokumen`, `MataKuliah` serta folder induk di Drive.
4. Isi tab **MataKuliah** (satu baris per mata kuliah): `semester` (persis seperti `CFG.SEMESTER`), `kode`, `nama`, `prodi`, `email` (email dosen pengampu). Tab ini dipakai untuk monev kepatuhan.
5. **Deploy > Deployment baru > Aplikasi web**. Jalankan sebagai: **Saya**. Yang memiliki akses: **Siapa saja**. Salin URL yang berakhiran `/exec`.
6. **GitHub:** buat repo baru, unggah `index.html` (dan README ini). Di `index.html` ganti `API_URL` dengan URL langkah 5. Aktifkan **Settings > Pages > Deploy from a branch > main / root**.
7. Buka alamat GitHub Pages dan daftar sebagai dosen. Untuk kaprodi dan kajur, daftar dulu, lalu ubah kolom `role` di tab `Users` menjadi `kaprodi` atau `kajur` (dan pastikan kolom `prodi` benar).

## Pemeliharaan

- **Ganti semester:** ubah `CFG.SEMESTER`, isi MataKuliah semester baru, lalu **Deploy > Kelola deployment > Edit > Versi baru** (URL tetap sama).
- **Ubah kategori/prodi:** edit `CFG.KATEGORI` atau `CFG.PRODI` lalu deploy versi baru.
- **Reset kata sandi:** hapus baris pengguna di tab `Users`, lalu minta yang bersangkutan mendaftar ulang (dokumen lama tetap terkait emailnya).

## Batasan dan keamanan

- Kata sandi disimpan sebagai hash SHA-256 dengan salt. Sesi berlaku 6 jam. Belum ada pembatasan percobaan masuk.
- URL web app bersifat publik, tetapi semua data dan berkas membutuhkan login dan dibatasi per peran.
- Ukuran berkas maksimal 8 MB (`CFG.MAKS_MB`). Berkas yang lebih besar perlu skema unggah lain.
- Dokumen seperti ijazah dan SK bersifat pribadi. Batasi siapa yang diberi peran `kaprodi`/`kajur`, dan simpan Sheet di akun yang dikelola jurusan.
- Kuota Google Apps Script berlaku (waktu eksekusi dan jumlah panggilan per hari). Cukup untuk satu jurusan, tetapi bukan untuk lalu lintas besar.
