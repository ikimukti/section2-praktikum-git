# section2-praktikum-git

Praktikum **Basic Version and Branch Management (Git)**. Tugas praktikum ada di
slide ke 75 dan dikumpulkan melalui GitHub.

## Status

Repo arsip praktikum (dibuat 2022-02-17). Branch default `main` berisi
dokumentasi dan konfigurasi CI; hasil latihan HTML-nya ada di branch-branch
praktikum di bawah, belum digabung ke `main`. Keputusan menggabungkannya
ada di tangan pemilik repo — lihat [issue #3](https://github.com/ikimukti/section2-praktikum-git/issues/3).

## Branch

| Branch | Isi terbukti |
| --- | --- |
| `main` | Branch default. `README.md`, `LICENSE`, `.gitignore`, `.woodpecker.yaml`, dokumen tata kelola. Tidak ada `index.html`. |
| `development` | Hasil gabungan latihan: `index.html` berisi fitur A dan B (daftar bernomor dan tabel). |
| `featureA` | Latihan fitur A, `index.html` versi awal. |
| `featureB` | Latihan fitur B, `index.html` dengan daftar dan tabel. |
| `master` | Branch awal praktikum; `index.html`-nya kosong. |


## Isi fitur (dari berkas branch, bukan slide)

- `featureA`: halaman awal dengan judul dan daftar bernomor
  ("Ini Nomor 1" sampai "Ini Nomor 5").
- `featureB`: menambah bagian fitur B dengan daftar dan tabel.
- `development`: gabungan keduanya, hasil akhir latihan.
Sumber/ringkasan tugas slide 75 sendiri belum ada di repo; tautan atau
ringkasannya menunggu pemilik, tidak dikarang di sini (issue #15).
Dokumen menyebut repo ini arsip praktikum; Wiki/Projects GitHub
dimatikan 2027-01-02 dan label undangan kontribusi dicabut agar tidak
bertentangan dengan status arsip. Menggabungkan `development` ke
`main`, melindungi branch, atau mengarsipkan repo tetap keputusan
pemilik (issue #3/#4/#14); branch artefak tidak diubah sepihak.

## Cara melihat hasil praktikum

Paling cepat: buka langsung
[`index.html` pada branch `development`](https://github.com/ikimukti/section2-praktikum-git/blob/development/index.html)
di GitHub. Atau clone lalu checkout branch tersebut dan buka file-nya di
browser:

```bash
git clone https://github.com/ikimukti/section2-praktikum-git.git
cd section2-praktikum-git
git checkout development
# buka index.html di browser, mis. xdg-open index.html (Linux) / open index.html (macOS) / start index.html (Windows)
git switch main   # kembali ke branch default sesudah melihat
```

Tidak ada proses build atau dependensi; halamannya HTML statis.

## CI

`.woodpecker.yaml` (image `alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e`) menjalankan pemeriksaan ringan:
file wajib ada dan tidak kosong, `LICENSE` teks GPL, blank issue mati,
tidak ada file secret terlarang, dan bila `index.html` ada di branch yang
diuji, doctype di awal file, `</html>`, dan `<title>` diperiksa. Pipeline
ini belum terbukti pernah terpicu di ci.dijoki.in (webhook berstatus
`unused` saat audit 2026-12-31) — lihat issue audit terkait; sampai ada
bukti pipeline hijau, pemeriksaan yang sama bisa dijalankan manual dari
isi `.woodpecker.yaml`. Image CI dipin digest dan ditinjau manual berkala (Dependabot tidak memantau `.woodpecker.yaml`); terakhir ditinjau 2026-12-31 (alpine 3.25.1).

## Lisensi

[GNU General Public License v3.0](LICENSE) (GPL-3.0), sesuai file `LICENSE`
yang sudah ada di repo ini.
