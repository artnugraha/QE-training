# Density Functional Theory dan Implementasinya dalam Quantum ESPRESSO

Modul pelatihan ini membahas cara menghitung dan menafsirkan sifat elektronik material dengan Quantum ESPRESSO (QE). Contoh silikon memperkenalkan hubungan antara parameter input, konvergensi, dan hasil perhitungan. Pembaca kemudian menggunakan graphene dan MoS₂ untuk mempelajari sifat khas material dua dimensi, mulai dari kerucut Dirac hingga pengaruh jumlah lapisan terhadap struktur pita.

**Penulis** Ahmad Ridwan Tresna Nugraha, Pusat Riset Fisika Kuantum, BRIN  
**Edisi** Desember 2026

Modul ditujukan bagi mahasiswa S1 tingkat akhir yang telah mengenal mekanika kuantum dasar dan kisi kristal. Untuk mengikuti latihan komputasi, pembaca perlu terbiasa menggunakan terminal Linux dan memahami dasar Python.

## Isi modul

| Bagian | Bab | Pokok bahasan |
| --- | --- | --- |
| I. Dasar *density functional theory* | 1 sampai 5 | Masalah banyak-elektron, teorema Hohenberg–Kohn, persamaan Kohn–Sham, fungsional pertukaran-korelasi, kristal periodik, gelombang bidang, dan pseudopotensial. |
| II. DFT dalam Quantum ESPRESSO | 6 sampai 11 | Ekosistem QE, input dan output `pw.x`, uji konvergensi, optimasi struktur, struktur pita, DOS, PDOS, dan penanganan masalah perhitungan. Silikon digunakan sebagai contoh utama. |
| III. Sifat elektronik material 2D | 12 sampai 14 | Pemilihan vakum dan grid titik *k*, fungsi kerja, kerucut Dirac dan kecepatan Fermi pada graphene, serta karakter orbital dan pengaruh interaksi antarlapis pada MoS₂. |
| IV. Adsorpsi pada material 2D | 15 sampai 17 | Pemilihan keadaan acuan dan situs adsorpsi untuk H, H₂O, dan NO₂ pada graphene dan MoS₂, termasuk MoS₂ dengan vakansi sulfur. Analisis mencakup energi adsorpsi, redistribusi muatan, dan energi bebas adsorpsi H. |

Grafik dan angka yang dibahas pada Bagian II dan III berasal dari perhitungan penulis dengan QE 7.6. Bagian IV serta pembahasan *bilayer*, *spin–orbit coupling*, dan regangan pada Bab 14 disusun sebagai latihan. Pembaca dapat mengisi lembar kerja adsorpsi dengan hasil perhitungannya sendiri.

## Membaca modul

Untuk membuat PDF, gunakan distribusi LaTeX yang menyediakan pdfLaTeX, BibTeX, bahasa Indonesia untuk Babel, serta paket yang tercantum dalam [preamble.tex](preamble.tex). Dari direktori utama repositori, jalankan perintah berikut.

```bash
latexmk -pdf main.tex
```

Buka `main.pdf` setelah kompilasi selesai. Di Overleaf, unggah seluruh isi repositori dengan susunan folder yang sama, pilih [main.tex](main.tex) sebagai dokumen utama, dan gunakan pdfLaTeX.

Untuk latihan pertama, baca [Bab 7](chapters/ch07_input.tex). Bab ini memuat input SCF silikon dan menunjukkan cara menemukan energi total, informasi titik *k*, serta status konvergensi dalam output. Lanjutkan ke [Bab 8](chapters/ch08_konvergensi.tex) untuk melihat pengaruh *cutoff* dan grid titik *k* terhadap energi dan waktu hitung.

## Contoh input

| Berkas | Perhitungan |
| --- | --- |
| [graphene_scf.in](inputs/graphene_scf.in) | SCF graphene dengan dua atom C dalam sel primitif. |
| [mos2_ml_vcrelax.in](inputs/mos2_ml_vcrelax.in) | Optimasi struktur monolayer MoS₂ dengan `vc-relax`. |
| [mos2_bulk_vcrelax.in](inputs/mos2_bulk_vcrelax.in) | Optimasi struktur *bulk* 2H-MoS₂ dengan `vc-relax`. |
| [ads_gr_clean.in](inputs/ads_gr_clean.in) | SCF *supercell* graphene bersih sebagai acuan adsorpsi. |
| [ads_mol_NO2.in](inputs/ads_mol_NO2.in) | Relaksasi molekul NO₂ bebas sebagai acuan adsorpsi. |
| [ads_gr_NO2.in](inputs/ads_gr_NO2.in) | Relaksasi NO₂ pada graphene. |
| [ads_mos2_H.in](inputs/ads_mos2_H.in) | Relaksasi H pada situs S-top di monolayer MoS₂. |

### Menjalankan SCF graphene

Siapkan `pw.x` dan file pseudopotensial C dari koleksi SSSP efficiency 1.3.0. Input menggunakan `pseudo_dir = './pseudo'` dan `outdir = './tmp'`. Dari direktori utama repositori, buat kedua folder dan tempatkan `C.pbe-n-kjpaw_psl.1.0.0.UPF` di dalam `pseudo/`.

```bash
mkdir -p pseudo tmp
```

Setelah file UPF tersedia, jalankan perhitungan dan periksa baris energi total serta penanda akhir dalam output.

```bash
pw.x -in inputs/graphene_scf.in > graphene_scf.out
grep -E '^[[:space:]]*!|JOB DONE' graphene_scf.out
```

Baris bertanda `!` memuat energi total dalam Ry. Untuk membandingkan hasil dengan struktur dan parameter kisi yang digunakan penulis, lihat [Bab 13](chapters/ch13_graphene.tex).

## Susunan berkas dan reproduksi perhitungan

Naskah terdapat di [chapters/](chapters/) dan bagian pembuka di [frontmatter/](frontmatter/). Grafik PDF ada di [figures/](figures/), sedangkan [numbers.tex](numbers.tex) menyimpan nilai numerik yang dipanggil dari naskah. Daftar pustaka tersedia di [refs.bib](refs.bib).

Lampiran memuat [konversi satuan](appendix/a_satuan.tex), [ringkasan kata kunci input](appendix/b_kata_kunci.tex), dan [alur reproduksi perhitungan](appendix/c_reproduksi.tex). Lampiran terakhir mendokumentasikan struktur proyek komputasi penulis. Folder `qe/`, `scripts/`, dan `data/` yang dirujuk di sana, termasuk file UPF, output mentah, dan skrip Python lengkap, tidak disertakan dalam repositori ini. Ketujuh file di [inputs/](inputs/) dapat digunakan langsung dengan `pw.x` setelah pseudopotensial pada bagian `ATOMIC_SPECIES` masing-masing tersedia.
