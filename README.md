# TI4006 — Tugas 2 (Kelompok): DE, PSO, dan SPSRDEMMS

Repositori untuk mata kuliah **TI 4006 Algoritma Optimisasi dan Metaheuristik**. Tugas 2 membandingkan **DE/rand/1/bin**, **PSO gbest** (bobot inersia), dan modifikasi **SPSRDEMMS** (Zamuda & Brest, 2015). Ketiganya diuji pada empat fungsi benchmark kontinu dan pada kasus kebijakan persediaan $(Q, r)$ berkendala.

## Isi Repositori

| Berkas / Folder | Keterangan |
|---|---|
| `AOM_T2_Program_Kelompok.ipynb` | Notebook utama tugas, *self-contained* dan *reproducible* |
| `AOM_T2_Hasil_Kelompok.csv` | Hasil mentah 270 run (`masalah, n, algoritma, konfigurasi, seed, hasil, waktu, layak`) |
| `AOM_T2_Hasil_Kelompok.xlsx` | Seluruh tabel: hasil utama, tuning, Friedman, ANOVA, Wilcoxon, diagnostik kendala, laporan per iterasi, solusi persediaan |
| `AOM_T2_Slide_Kelompok.tex` / `.pdf` | Slide presentasi (Beamer) |
| `outputs/ringkasan_laporan.md` | Ringkasan laporan otomatis: lingkungan, pseudocode, dan semua tabel hasil |
| `outputs/laporan_iterasi_*.csv.gz` | Log statistik dan uji Wilcoxon pada **setiap iterasi** (benchmark & persediaan) |
| `outputs/figures/` | Seluruh gambar 300 dpi: kontur, heatmap & interaksi ANOVA tuning, kurva konvergensi, p-value per iterasi, diagnostik kendala |
| `P14_Kode_Dasar_DE_PSO.ipynb` | Kode dasar DE & PSO dari materi Minggu 14 (acuan) |
| `P14_Hands-on_ACO_TSP.ipynb` | Kode dasar hands-on ACO untuk TSP (acuan) |

## Alur Notebook

1. **Tahap 1 — Fondasi**
   - Fungsi Sphere, Rosenbrock, Rastrigin, dan Ackley.
   - Tiga metode penanganan batas: proyeksi, pantul, dan acak.
   - Implementasi DE dan PSO, serta verifikasi contoh numerik slide 36 & 41.
   - **Kontur 2D** setiap fungsi uji (domain penuh dan zoom di sekitar $x^*$).
2. **Tahap 2 — Tuning (*grid search*)**
   - Dua parameter × 3 level per algoritma, $n = 10$, pada Rosenbrock dan Rastrigin, dengan 5 seed.
   - Uji Friedman.
   - **ANOVA dua arah** (respons $\log_{10}(1+f)$, beserta uji asumsi Levene dan Shapiro-Wilk).
   - Uji Wilcoxon dengan p-value.
3. **Tahap 3 — Eksperimen benchmark**: 4 fungsi × $n \in \{10, 30\}$ × 10 seed, anggaran $10.000 \cdot n$ evaluasi, ditutup uji Wilcoxon DE vs PSO (`+`/`-`/`≈`).
4. **Tahap 4 — Modifikasi SPSRDEMMS**
   - Alasan teoretis, hasil, dan uji Wilcoxon terhadap DE dan PSO.
   - **Laporan per iterasi**: statistik lintas seed dan uji Wilcoxon + p-value pada setiap iterasi (1 iterasi = 1 generasi DE = 50 evaluasi).
5. **Tahap 5 — Kasus persediaan $(Q, r)$**
   - Diagnostik empat skenario penanganan kendala.
   - Aturan kelayakan Deb + batas pantul, dengan verifikasi kelayakan `<= 1e-9`.
   - Gap terhadap nilai acuan 162.976,72 dan pembanding Hadley-Whitin.
   - Laporan per iterasi.
6. **Tahap 6 — Ekspor**: CSV, Excel, ringkasan Markdown, dan gambar.
7. **Tahap 7 — Verifikasi otomatis** kedelapan butir *Daftar Periksa Tugas 2*. Sel ini gagal dengan `AssertionError` bila ada butir yang tidak terpenuhi.

## Menjalankan Ulang

Kebutuhan: Python 3.11+ dengan `numpy`, `scipy`, `pandas`, `matplotlib`, `openpyxl`, dan `jupyter`.

```bash
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 AOM_T2_Program_Kelompok.ipynb
```

Notebook juga bisa dijalankan sel demi sel dari atas (*Run All*). Satu eksekusi penuh memakan waktu sekitar 7 menit. Seluruh luaran (CSV, XLSX, `outputs/`) dibuat ulang secara otomatis.

## Aturan yang Dipatuhi

- **Tanpa library DE/PSO siap pakai**: semua algoritma ditulis sendiri dengan NumPy. SciPy hanya dipakai untuk uji statistik (`ranksums`, `rankdata`, `friedmanchisquare`, `f_oneway`, `levene`, `shapiro`, distribusi `f`) dan fungsi distribusi normal pada model persediaan.
- **Reproducibility**: setiap run memakai `np.random.default_rng(seed)`, dengan seed `1..5` untuk tuning dan `1..10` untuk eksperimen. Nilai hasil identik bit per bit saat dijalankan ulang; yang berbeda hanya kolom waktu.
- **Pseudocode selaras dengan kode**: pseudocode DE, PSO, dan SPSRDEMMS (termasuk penanganan batas) diperiksa otomatis terhadap *source code* di Tahap 7.

## Referensi

- Talbi, E.-G. (2009). *Metaheuristics: From Design to Implementation*. Wiley.
- Zamuda, A., & Brest, J. (2015). Self-adaptive control parameters' randomization frequency and propagations in differential evolution. *Swarm and Evolutionary Computation*, 25, 72–99.
- Deb, K. (2000). An efficient constraint handling method for genetic algorithms. *Computer Methods in Applied Mechanics and Engineering*, 186(2–4), 311–338.
