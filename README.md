# Templat LaTeX Laporan Tugas Akhir – Bentuk 1: Penelitian Konvensional
Prodi Teknik Informatika, Fakultas Teknologi Industri, Institut Teknologi Sumatera

## Cara pakai di Overleaf
1. Dapatkan templat lewat **Code → Download ZIP**, lalu di Overleaf pilih
   **New Project → Upload Project** dan unggah ZIP tersebut; atau clone
   repositori dengan `git clone https://github.com/gusti06/LaTeX_Templat_Laporan_TA_Bentuk1_Penelitian_Konvensional.git`.
2. Menu → Settings → Compiler: **pdfLaTeX**, Main document: **main.tex**.
3. Isi data diri di bagian "DATA TUGAS AKHIR" pada `main.tex`
   (judul, nama, NIM, pembimbing, penguji, koorprodi, tanggal, tahun).
4. Tulis isi tiap bab di folder `bab/`, referensi di `daftar-pustaka.bib`
   (ekspor BibTeX dari Mendeley/Zotero), sitasi dengan `\cite{kunci}`.

## Compile lokal
Pasang distribusi TeX Live yang mencakup paket templat ini, lalu jalankan dari
folder proyek:

```sh
latexmk -pdf main.tex
```

## Pemecahan masalah
- **Daftar pustaka kosong:** hanya pustaka yang disitasi dengan `\cite{kunci}`
  yang dimasukkan; tanpa perintah `\cite` sama sekali, daftar pustaka kosong.
- **Sitasi tampil sebagai `[?]`:** pastikan kunci pada `\cite{kunci}` cocok
  dengan entri di `daftar-pustaka.bib`, lalu jalankan ulang kompilasi.
- **Rujukan tampil sebagai `??`:** pastikan label `\label` dan rujukan
  `\ref` cocok, lalu jalankan ulang kompilasi.
- **Overleaf tidak mengompilasi dokumen yang benar:** atur **Main document**
  ke `main.tex` di Menu → Settings.
- Jika masalah tetap ada di Overleaf, pilih **Recompile from scratch** dan
  periksa error pertama di log untuk menemukan penyebab awalnya.

## Sakelar di main.tex
| Perintah | Fungsi |
|---|---|
| `\sidangakhirtrue` / `\sidangakhirfalse` | Sidang akhir (Bab I–V + Pernyataan AI) / Seminar proposal (Bab I–III) |
| `\petunjuktrue` / `\petunjukfalse` | Tampilkan / sembunyikan semua teks "Petunjuk:" |
| `\tampilpanduantrue` / `\tampilpanduanfalse` | Tampilkan / hapus halaman Petunjuk Pengisian & Peta Kewajiban |

## Struktur
- `itera-ta.sty` – format: kertas UNESCO 15,5×23 cm, Times 11 pt, spasi 1,5,
  margin cermin (atas 2, jilid 2,5, bawah 2, luar 2 cm), judul tabel di atas,
  judul gambar di bawah, IEEE.
- `halaman/` – sampul, pengesahan, orisinalitas, pernyataan AI, kata pengantar,
  abstract, abstrak, daftar singkatan.
- `bab/` – Bab I–V.
- `lampiran/lampiran.tex` – Daftar Lampiran + Lampiran 1–9.
  Simpan PDF (form bimbingan, Turnitin, dll.) di folder `lampiran/` dengan nama
  yang dirujuk di `\tempeldokumen{...}`; otomatis tersisip bila berkasnya ada.
- `gambar/` – logo ITERA; simpan gambar/diagram di sini.
  Pas foto: simpan `gambar/pasfoto.jpg` lalu isi `\newcommand{\pasfoto}{gambar/pasfoto.jpg}`.

## Makro bantu
- `\isian{...}` teks abu-abu dalam kurung siku (ganti dengan isi Anda).
- `\petunjuk{...}` petunjuk miring abu-abu.
- `\kotak` / `\kotakcentang` kotak centang pada Pernyataan AI & Daftar Lampiran.
