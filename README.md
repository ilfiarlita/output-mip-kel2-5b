# Lampiran Output Analisis MIP, Kelompok 2 (Kelas 5B)

Repositori ini adalah lampiran laporan Progres Akhir mata kuliah Manajemen Investasi dan Portofolio. Objek analisisnya adalah saham-saham pada klaster terpilih dari indeks IDX Energy, dengan data harian 18 September 2025 sampai 18 September 2026.

**Halaman lampiran:** https://ilfiarlita.github.io/output-mip-kel2-5b/

## Isi repositori

| Berkas | Keterangan |
|---|---|
| `index.html` | Halaman web mandiri berisi tabel dan grafik hasil analisis. Dapat dibuka langsung di peramban tanpa pemasangan apa pun. |
| `README.md` | Berkas ini. Menjelaskan isi dan cara membaca lampiran. |
| `MIP_CAPM_KEL_2_5B_REVISI.xlsx` | Perhitungan CAPM: return, beta, regresi, garis pasar modal, dan status valuasi. |
| `MIP_APT_KEL_2_5B_REVISI.xlsx` | Perhitungan APT: data faktor, dua tahap regresi, dan valuasi saham. |
| `MIP_MARKOWITZ_KEL_2_5B_REVISI.xlsx` | Perhitungan portofolio Markowitz: kovarians, frontier efisien Set A dan Set B, serta ukuran kinerja. |
| `Project_MIP_ARIMA_ARCH_GARCH.ipynb` | Notebook Google Colab untuk peramalan ARIMA dan ARCH/GARCH. |
| `Project_MIP_ARIMA_ARCH_GARCH_cetak.pdf` | Cetakan output notebook dalam format PDF, untuk dibaca tanpa menjalankan notebook. |

## Susunan halaman web

Halaman `index.html` terbagi menjadi tujuh bagian yang mengikuti urutan analisis pada laporan. Bagian-bagian tersebut dapat dibuka lewat menu di bagian atas halaman.

1. **Keterangan**: ruang lingkup, sumber output, satuan, dan pernyataan penggunaan AI.
2. **Data dan parameter**: tingkat bebas risiko, return pasar, harga XLE, dan return rata-rata tiap saham.
3. **CAPM**: garis pasar modal dan status valuasi tiap saham.
4. **APT**: faktor, korelasi antarfaktor, dua tahap regresi, dan valuasi saham.
5. **Markowitz**: korelasi, frontier efisien Set A dan Set B, bobot portofolio, serta ukuran kinerja.
6. **ARIMA dan ARCH/GARCH**: pengujian data, pemilihan model, evaluasi data uji, dan ramalan lima hari.
7. **Rekap status**: gabungan status CAPM, APT, keanggotaan set, dan bobot.

## Hubungan halaman web dengan berkas lampiran

Setiap angka pada `index.html` berasal dari berkas pada tabel di atas. Bagian CAPM, APT, dan Markowitz bersumber dari tiga berkas Excel. Bagian ARIMA dan ARCH/GARCH bersumber dari notebook Colab. Tabel dan grafik pada halaman web mencantumkan nama berkas dan sheet sumbernya di bawah judul.

## Catatan pembacaan

- Return, risiko (σ), dan alfa (α) ditampilkan dalam persen per hari.
- Rp pada bagian ARIMA dan ARCH/GARCH adalah return harian portofolio Sharpe tertinggi Set A (ke-15).
- Set A berisi saham undervalued menurut CAPM, sedangkan Set B berisi saham undervalued menurut APT.
- Halaman web hanya menyajikan output. Interpretasi dan pembahasan terdapat pada laporan.

## Penggunaan AI

Claude (Anthropic) membantu menuliskan kode halaman `index.html` dan berkas README ini. AI tidak dipakai untuk menghasilkan angka pada halaman. Pernyataan penggunaan AI untuk keseluruhan laporan tercantum pada bagian akhir laporan.
