# Lampiran Output Analisis MIP, Kelompok 2 (Kelas 5B)

Repositori ini adalah lampiran laporan Progres Akhir mata kuliah Manajemen Investasi dan Portofolio. Objek analisisnya adalah saham-saham pada klaster terpilih dari indeks IDX Energy, dengan data harian 18 September 2025 sampai 18 September 2026.

**Halaman lampiran:** https://ilfiarlita.github.io/output-mip-kel2-5b/

## Isi repositori

| Berkas | Keterangan |
|---|---|
| `index.html` | Satu halaman web mandiri yang memuat tabel dan grafik hasil analisis. Dapat dibuka langsung di peramban tanpa pemasangan apa pun. |
| `README.md` | Berkas ini. Menjelaskan isi dan cara membaca lampiran. |

## Susunan halaman

Halaman `index.html` terbagi menjadi tujuh bagian yang mengikuti urutan analisis pada laporan. Bagian-bagian tersebut dapat dibuka lewat menu di bagian atas halaman.

1. **Keterangan**: ruang lingkup, sumber output, satuan, dan pernyataan penggunaan AI.
2. **Data dan parameter**: tingkat bebas risiko, return pasar, harga XLE, dan return rata-rata tiap saham.
3. **CAPM**: garis pasar modal dan status valuasi tiap saham.
4. **APT**: faktor, korelasi antarfaktor, dua tahap regresi, dan valuasi saham.
5. **Markowitz**: korelasi, frontier efisien Set A dan Set B, bobot portofolio, serta ukuran kinerja.
6. **ARIMA dan ARCH/GARCH**: pengujian data, pemilihan model, evaluasi data uji, dan ramalan lima hari.
7. **Rekap status**: gabungan status CAPM, APT, keanggotaan set, dan bobot.

## Sumber output

Seluruh angka pada halaman berasal dari berkas kerja kelompok, yaitu tiga berkas Excel (CAPM, APT, Markowitz) dan satu notebook Google Colab (ARIMA dan ARCH/GARCH). Berkas tersebut tidak diunggah ke repositori ini. Tautan notebook: *(isi dengan tautan Colab kelompok)*.

## Catatan pembacaan

- Return, risiko (σ), dan alfa (α) ditampilkan dalam persen per hari.
- Rp pada bagian ARIMA dan ARCH/GARCH adalah return harian portofolio Sharpe tertinggi Set A (ke-15).
- Set A berisi saham undervalued menurut CAPM, sedangkan Set B berisi saham undervalued menurut APT.
- Halaman ini hanya menyajikan output. Interpretasi dan pembahasan terdapat pada laporan.

## Penggunaan AI

Claude (Anthropic) membantu menuliskan kode halaman `index.html` dan berkas README ini. AI tidak dipakai untuk menghasilkan angka pada halaman. Pernyataan penggunaan AI untuk keseluruhan laporan tercantum pada bagian akhir laporan.
