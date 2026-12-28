# section2-praktikum-git

Praktikum **Basic Version and Branch Management (Git)**. Tugas praktikum ada di
slide ke 75 dan dikumpulkan melalui GitHub.

## Status

Repo arsip praktikum (dibuat 2022-02-17). Branch default `main` berisi
dokumentasi dan konfigurasi CI; hasil latihan HTML-nya ada di branch-branch
praktikum di bawah, belum digabung ke `main`. Keputusan menggabungkannya
ada di tangan pemilik repo — lihat issue audit terkait.

## Branch

| Branch | Isi terbukti |
| --- | --- |
| `main` | Branch default. `README.md`, `LICENSE`, `.gitignore`, `.woodpecker.yaml`, dokumen tata kelola. Tidak ada `index.html`. |
| `development` | Hasil gabungan latihan: `index.html` (1.465 byte) berisi fitur A dan B. |
| `featureA` | Latihan fitur A, `index.html` versi awal. |
| `featureB` | Latihan fitur B, `index.html` (1.170 byte) dengan daftar dan tabel. |
| `master` | Branch awal praktikum; `index.html`-nya kosong (0 byte). |

## Cara melihat hasil praktikum

Buka `index.html` pada branch `development` di GitHub, atau clone lalu
checkout branch tersebut dan buka file-nya di browser:

```bash
git clone https://github.com/ikimukti/section2-praktikum-git.git
cd section2-praktikum-git
git checkout development
# buka index.html di browser
```

Tidak ada proses build atau dependensi; halamannya HTML statis.

## CI

`.woodpecker.yaml` menjalankan pemeriksaan ringan: file wajib ada dan tidak
kosong, dan bila `index.html` ada di branch yang diuji, struktur dasarnya
(`<!DOCTYPE html>`, `</html>`) diperiksa.

## Lisensi

[GNU General Public License v3.0](LICENSE) (GPL-3.0), sesuai file `LICENSE`
yang sudah ada di repo ini.
