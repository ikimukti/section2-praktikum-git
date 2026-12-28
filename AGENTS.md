# AGENTS.md

Panduan untuk agen AI dan kontributor otomatis yang bekerja di repo ini.

## Tentang repo

`section2-praktikum-git` adalah arsip praktikum Basic Version and Branch
Management (Git) tahun 2022. Isi utamanya latihan branch: `index.html`
statis ada di branch `development`/`featureA`/`featureB`, sedangkan branch
default `main` berisi dokumentasi, lisensi, dan CI. Tidak ada kode aplikasi,
dependensi, atau proses build.

## Aturan penting

- Branch `development`, `featureA`, `featureB`, dan `master` adalah artefak
  tugas praktikum bersejarah. Jangan mengubah, menghapus, atau menggabungkan
  branch-branch itu tanpa keputusan eksplisit pemilik repo.
- `LICENSE` adalah GPL-3.0 yang sudah ada; jangan diganti.
- Jangan pernah meng-commit secret, token, atau file `.env` asli.
- Perubahan di `main` sebatas dokumentasi, tata kelola, `.gitignore`, dan CI
  ringan, kecuali pemilik meminta lain.

## Verifikasi

Tidak ada test suite. Pemeriksaan yang ada adalah pipeline Woodpecker di
`.woodpecker.yaml` (keberadaan file wajib dan struktur dasar HTML bila
`index.html` ada). Perintah build/test lain belum terverifikasi karena
memang tidak ada stack aplikasi di repo ini.

## Menulis issue

Gunakan template di `.github/ISSUE_TEMPLATE/`. Setiap temuan wajib disertai
bukti yang bisa dicek ulang: path file dan nomor baris, nama branch dan hash
commit, atau output perintah. Klaim tanpa bukti dilabeli "kandidat".
