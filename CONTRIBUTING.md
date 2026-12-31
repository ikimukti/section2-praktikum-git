# Kontribusi

Repo ini arsip praktikum Git tahun 2022, jadi kontribusinya terbatas pada
perbaikan dokumentasi, tata kelola, dan CI ringan di branch `main`.

## Sebelum mengubah

- Branch `development`, `featureA`, `featureB`, dan `master` adalah artefak
  tugas asli; jangan diubah atau dihapus tanpa persetujuan pemilik.
- Lisensi repo GPL-3.0 (lihat `LICENSE`) dan tidak diganti sepihak.
- Jangan meng-commit secret/token/file `.env` asli.

## Melaporkan masalah atau usulan

Pakai template issue yang tersedia (laporan bug, usulan fitur, audit).
Sertakan bukti yang bisa dicek ulang: file dan baris, branch dan hash
commit, langkah reproduksi, dan output yang relevan. Tanpa bukti, temuan
dilabeli "kandidat".

## Pull request

- Base/target PR adalah `main`. Jangan membuka PR ke branch artefak
  praktikum (`development`/`featureA`/`featureB`/`master`).
- Review oleh pemilik repo (`.github/CODEOWNERS`: `* @ikimukti`).

- Satu PR satu tema, jelaskan bukti dan dampaknya.
- Sebutkan cara verifikasi; repo ini tidak punya test suite, pemeriksaannya
  pipeline Woodpecker (`.woodpecker.yaml`); pipeline itu belum terbukti
  terpicu di ci.dijoki.in, jadi jalankan pemeriksaan yang sama secara
  manual dan sebut hasilnya di PR.
- Perintah build/test di luar itu belum terverifikasi.
