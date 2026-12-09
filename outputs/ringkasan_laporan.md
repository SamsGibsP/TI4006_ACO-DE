# Ringkasan Laporan Tugas 2 (Kelompok) TI 4006 — Optimisasi Numerik (DE, PSO, SPSRDEMMS)

Dokumen ini dihasilkan otomatis dari `AOM_T2_Program_Kelompok.ipynb`.

## 1. Spesifikasi Lingkungan & Konfigurasi Reproducibility

- **Waktu Eksekusi**: 2026-12-09 23:50:14
- **Python**: `3.13.5` | **Platform**: `Windows-11-10.0.26300-SP0`
- **Prosesor**: `Intel64 Family 6 Model 154 Stepping 3, GenuineIntel` (`20` logical cores)
- **Versi Library**: NumPy `2.3.4`, SciPy `1.18.0`, Matplotlib `3.10.0`, Pandas `2.2.3`, OpenPyXL `3.1.5`
- **Seed Tuning**: `[1, 2, 3, 4, 5]` | **Seed Eksperimen Utama & Persediaan**: `[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]`
- **Generator Acak**: `np.random.default_rng(seed)` pada setiap run independen.

## 2. Verifikasi Contoh Numerik Slide & Pilihan Desain Eksplisit

- **Mekanisme DE**: pembaruan generasi **sinkron** dari generasi $t$ ke $t+1$ (Talbi, 2009, Algoritma 3.8).
- **Penanganan batas domain**: eksperimen fungsi benchmark (Tahap 2–4) menggunakan `batas_proyeksi` (*clipping*); sedangkan eksperimen utama kasus persediaan (Tahap 5) menggunakan `batas_pantul` (*reflection*) + Aturan Kelayakan Deb berdasarkan hasil diagnostik 4 skenario.

- **Verifikasi DE (Slide 36)**: `v = [-0.75, 0.75]`, `u = [-0.75, 2.0]`, `f(u) = 4.5625 <= 5.0` (**LOLOS**).
- **Verifikasi PSO (Slide 41)**: `v_baru = [-1.75, -0.7999999999999999]`, `x_baru = [0.25, 0.20000000000000007]`, `f(x_baru) = 0.1025` (**LOLOS**).

## 3. Pseudocode Final (100% Selaras dengan Implementasi Kode)

### 3.1 DE/rand/1/bin (Sinkron, Talbi Algoritma 3.8)
```text
Input: f, n, l, u, NP, F, CR, anggaran, batas (proyeksi pada benchmark; pantul pada persediaan), seed
Inisialisasi rng <- default_rng(seed)
Langkah 0: Bangkitkan pop[0..NP-1] secara acak seragam di [l, u]; evaluasi fit[0..NP-1]; evaluasi <- NP
Selama evaluasi + NP <= anggaran:
  Untuk setiap target i = 0..NP-1 (membaca pop generasi t):
    Pilih r1, r2, r3 acak seragam berbeda satu sama lain dan != i
    Mutasi: v_i <- pop[r1] + F * (pop[r2] - pop[r3])
    Crossover binomial: pilih j_rand in {0..n-1}; untuk setiap j: u_{i,j} <- v_{i,j} jika rand_j <= CR atau j = j_rand, else pop[i,j]
    Tangani batas: u_i <- batas(u_i, l, u)
  Evaluasi f(u_i) untuk seluruh i; evaluasi <- evaluasi + NP
  Seleksi satu-lawan-satu (generasi t+1): jika f(u_i) <= fit[i] (atau aturan Deb jika berkendala), pop[i] <- u_i, fit[i] <- f(u_i)
  Catat solusi terbaik i_best pada riwayat
Keluaran: pop[i_best], fit[i_best]
```

### 3.2 Particle Swarm Optimization (gbest dengan Bobot Inersia)
```text
Input: f, n, l, u, ukuran, w, c1, c2, anggaran, batas (proyeksi pada benchmark; pantul pada persediaan), seed
Inisialisasi rng <- default_rng(seed); v_max <- 0.2 * (u - l)
Langkah 0: Bangkitkan x[0..ukuran-1] ~ U(l, u) dan v ~ 0.1 * U(-v_max, v_max); evaluasi fx; p <- x; fp <- fx; g <- p terbaik; evaluasi <- ukuran
Selama evaluasi + ukuran <= anggaran:
  Untuk setiap partikel i = 0..ukuran-1:
    Bangkitkan r1, r2 ~ U(0, 1)^n per dimensi
    v[i] <- clip(w*v[i] + c1*r1*(p[i] - x[i]) + c2*r2*(g - x[i]), -v_max, v_max)
    x[i] <- batas(x[i] + v[i], l, u)
  Evaluasi f(x[i]) untuk seluruh i; evaluasi <- evaluasi + ukuran
  Perbarui p[i] <- x[i] jika f(x[i]) < fp[i] (atau aturan Deb dengan perbandingan ketat < jika berkendala)
  Perbarui g <- p[i_g] terbaik jika lebih baik dari g saat ini
  Catat fg pada riwayat
Keluaran: g, fg
```

### 3.3 Modifikasi: SPSRDEMMS (Zamuda & Brest, 2015 — Sinkron)
```text
Input: f, n, l, u, NP_init=100, NP_best=6, p_max=4, F_l=0.1, F_u=0.9, tau_F=0.65, tau_CR=0.14, d_eps=0.5, anggaran, batas, seed
Inisialisasi rng <- default_rng(seed); NP <- NP_init; fase_idx <- 1
Langkah 0: Bangkitkan pop[0..NP-1] ~ U(l, u), F[i] ~ U(F_l, F_l+F_u), CR[i] ~ U(0, 1); evaluasi fit; xxchg <- pop[i_best]
Selama evaluasi + NP <= anggaran:
  n_main <- NP - NP_best; x_best_bp <- terbaik pada bestpop (pop[n_main..NP-1])
  Untuk i = 0..NP-1: F_trial[i] <- F_l + rand()*F_u jika rand()<tau_F else F[i]; CR_trial[i] <- rand() jika rand()<tau_CR else CR[i]
  Mutasi mainpop (0..n_main-1): rand/1 jika NP >= 100 atau rand() < 0.75, else best/1 (basis x_best_bp)
  Mutasi bestpop (n_main..NP-1): best/1 (basis x_best_bp dengan dua vektor berbeda dari bestpop)
  Crossover binomial (CR_trial, j_rand) & batas domain -> U; evaluasi f(U); evaluasi <- evaluasi + NP
  Seleksi satu-lawan-satu (atau Deb jika berkendala): pemenang memperbarui pop[i], fit[i], F[i] <- F_trial[i], CR[i] <- CR_trial[i]
  Migrasi (Algoritma 1 & adaptasi Pers. 8): jika terbaik(mainpop) lebih baik dari terbaik(bestpop) dan d < 1 - d_eps,
    dengan d = proporsi koordinat terbaik(mainpop) yang identik (|selisih| <= 1e-12) dengan xxchg,
    salin terbaik(mainpop) ke anggota terburuk bestpop dan perbarui xxchg
  Pengurangan populasi (Pers. 7): jika fase_idx < p_max dan evaluasi >= (fase_idx*anggaran)/p_max:
    NP_baru <- NP // 2; adu pop[i] vs pop[i + NP_baru] (plus sisa jika NP ganjil); NP <- NP_baru; fase_idx <- fase_idx + 1
Keluaran: pop[i_best], fit[i_best]
```

### 3.4 Aturan Kelayakan Deb (untuk Kasus Persediaan Berkendala)
```text
Kandidat A lebih baik dari B jika salah satu terpenuhi:
  1. A layak (seluruh g_k(A) <= 1e-9) dan B tidak layak;
  2. Keduanya layak dan TC(A) <= TC(B) (ketat < pada pembaruan p_i, g PSO);
  3. Keduanya tidak layak dan total pelanggaran cv(A) <= cv(B), dengan cv(x) = sum(max(0, g_k(x))).
```

## 4. Hasil Tuning Parameter & Uji Statistik Grid Search (Tahap 2: n=10, 5 seed, 100.000 evaluasi)

### Uji Friedman Omnibus pada Grid Search (9 Konfigurasi, alpha = 0.05)
| Algoritma | Cakupan | Chi2_Friedman | p-value | Signifikan (alpha=0.05) |
| --- | --- | --- | --- | --- |
| DE | Rosenbrock (5 seed) | 37.7067 | 8.5281e-06 | True |
| DE | Rastrigin (5 seed) | 36.1149 | 1.6730e-05 | True |
| DE | Gabungan Ros+Ras (10 blok) | 17.0010 | 0.0301 | True |
| PSO | Rosenbrock (5 seed) | 36.6400 | 1.3403e-05 | True |
| PSO | Rastrigin (5 seed) | 28.1669 | 4.4352e-04 | True |
| PSO | Gabungan Ros+Ras (10 blok) | 54.9458 | 4.5233e-09 | True |

### ANOVA Dua Arah pada Grid Search (respons log10(1+f), 5 seed sebagai replikasi, alpha = 0.05)
| Algoritma | Fungsi | Sumber | SS | df | MS | F | p-value | eta2_parsial | Signifikan (alpha=0.05) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DE | Rosenbrock | F | 2.315 | 2 | 1.158 | 187.2 | 9.4803e-20 | 0.9123 | True |
| DE | Rosenbrock | CR | 0.1914 | 2 | 0.09568 | 15.47 | 1.4171e-05 | 0.4622 | True |
| DE | Rosenbrock | F x CR | 1.669 | 4 | 0.4172 | 67.44 | 3.1897e-16 | 0.8823 | True |
| DE | Rosenbrock | Galat | 0.2227 | 36 | 0.006185 | NaN | NaN | NaN | False |
| DE | Rosenbrock | Total | 4.398 | 44 | NaN | NaN | NaN | NaN | False |
| DE | Rastrigin | F | 0.5807 | 2 | 0.2903 | 5.919 | 0.005989 | 0.2475 | True |
| DE | Rastrigin | CR | 4.176 | 2 | 2.088 | 42.57 | 3.2650e-10 | 0.7028 | True |
| DE | Rastrigin | F x CR | 1.161 | 4 | 0.2903 | 5.919 | 9.1098e-04 | 0.3968 | True |
| DE | Rastrigin | Galat | 1.766 | 36 | 0.04905 | NaN | NaN | NaN | False |
| DE | Rastrigin | Total | 7.684 | 44 | NaN | NaN | NaN | NaN | False |
| PSO | Rosenbrock | w | 14.53 | 2 | 7.266 | 45.74 | 1.3049e-10 | 0.7176 | True |
| PSO | Rosenbrock | c1 | 0.3078 | 2 | 0.1539 | 0.9689 | 0.3892 | 0.05108 | False |
| PSO | Rosenbrock | w x c1 | 39.11 | 4 | 9.779 | 61.55 | 1.3364e-15 | 0.8724 | True |
| PSO | Rosenbrock | Galat | 5.719 | 36 | 0.1589 | NaN | NaN | NaN | False |
| PSO | Rosenbrock | Total | 59.68 | 44 | NaN | NaN | NaN | NaN | False |
| PSO | Rastrigin | w | 1.532 | 2 | 0.766 | 16.83 | 6.9079e-06 | 0.4832 | True |
| PSO | Rastrigin | c1 | 0.5192 | 2 | 0.2596 | 5.704 | 0.007047 | 0.2406 | True |
| PSO | Rastrigin | w x c1 | 5.264 | 4 | 1.316 | 28.92 | 8.4224e-11 | 0.7626 | True |
| PSO | Rastrigin | Galat | 1.638 | 36 | 0.04551 | NaN | NaN | NaN | False |
| PSO | Rastrigin | Total | 8.954 | 44 | NaN | NaN | NaN | NaN | False |

### Uji Asumsi ANOVA (Levene, Shapiro-Wilk residual) & ANOVA Satu Arah 9 Konfigurasi
| Algoritma | Fungsi | F_satu_arah (9 konfigurasi) | p_satu_arah | Levene_W | p_Levene | Shapiro_W_residual | p_Shapiro | Varians homogen (p>=0.05) | Residual normal (p>=0.05) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DE | Rosenbrock | 84.38 | 5.4838e-21 | 2.054 | 0.06729 | 0.8867 | 3.7524e-04 | True | False |
| DE | Rastrigin | 15.08 | 2.0338e-09 | 7.41 | 8.6946e-06 | 0.7693 | 5.3499e-07 | False | False |
| PSO | Rosenbrock | 42.45 | 4.6527e-16 | 2.025 | 0.0712 | 0.9224 | 0.005101 | True | False |
| PSO | Rastrigin | 20.09 | 3.9747e-11 | 1.598 | 0.1599 | 0.9624 | 0.1501 | True | True |

### Response Surface Methodology (CCD inscribed rotatable, alpha = sqrt(2), 9 titik x 5 seed)
| Algoritma | titik | jenis | A_kode | B_kode | F | CR | w | c |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DE | 1 | faktorial | -0.707 | -0.7071 | 0.4586 | 0.3025 | NaN | NaN |
| DE | 2 | faktorial | 0.707 | -0.7071 | 0.7414 | 0.3025 | NaN | NaN |
| DE | 3 | faktorial | -0.707 | 0.7071 | 0.4586 | 0.7975 | NaN | NaN |
| DE | 4 | faktorial | 0.707 | 0.7071 | 0.7414 | 0.7975 | NaN | NaN |
| DE | 5 | aksial | -1 | 0 | 0.4 | 0.55 | NaN | NaN |
| DE | 6 | aksial | 1 | 0 | 0.8 | 0.55 | NaN | NaN |
| DE | 7 | aksial | -5.5511e-16 | -1 | 0.6 | 0.2 | NaN | NaN |
| DE | 8 | aksial | -5.5511e-16 | 1 | 0.6 | 0.9 | NaN | NaN |
| DE | 9 | pusat | -5.5511e-16 | 0 | 0.6 | 0.55 | NaN | NaN |
| PSO | 1 | faktorial | -0.7072 | -0.7072 | NaN | NaN | 0.4732 | 1.146 |
| PSO | 2 | faktorial | 0.7072 | -0.7072 | NaN | NaN | 0.8268 | 1.146 |
| PSO | 3 | faktorial | -0.7072 | 0.7072 | NaN | NaN | 0.4732 | 1.854 |
| PSO | 4 | faktorial | 0.7072 | 0.7072 | NaN | NaN | 0.8268 | 1.854 |
| PSO | 5 | aksial | -1 | 0 | NaN | NaN | 0.4 | 1.5 |
| PSO | 6 | aksial | 1 | 0 | NaN | NaN | 0.9 | 1.5 |
| PSO | 7 | aksial | 0 | -1 | NaN | NaN | 0.65 | 1 |
| PSO | 8 | aksial | 0 | 1 | NaN | NaN | 0.65 | 2 |
| PSO | 9 | pusat | 0 | 0 | NaN | NaN | 0.65 | 1.5 |

#### ANOVA Regresi Kuadratik, Lack-of-Fit, dan Titik Stasioner
| Algoritma | Fungsi | SS_regresi | df_regresi | F_regresi | p_regresi | SS_residual | df_residual | SS_lack_of_fit | df_lack_of_fit | F_lack_of_fit | p_lack_of_fit | SS_pure_error | df_pure_error | R2 | R2_adj | Titik stasioner A_kode | Titik stasioner B_kode | Jenis titik stasioner |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DE | Rosenbrock | 4.153 | 5 | 45.6 | 2.9097e-15 | 0.7105 | 39 | 0.2408 | 3 | 6.151 | 0.001737 | 0.4697 | 36 | 0.8539 | 0.8352 | 0.5545 | 0.684 | minimum |
| DE | Rastrigin | 6.001 | 5 | 11.54 | 7.0323e-07 | 4.056 | 39 | 1.806 | 3 | 9.635 | 8.3034e-05 | 2.25 | 36 | 0.5967 | 0.545 | -2.547 | 0.5169 | pelana (saddle) |
| PSO | Rosenbrock | 24.22 | 5 | 9.814 | 3.9563e-06 | 19.25 | 39 | 6.871 | 3 | 6.664 | 0.001076 | 12.37 | 36 | 0.5572 | 0.5004 | -1.267 | 3.578 | minimum |
| PSO | Rastrigin | 1.546 | 5 | 10.82 | 1.4242e-06 | 1.115 | 39 | 0.354 | 3 | 5.583 | 0.002994 | 0.7608 | 36 | 0.581 | 0.5273 | -0.9628 | -6.842 | pelana (saddle) |

#### Optimum RSM (Desirability) vs Setelan Grid Search
| Algoritma | F RSM | CR RSM | D maks | F Grid | CR Grid | Grid di dalam wilayah desain | yhat Rosenbrock RSM | yhat Rosenbrock Grid | yhat Rastrigin RSM | yhat Rastrigin Grid | w RSM | c RSM | w Grid | c Grid |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DE | 0.652 | 0.421 | 0.8922 | 0.6 | 0.5 | True | 0.006922 | 0.01259 | -0.02751 | 0.03566 | NaN | NaN | NaN | NaN |
| PSO | NaN | NaN | 0.9376 | NaN | NaN | True | 0.09861 | 0.3728 | 0.6835 | 0.8729 | 0.633 | 1.995 | 0.7298 | 1.496 |

#### Uji Konfirmasi Grid (Inisial) vs RSM-CCD (seed 11..20)
| Algoritma | Setelan | F | CR | Fungsi | terbaik | rata | median | terburuk | sd | rata log10(1+f) (observasi) | log10(1+f) prediksi RSM | waktu_rata | w | c |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DE | Grid (inisial) | 0.6 | 0.5 | Rosenbrock | 0.002842 | 0.005493 | 0.004766 | 0.01064 | 0.002385 | 0.002378 | 0.01259 | 0.1923 | NaN | NaN |
| DE | Grid (inisial) | 0.6 | 0.5 | Rastrigin | 0 | 0 | 0 | 0 | 0 | 0 | 0.03566 | 0.2164 | NaN | NaN |
| DE | RSM-CCD | 0.652 | 0.421 | Rosenbrock | 0.272 | 0.4243 | 0.3739 | 0.9545 | 0.1975 | 0.1504 | 0.006922 | 0.1841 | NaN | NaN |
| DE | RSM-CCD | 0.652 | 0.421 | Rastrigin | 0 | 0 | 0 | 0 | 0 | 0 | -0.02751 | 0.1578 | NaN | NaN |
| PSO | Grid (inisial) | NaN | NaN | Rosenbrock | 0.002045 | 302.7 | 0.03377 | 3019 | 954.3 | 0.497 | 0.3728 | 0.115 | 0.7298 | 1.496 |
| PSO | Grid (inisial) | NaN | NaN | Rastrigin | 3.98 | 8.258 | 7.462 | 14.92 | 3.351 | 0.9426 | 0.8729 | 0.1085 | 0.7298 | 1.496 |
| PSO | RSM-CCD | NaN | NaN | Rosenbrock | 1.284 | 2.597 | 2.037 | 5.705 | 1.509 | 0.5277 | 0.09861 | 0.1153 | 0.633 | 1.995 |
| PSO | RSM-CCD | NaN | NaN | Rastrigin | 0.995 | 4.875 | 3.98 | 8.955 | 2.753 | 0.7218 | 0.6835 | 0.1143 | 0.633 | 1.995 |
| Algoritma | Fungsi | Median RSM | Median Grid | Statistik (z) | p-value | Tanda (RSM vs Grid) |
| --- | --- | --- | --- | --- | --- | --- |
| DE | Rosenbrock | 0.3739 | 0.004766 | 3.78 | 1.5705e-04 | - |
| DE | Rastrigin | 0 | 0 | 0 | 1 | ≈ |
| PSO | Rosenbrock | 2.037 | 0.03377 | 1.814 | 0.06964 | ≈ |
| PSO | Rastrigin | 3.98 | 7.462 | -2.154 | 0.03121 | + |

Gambar: `rsm_desain_ccd.png`, `rsm_permukaan_respons.png`, `rsm_vs_grid_konfirmasi.png`.


### Grid Search DE (NP = 50) + Uji Wilcoxon Rank-Sum (p-value vs Setelan Terpilih)
| F | CR | Rosenbrock_rata | Rosenbrock_median | p_Ros | Sig_Ros | Rastrigin_rata | Rastrigin_median | p_Ras | Sig_Ras | rank_gabungan |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0.6 | 0.5 | 0.07718 | 0.009006 | 1 | ref | 0 | 0 | 1 | ref | 2 |
| 0.8 | 0.5 | 0.1876 | 0.1549 | 0.0758 | ≈ | 0 | 0 | 1 | ≈ | 2.5 |
| 0.4 | 0.2 | 0.2361 | 0.2898 | 0.0758 | ≈ | 0 | 0 | 1 | ≈ | 3 |
| 0.6 | 0.2 | 0.5241 | 0.3233 | 0.0472 | + | 0 | 0 | 1 | ≈ | 3.5 |
| 0.8 | 0.2 | 0.6239 | 0.5669 | 0.009023 | + | 0 | 0 | 1 | ≈ | 4 |
| 0.6 | 0.9 | 3.9559e-27 | 9.1828e-29 | 0.009023 | - | 5.641 | 1.99 | 0.009023 | + | 4.5 |
| 0.4 | 0.5 | 5.786 | 5.893 | 0.009023 | + | 0 | 0 | 1 | ≈ | 5 |
| 0.8 | 0.9 | 3.8773e-10 | 3.5579e-10 | 0.009023 | - | 14.3 | 12.14 | 0.009023 | + | 5.5 |
| 0.4 | 0.9 | 5.015 | 5.3 | 0.009023 | + | 0.995 | 0.995 | 0.1172 | ≈ | 7.5 |

**Setelan DE terpilih**: `NP=50, F=0.6, CR=0.5` (rank gabungan = 2.00; seimbang antara Rosenbrock *non-separable* dan Rastrigin *multimodal*).

### Grid Search PSO (ukuran = 30) + Uji Wilcoxon Rank-Sum (p-value vs Setelan Terpilih)
| w | c1 | Rosenbrock_rata | Rosenbrock_median | p_Ros | Sig_Ros | Rastrigin_rata | Rastrigin_median | p_Ras | Sig_Ras | rank_gabungan |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0.7298 | 1.496 | 0.8011 | 0.004209 | 1 | ref | 7.164 | 3.98 | 1 | ref | 2 |
| 0.9 | 1 | 0.8549 | 0.8334 | 0.3472 | ≈ | 2.985 | 1.99 | 0.2963 | ≈ | 2 |
| 0.7298 | 2 | 4.906 | 4.896 | 0.009023 | + | 1.1260e-07 | 2.2693e-09 | 0.009023 | - | 2.5 |
| 0.4 | 2 | 2.531 | 3.177 | 0.2506 | ≈ | 8.557 | 8.955 | 0.6015 | ≈ | 3.5 |
| 0.7298 | 1 | 6.133 | 6.299 | 0.01629 | + | 16.72 | 11.94 | 0.0758 | ≈ | 5.75 |
| 0.9 | 1.496 | 94.8 | 101.2 | 0.009023 | + | 11.8 | 12.08 | 0.2506 | ≈ | 5.75 |
| 0.4 | 1.496 | 138.6 | 110.8 | 0.009023 | + | 14.53 | 13.93 | 0.0758 | ≈ | 6.75 |
| 0.4 | 1 | 2297 | 1281 | 0.009023 | + | 14.91 | 16.95 | 0.0472 | + | 8 |
| 0.9 | 2 | 1940 | 2227 | 0.009023 | + | 24.92 | 25.16 | 0.009023 | + | 8.75 |

**Setelan PSO terpilih**: `ukuran=30, w=0.7298, c1=c2=1.49618` (rank gabungan = 2.00).

## 5. Hasil Eksperimen Benchmark & Uji Wilcoxon (Tahap 3 & 4: 10 seed, anggaran 10.000*n)

### Ringkasan Statistik Benchmark (DE, PSO, SPSRDEMMS)
| Fungsi | n | Algoritma | terbaik | rata | median | terburuk | sd | waktu_rata | seed_median |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sphere | 10 | DE | 2.8736e-71 | 4.1566e-70 | 3.4013e-70 | 1.0180e-69 | 3.6734e-70 | 0.1333 | 9 |
| Sphere | 10 | PSO | 2.9509e-161 | 4.4639e-158 | 2.9791e-159 | 4.0110e-157 | 1.2544e-157 | 0.0900 | 6 |
| Sphere | 10 | SPSRDEMMS | 2.3609e-78 | 1.3047e-72 | 5.2169e-75 | 9.2410e-72 | 3.0070e-72 | 0.6400 | 4 |
| Rosenbrock | 10 | DE | 0.0024 | 0.0714 | 0.0076 | 0.3512 | 0.1322 | 0.1543 | 5 |
| Rosenbrock | 10 | PSO | 8.0784e-04 | 0.8065 | 0.0049 | 4.0279 | 1.6879 | 0.1259 | 3 |
| Rosenbrock | 10 | SPSRDEMMS | 1.3646e-23 | 1.1821e-18 | 1.2792e-20 | 1.1252e-17 | 3.5399e-18 | 0.5683 | 9 |
| Rastrigin | 10 | DE | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.1923 | 6 |
| Rastrigin | 10 | PSO | 0.9950 | 7.0642 | 4.9748 | 15.9193 | 4.6538 | 0.1064 | 8 |
| Rastrigin | 10 | SPSRDEMMS | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.5312 | 6 |
| Ackley | 10 | DE | 4.4409e-16 | 3.6415e-15 | 3.9968e-15 | 3.9968e-15 | 1.1235e-15 | 0.1777 | 5 |
| Ackley | 10 | PSO | 3.9968e-15 | 3.9968e-15 | 3.9968e-15 | 3.9968e-15 | 0.0000 | 0.1329 | 6 |
| Ackley | 10 | SPSRDEMMS | 3.9968e-15 | 3.9968e-15 | 3.9968e-15 | 3.9968e-15 | 0.0000 | 0.5847 | 6 |
| Sphere | 30 | DE | 6.0937e-49 | 3.9644e-48 | 3.7243e-48 | 8.1998e-48 | 2.0991e-48 | 0.4748 | 7 |
| Sphere | 30 | PSO | 1.2835e-173 | 1.8695e-151 | 6.3544e-163 | 1.8695e-150 | 5.9119e-151 | 0.3685 | 7 |
| Sphere | 30 | SPSRDEMMS | 3.0890e-77 | 5.4206e-73 | 1.5082e-75 | 3.5638e-72 | 1.2078e-72 | 2.7848 | 7 |
| Rosenbrock | 30 | DE | 8.9534 | 9.4664 | 9.4783 | 9.8275 | 0.2547 | 0.5755 | 10 |
| Rosenbrock | 30 | PSO | 1.2232e-05 | 310.1243 | 0.1971 | 3018.5837 | 951.9138 | 0.4415 | 2 |
| Rosenbrock | 30 | SPSRDEMMS | 1.3193e-07 | 2.1716e-04 | 3.5756e-05 | 0.0017 | 5.1191e-04 | 4.1388 | 8 |
| Rastrigin | 30 | DE | 91.5442 | 106.6262 | 107.8653 | 118.1081 | 9.8394 | 0.5423 | 3 |
| Rastrigin | 30 | PSO | 55.7176 | 77.0096 | 77.1091 | 114.4198 | 20.8767 | 0.4169 | 9 |
| Rastrigin | 30 | SPSRDEMMS | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 2.9101 | 6 |
| Ackley | 30 | DE | 3.9968e-15 | 5.4179e-15 | 3.9968e-15 | 7.5495e-15 | 1.8346e-15 | 0.5269 | 7 |
| Ackley | 30 | PSO | 1.4655e-14 | 1.6552 | 1.5740 | 3.2843 | 0.8903 | 0.4679 | 9 |
| Ackley | 30 | SPSRDEMMS | 3.9968e-15 | 4.7073e-15 | 3.9968e-15 | 7.5495e-15 | 1.4980e-15 | 3.2885 | 8 |

### Uji Wilcoxon Rank-Sum + p-value (alpha = 0.05; `+` berarti kiri lebih baik, `-` kanan lebih baik, `≈` tidak signifikan)
| Fungsi | n | DE vs PSO (p) | DE vs PSO | SPSRDEMMS vs DE (p) | SPSRDEMMS vs DE | SPSRDEMMS vs PSO (p) | SPSRDEMMS vs PSO |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Sphere | 10 | 1.5705e-04 | - | 1.5705e-04 | + | 1.5705e-04 | - |
| Rosenbrock | 10 | 0.4963 | ≈ | 1.5705e-04 | + | 1.5705e-04 | + |
| Rastrigin | 10 | 1.5705e-04 | + | 1.0000 | ≈ | 1.5705e-04 | + |
| Ackley | 10 | 0.7055 | ≈ | 0.7055 | ≈ | 1.0000 | ≈ |
| Sphere | 30 | 1.5705e-04 | - | 1.5705e-04 | + | 1.5705e-04 | - |
| Rosenbrock | 30 | 0.0233 | - | 1.5705e-04 | + | 0.0012 | + |
| Rastrigin | 30 | 0.0041 | - | 1.5705e-04 | + | 1.5705e-04 | + |
| Ackley | 30 | 1.5705e-04 | + | 0.4497 | ≈ | 1.5705e-04 | + |

### Uji Wilcoxon per Iterasi (1 iterasi = 50 evaluasi; cuplikan [1, 10, 25, 50, 75, 100]% anggaran)
| Fungsi | n | iterasi | evaluasi | persen_anggaran | DE vs PSO (p) | DE vs PSO | SPSRDEMMS vs DE (p) | SPSRDEMMS vs DE | SPSRDEMMS vs PSO (p) | SPSRDEMMS vs PSO |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sphere | 10 | 20 | 1000 | 1 | 1.5705e-04 | - | 0.1509 | ≈ | 1.5705e-04 | - |
| Sphere | 10 | 200 | 10000 | 10 | 1.5705e-04 | - | 1.5705e-04 | - | 1.5705e-04 | - |
| Sphere | 10 | 500 | 25000 | 25 | 1.5705e-04 | - | 1.5705e-04 | - | 1.5705e-04 | - |
| Sphere | 10 | 1000 | 50000 | 50 | 1.5705e-04 | - | 3.8106e-04 | + | 1.5705e-04 | - |
| Sphere | 10 | 1500 | 75000 | 75 | 1.5705e-04 | - | 1.5705e-04 | + | 1.5705e-04 | - |
| Sphere | 10 | 2000 | 100000 | 100 | 1.5705e-04 | - | 1.5705e-04 | + | 1.5705e-04 | - |
| Rosenbrock | 10 | 20 | 1000 | 1 | 1.5705e-04 | - | 0.9397 | ≈ | 1.5705e-04 | - |
| Rosenbrock | 10 | 200 | 10000 | 10 | 1.5705e-04 | - | 0.02334 | - | 1.5705e-04 | - |
| Rosenbrock | 10 | 500 | 25000 | 25 | 0.003197 | - | 0.005159 | - | 3.8106e-04 | - |
| Rosenbrock | 10 | 1000 | 50000 | 50 | 0.02334 | - | 1.5705e-04 | + | 2.1218e-04 | + |
| Rosenbrock | 10 | 1500 | 75000 | 75 | 0.02334 | - | 1.5705e-04 | + | 1.5705e-04 | + |
| Rosenbrock | 10 | 2000 | 100000 | 100 | 0.4963 | ≈ | 1.5705e-04 | + | 1.5705e-04 | + |
| Rastrigin | 10 | 20 | 1000 | 1 | 1.5705e-04 | - | 0.01017 | - | 1.5705e-04 | - |
| Rastrigin | 10 | 200 | 10000 | 10 | 2.8512e-04 | - | 1.5705e-04 | + | 0.4497 | ≈ |
| Rastrigin | 10 | 500 | 25000 | 25 | 0.02334 | - | 1.5705e-04 | + | 2.1218e-04 | + |
| Rastrigin | 10 | 1000 | 50000 | 50 | 0.5453 | ≈ | 1.5705e-04 | + | 1.5705e-04 | + |
| Rastrigin | 10 | 1500 | 75000 | 75 | 1.5705e-04 | + | 0.008151 | + | 1.5705e-04 | + |
| Rastrigin | 10 | 2000 | 100000 | 100 | 1.5705e-04 | + | 1 | ≈ | 1.5705e-04 | + |
| Ackley | 10 | 20 | 1000 | 1 | 1.5705e-04 | - | 0.7624 | ≈ | 1.5705e-04 | - |
| Ackley | 10 | 200 | 10000 | 10 | 1.5705e-04 | - | 1.5705e-04 | - | 1.5705e-04 | - |
| Ackley | 10 | 500 | 25000 | 25 | 1.5705e-04 | - | 1.5705e-04 | - | 1.5705e-04 | - |
| Ackley | 10 | 1000 | 50000 | 50 | 0.7055 | ≈ | 1 | ≈ | 0.7055 | ≈ |
| Ackley | 10 | 1500 | 75000 | 75 | 0.4727 | ≈ | 0.7055 | ≈ | 0.7055 | ≈ |
| Ackley | 10 | 2000 | 100000 | 100 | 0.7055 | ≈ | 0.7055 | ≈ | 1 | ≈ |
| Sphere | 30 | 60 | 3000 | 1 | 1.5705e-04 | - | 0.0821 | ≈ | 1.5705e-04 | - |
| Sphere | 30 | 600 | 30000 | 10 | 1.5705e-04 | - | 0.2568 | ≈ | 1.5705e-04 | - |
| Sphere | 30 | 1500 | 75000 | 25 | 1.5705e-04 | - | 0.2265 | ≈ | 1.5705e-04 | - |
| Sphere | 30 | 3000 | 150000 | 50 | 1.5705e-04 | - | 1.5705e-04 | + | 1.5705e-04 | - |
| Sphere | 30 | 4500 | 225000 | 75 | 1.5705e-04 | - | 1.5705e-04 | + | 1.5705e-04 | - |
| Sphere | 30 | 6000 | 300000 | 100 | 1.5705e-04 | - | 1.5705e-04 | + | 1.5705e-04 | - |
| Rosenbrock | 30 | 60 | 3000 | 1 | 1.5705e-04 | - | 0.005159 | + | 1.5705e-04 | - |
| Rosenbrock | 30 | 600 | 30000 | 10 | 0.002497 | - | 0.001152 | + | 0.002497 | - |
| Rosenbrock | 30 | 1500 | 75000 | 25 | 0.1306 | ≈ | 0.01261 | - | 0.06964 | ≈ |
| Rosenbrock | 30 | 3000 | 150000 | 50 | 0.02334 | - | 0.02334 | + | 0.3643 | ≈ |
| Rosenbrock | 30 | 4500 | 225000 | 75 | 0.02334 | - | 1.5705e-04 | + | 5.0654e-04 | + |
| Rosenbrock | 30 | 6000 | 300000 | 100 | 0.02334 | - | 1.5705e-04 | + | 0.001152 | + |
| Rastrigin | 30 | 60 | 3000 | 1 | 1.5705e-04 | - | 2.8512e-04 | + | 1.5705e-04 | - |
| Rastrigin | 30 | 600 | 30000 | 10 | 1.5705e-04 | - | 1.5705e-04 | + | 1.5705e-04 | + |
| Rastrigin | 30 | 1500 | 75000 | 25 | 1.5705e-04 | - | 1.5705e-04 | + | 1.5705e-04 | + |
| Rastrigin | 30 | 3000 | 150000 | 50 | 1.5705e-04 | - | 1.5705e-04 | + | 1.5705e-04 | + |
| Rastrigin | 30 | 4500 | 225000 | 75 | 0.001152 | - | 1.5705e-04 | + | 1.5705e-04 | + |
| Rastrigin | 30 | 6000 | 300000 | 100 | 0.004072 | - | 1.5705e-04 | + | 1.5705e-04 | + |
| Ackley | 30 | 60 | 3000 | 1 | 1.5705e-04 | - | 0.001152 | + | 1.5705e-04 | - |
| Ackley | 30 | 600 | 30000 | 10 | 0.01017 | + | 0.05878 | ≈ | 0.002497 | + |
| Ackley | 30 | 1500 | 75000 | 25 | 0.002497 | + | 0.05878 | ≈ | 0.002497 | + |
| Ackley | 30 | 3000 | 150000 | 50 | 0.002497 | + | 1.5705e-04 | + | 1.5705e-04 | + |
| Ackley | 30 | 4500 | 225000 | 75 | 1.5705e-04 | + | 0.05878 | ≈ | 1.5705e-04 | + |
| Ackley | 30 | 6000 | 300000 | 100 | 1.5705e-04 | + | 0.4497 | ≈ | 1.5705e-04 | + |

### Ringkasan Wilcoxon Seluruh Iterasi (Benchmark)
| Fungsi | n | Pasangan | Iterasi diuji | Iterasi signifikan (%) | Iterasi '+' (%) | Iterasi '-' (%) | p min | p akhir | Tanda akhir | Signifikan stabil sejak evaluasi |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sphere | 10 | DE vs PSO | 1999 | 100 | 0 | 100 | 1.5705e-04 | 1.5705e-04 | - | 100 |
| Sphere | 10 | SPSRDEMMS vs DE | 1999 | 97.5 | 65.78 | 31.72 | 1.5705e-04 | 1.5705e-04 | + | 3.435e+04 |
| Sphere | 10 | SPSRDEMMS vs PSO | 1999 | 100 | 0 | 100 | 1.5705e-04 | 1.5705e-04 | - | 100 |
| Rosenbrock | 10 | DE vs PSO | 1999 | 91 | 0 | 91 | 1.5705e-04 | 0.4963 | ≈ | NaN |
| Rosenbrock | 10 | SPSRDEMMS vs DE | 1999 | 94.65 | 67.93 | 26.71 | 1.5705e-04 | 1.5705e-04 | + | 3.215e+04 |
| Rosenbrock | 10 | SPSRDEMMS vs PSO | 1999 | 94.35 | 53.73 | 40.62 | 1.5705e-04 | 1.5705e-04 | + | 4.635e+04 |
| Rastrigin | 10 | DE vs PSO | 1999 | 73.34 | 41.52 | 31.82 | 1.5705e-04 | 1.5705e-04 | + | 5.855e+04 |
| Rastrigin | 10 | SPSRDEMMS vs DE | 1999 | 74.64 | 73.49 | 1.151 | 1.5705e-04 | 1 | ≈ | NaN |
| Rastrigin | 10 | SPSRDEMMS vs PSO | 1999 | 90.6 | 83.09 | 7.504 | 1.5705e-04 | 1.5705e-04 | + | 1.7e+04 |
| Ackley | 10 | DE vs PSO | 1999 | 43.57 | 0 | 43.57 | 1.5705e-04 | 0.7055 | ≈ | NaN |
| Ackley | 10 | SPSRDEMMS vs DE | 1999 | 39.27 | 9.455 | 29.81 | 1.5705e-04 | 0.7055 | ≈ | NaN |
| Ackley | 10 | SPSRDEMMS vs PSO | 1999 | 42.07 | 0 | 42.07 | 1.5705e-04 | 1 | ≈ | NaN |
| Sphere | 30 | DE vs PSO | 5999 | 100 | 0 | 100 | 1.5705e-04 | 1.5705e-04 | - | 100 |
| Sphere | 30 | SPSRDEMMS vs DE | 5999 | 78.03 | 78.03 | 0 | 1.5705e-04 | 1.5705e-04 | + | 7.515e+04 |
| Sphere | 30 | SPSRDEMMS vs PSO | 5999 | 100 | 0 | 100 | 1.5705e-04 | 1.5705e-04 | - | 100 |
| Rosenbrock | 30 | DE vs PSO | 5999 | 80.88 | 0 | 80.88 | 1.5705e-04 | 0.02334 | - | 9.845e+04 |
| Rosenbrock | 30 | SPSRDEMMS vs DE | 5999 | 82.58 | 80.55 | 2.034 | 1.5705e-04 | 1.5705e-04 | + | 8.905e+04 |
| Rosenbrock | 30 | SPSRDEMMS vs PSO | 5999 | 57.08 | 38.27 | 18.8 | 1.5705e-04 | 0.001152 | + | 1.8525e+05 |
| Rastrigin | 30 | DE vs PSO | 5999 | 100 | 0 | 100 | 1.5705e-04 | 0.004072 | - | 100 |
| Rastrigin | 30 | SPSRDEMMS vs DE | 5999 | 99.33 | 99.33 | 0 | 1.5705e-04 | 1.5705e-04 | + | 2300 |
| Rastrigin | 30 | SPSRDEMMS vs PSO | 5999 | 97.97 | 92.33 | 5.634 | 1.5705e-04 | 1.5705e-04 | + | 2.31e+04 |
| Ackley | 30 | DE vs PSO | 5999 | 98.5 | 91.1 | 7.401 | 1.5705e-04 | 1.5705e-04 | + | 2.68e+04 |
| Ackley | 30 | SPSRDEMMS vs DE | 5999 | 47.81 | 47.81 | 0 | 1.5705e-04 | 0.4497 | ≈ | NaN |
| Ackley | 30 | SPSRDEMMS vs PSO | 5999 | 99.1 | 91.9 | 7.201 | 1.5705e-04 | 1.5705e-04 | + | 2.44e+04 |

Log lengkap setiap iterasi: `outputs/laporan_iterasi_benchmark_statistik.csv.gz` dan `outputs/laporan_iterasi_benchmark_wilcoxon.csv.gz`.


### Titik Solusi Akhir pada Kontur Fungsi Uji (n = 2, 20,000 evaluasi, 10 seed)
| Fungsi | Algoritma | Seed di x* (jarak<1e-6) | f terbaik | f median | f terburuk | Jarak maks ke x* |
| --- | --- | --- | --- | --- | --- | --- |
| Sphere | DE | 10 | 1.4062e-77 | 1.4683e-74 | 6.7411e-73 | 8.2104e-37 |
| Sphere | PSO | 10 | 4.1302e-62 | 4.9514e-59 | 1.9819e-55 | 4.4519e-28 |
| Sphere | SPSRDEMMS | 10 | 3.5002e-151 | 1.8506e-100 | 5.6600e-81 | 7.5233e-41 |
| Rosenbrock | DE | 10 | 0 | 0 | 0 | 0 |
| Rosenbrock | PSO | 10 | 9.8792e-26 | 1.0873e-22 | 3.6580e-16 | 4.2781e-08 |
| Rosenbrock | SPSRDEMMS | 10 | 0 | 0 | 0 | 0 |
| Rastrigin | DE | 10 | 0 | 0 | 0 | 3.7183e-09 |
| Rastrigin | PSO | 9 | 0 | 0 | 0.995 | 0.995 |
| Rastrigin | SPSRDEMMS | 10 | 0 | 0 | 0 | 3.5981e-09 |
| Ackley | DE | 10 | 4.4409e-16 | 4.4409e-16 | 4.4409e-16 | 3.8180e-16 |
| Ackley | PSO | 10 | 4.4409e-16 | 4.4409e-16 | 4.4409e-16 | 3.0134e-16 |
| Ackley | SPSRDEMMS | 10 | 4.4409e-16 | 4.4409e-16 | 4.4409e-16 | 3.7935e-16 |

Gambar: `outputs/figures/kontur_titik_algoritma.png` dan `outputs/figures/kontur_titik_<fungsi>.png`.


## 6. Kasus Kebijakan Persediaan (Q, r) Berkendala (Tahap 5: 10 seed, 50.000 evaluasi)

- **Hadley-Whitin per barang (tanpa kendala)**: TC = `131,993.25` ribu Rp/tahun | Gudang = `113.72 m^3` (batas `65`) | Modal = `309,912.16` (batas `190.000`) | Status: **Tidak Layak**.
- **Nilai acuan kontinu berkendala**: `TC_ACUAN = 162,976.72` ribu Rp/tahun.

### Pembanding Hadley-Whitin per Barang
| Barang | mu | sigma | Q_HW | r_HW | SS_HW | TC_Item | Gudang_m3 | Modal_RibuRp |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1.00 | 200.00 | 42.43 | 430.58 | 280.22 | 80.22 | 10854.49 | 10.22 | 25118.29 |
| 2.00 | 230.77 | 70.00 | 1007.73 | 358.90 | 128.13 | 11358.58 | 11.36 | 25279.80 |
| 3.00 | 150.00 | 31.18 | 235.73 | 209.42 | 59.42 | 18446.73 | 14.76 | 44320.91 |
| 4.00 | 319.23 | 77.78 | 606.22 | 472.56 | 153.33 | 11393.31 | 11.39 | 27386.48 |
| 5.00 | 115.38 | 20.00 | 154.37 | 152.75 | 37.36 | 20131.65 | 15.34 | 48109.34 |
| 6.00 | 355.77 | 110.00 | 1475.64 | 573.42 | 217.65 | 7619.80 | 10.16 | 17198.43 |
| 7.00 | 157.69 | 35.36 | 369.30 | 222.92 | 65.23 | 14122.10 | 13.04 | 32483.95 |
| 8.00 | 392.31 | 69.28 | 530.08 | 533.36 | 141.05 | 12583.64 | 8.05 | 30456.71 |
| 9.00 | 126.92 | 31.11 | 262.09 | 187.82 | 60.90 | 15342.22 | 12.92 | 36469.92 |
| 10.00 | 182.69 | 60.00 | 698.99 | 294.97 | 112.27 | 10140.74 | 6.49 | 23088.31 |

### Diagnostik Penanganan Kendala & Batas (4 Skenario)
| Skenario | Algoritma | Layak (%) | TC Terbaik (Layak) | TC Rata-rata (Layak) | Gap Terbaik (%) | CV Rata-rata | Waktu Rata (s) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Penalti Linier (R=1e7) + Proyeksi | DE | 100.00 | 1.6325e+05 | 1.6332e+05 | 0.17 | 0.00 | 0.30 |
| Penalti Linier (R=1e7) + Proyeksi | PSO | 100.00 | 3.7053e+05 | 1.0743e+06 | 127.35 | 0.00 | 0.32 |
| Penalti Linier (R=1e7) + Proyeksi | SPSRDEMMS | 100.00 | 1.6303e+05 | 1.6308e+05 | 0.03 | 0.00 | 0.89 |
| Penalti Kuadrat (R=1e10) + Proyeksi | DE | 80.00 | 1.6321e+05 | 1.6327e+05 | 0.14 | 2.8527e-06 | 0.23 |
| Penalti Kuadrat (R=1e10) + Proyeksi | PSO | 40.00 | 7.8061e+05 | 8.7754e+05 | 378.97 | 7.1255e-06 | 0.23 |
| Penalti Kuadrat (R=1e10) + Proyeksi | SPSRDEMMS | 70.00 | 1.6305e+05 | 1.6308e+05 | 0.04 | 3.8648e-06 | 0.60 |
| Aturan Deb + Proyeksi | DE | 100.00 | 1.6324e+05 | 1.6333e+05 | 0.16 | 0.00 | 0.26 |
| Aturan Deb + Proyeksi | PSO | 100.00 | 7.9219e+05 | 1.4013e+06 | 386.08 | 0.00 | 0.31 |
| Aturan Deb + Proyeksi | SPSRDEMMS | 100.00 | 1.6306e+05 | 1.6312e+05 | 0.05 | 0.00 | 0.83 |
| Aturan Deb + Pantul | DE | 100.00 | 1.6322e+05 | 1.6332e+05 | 0.15 | 0.00 | 0.32 |
| Aturan Deb + Pantul | PSO | 100.00 | 1.6302e+05 | 1.6315e+05 | 0.03 | 0.00 | 0.35 |
| Aturan Deb + Pantul | SPSRDEMMS | 100.00 | 1.6304e+05 | 1.6311e+05 | 0.04 | 0.00 | 0.81 |

**Temuan Kunci Diagnostik**:
1. **Penalti Kuadrat ($R=10^{10}$)** menurunkan kelayakan karena pada pelanggaran kecil $\epsilon \ll 1$, nilai $\epsilon^2 \ll \epsilon$ sehingga penalti $R\epsilon^2$ lebih kecil daripada penghematan biaya TC.
2. **Efek *Boundary Trapping* PSO pada `batas_proyeksi`**: karena ~99% ruang inisialisasi awal $[L_{\text{INV}}, U_{\text{INV}}]$ tidak layak, partikel PSO terdorong keras ke arah bawah dan menempel pada dinding $Q_i = k_i$ (menyebabkan $A_i D_i / Q_i$ melonjak dan konvergensi prematur).
3. **`Aturan Kelayakan Deb + batas_pantul`** memantulkan komponen yang menabrak batas kembali ke interior domain dan memprioritaskan penurunan pelanggaran kendala secara bersih, menghasilkan 100% kelayakan dan gap < 0,2% untuk seluruh algoritma.


### Statistik Utama Kasus Persediaan (Aturan Kelayakan Deb + batas_pantul)
| Algoritma | Layak (%) | TC Terbaik | Gap Terbaik (%) | TC Rata-rata | Gap Rata-rata (%) | TC Median | TC Terburuk | SD | Waktu Rata (s) | Seed Median |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DE | 100.00 | 1.6322e+05 | 0.15 | 1.6332e+05 | 0.21 | 1.6333e+05 | 1.6340e+05 | 51.98 | 0.25 | 8 |
| PSO | 100.00 | 1.6302e+05 | 0.03 | 1.6315e+05 | 0.11 | 1.6312e+05 | 1.6343e+05 | 137.67 | 0.39 | 8 |
| SPSRDEMMS | 100.00 | 1.6304e+05 | 0.04 | 1.6311e+05 | 0.08 | 1.6310e+05 | 1.6326e+05 | 64.73 | 0.75 | 8 |

### Uji Wilcoxon Kasus Persediaan
| Pasangan | Median A | Median B | Statistik (z) | p-value | Tanda |
| --- | --- | --- | --- | --- | --- |
| DE vs PSO | 1.6333e+05 | 1.6312e+05 | 2.7969 | 0.0052 | - |
| SPSRDEMMS vs DE | 1.6310e+05 | 1.6333e+05 | -3.7041 | 2.1218e-04 | + |
| SPSRDEMMS vs PSO | 1.6310e+05 | 1.6312e+05 | 0.0000 | 1.0000 | ≈ |

### Laporan per Iterasi Kasus Persediaan (cuplikan [1, 10, 25, 50, 75, 100]% anggaran)
| Masalah | n | Algoritma | iterasi | evaluasi | persen_anggaran | n_layak | terbaik | rata | median | terburuk | sd | gap_rata_persen | gap_terbaik_persen |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Persediaan (Q,r) | 20 | DE | 10 | 500 | 1.00 | 0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| Persediaan (Q,r) | 20 | DE | 100 | 5000 | 10.00 | 10 | 1.7725e+05 | 1.8125e+05 | 1.8148e+05 | 1.8616e+05 | 3214.36 | 11.21 | 8.76 |
| Persediaan (Q,r) | 20 | DE | 250 | 12500 | 25.00 | 10 | 1.6621e+05 | 1.6708e+05 | 1.6716e+05 | 1.6834e+05 | 596.52 | 2.52 | 1.99 |
| Persediaan (Q,r) | 20 | DE | 500 | 25000 | 50.00 | 10 | 1.6379e+05 | 1.6405e+05 | 1.6406e+05 | 1.6433e+05 | 195.39 | 0.66 | 0.50 |
| Persediaan (Q,r) | 20 | DE | 750 | 37500 | 75.00 | 10 | 1.6344e+05 | 1.6352e+05 | 1.6352e+05 | 1.6366e+05 | 80.00 | 0.34 | 0.28 |
| Persediaan (Q,r) | 20 | DE | 1000 | 50000 | 100.00 | 10 | 1.6322e+05 | 1.6332e+05 | 1.6333e+05 | 1.6340e+05 | 51.98 | 0.21 | 0.15 |
| Persediaan (Q,r) | 20 | PSO | 10 | 500 | 1.00 | 8 | 2.4136e+05 | 3.0488e+05 | 3.1843e+05 | 3.7016e+05 | 49320.33 | 87.07 | 48.10 |
| Persediaan (Q,r) | 20 | PSO | 100 | 5000 | 10.00 | 10 | 1.6390e+05 | 1.7212e+05 | 1.6447e+05 | 2.3103e+05 | 20874.09 | 5.61 | 0.57 |
| Persediaan (Q,r) | 20 | PSO | 250 | 12500 | 25.00 | 10 | 1.6310e+05 | 1.6404e+05 | 1.6325e+05 | 1.7105e+05 | 2468.66 | 0.65 | 0.07 |
| Persediaan (Q,r) | 20 | PSO | 500 | 25000 | 50.00 | 10 | 1.6303e+05 | 1.6318e+05 | 1.6316e+05 | 1.6343e+05 | 136.86 | 0.13 | 0.03 |
| Persediaan (Q,r) | 20 | PSO | 750 | 37500 | 75.00 | 10 | 1.6302e+05 | 1.6316e+05 | 1.6313e+05 | 1.6343e+05 | 140.24 | 0.11 | 0.03 |
| Persediaan (Q,r) | 20 | PSO | 1000 | 50000 | 100.00 | 10 | 1.6302e+05 | 1.6315e+05 | 1.6312e+05 | 1.6343e+05 | 137.67 | 0.11 | 0.03 |
| Persediaan (Q,r) | 20 | SPSRDEMMS | 10 | 500 | 1.00 | 0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| Persediaan (Q,r) | 20 | SPSRDEMMS | 100 | 5000 | 10.00 | 10 | 1.7844e+05 | 1.9162e+05 | 1.9292e+05 | 2.0406e+05 | 8884.21 | 17.58 | 9.49 |
| Persediaan (Q,r) | 20 | SPSRDEMMS | 250 | 12500 | 25.00 | 10 | 1.6643e+05 | 1.6820e+05 | 1.6819e+05 | 1.7029e+05 | 1550.47 | 3.20 | 2.12 |
| Persediaan (Q,r) | 20 | SPSRDEMMS | 500 | 25000 | 50.00 | 10 | 1.6309e+05 | 1.6316e+05 | 1.6312e+05 | 1.6331e+05 | 83.24 | 0.11 | 0.07 |
| Persediaan (Q,r) | 20 | SPSRDEMMS | 750 | 37500 | 75.00 | 10 | 1.6304e+05 | 1.6312e+05 | 1.6310e+05 | 1.6326e+05 | 67.73 | 0.09 | 0.04 |
| Persediaan (Q,r) | 20 | SPSRDEMMS | 1000 | 50000 | 100.00 | 10 | 1.6304e+05 | 1.6311e+05 | 1.6310e+05 | 1.6326e+05 | 64.73 | 0.08 | 0.04 |

### Uji Wilcoxon per Iterasi Kasus Persediaan
| Masalah | iterasi | evaluasi | persen_anggaran | DE vs PSO (p) | DE vs PSO | SPSRDEMMS vs DE (p) | SPSRDEMMS vs DE | SPSRDEMMS vs PSO (p) | SPSRDEMMS vs PSO |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Persediaan (Q,r) | 10 | 500 | 1 | 0.002497 | - | 1 | ≈ | 0.002497 | - |
| Persediaan (Q,r) | 100 | 5000 | 10 | 0.002497 | - | 0.006502 | - | 0.002497 | - |
| Persediaan (Q,r) | 250 | 12500 | 25 | 0.002497 | - | 0.1509 | ≈ | 0.002497 | - |
| Persediaan (Q,r) | 500 | 25000 | 50 | 1.5705e-04 | - | 1.5705e-04 | + | 0.9397 | ≈ |
| Persediaan (Q,r) | 750 | 37500 | 75 | 1.5705e-04 | - | 1.5705e-04 | + | 0.9397 | ≈ |
| Persediaan (Q,r) | 1000 | 50000 | 100 | 0.005159 | - | 2.1218e-04 | + | 1 | ≈ |
| Masalah | n | Pasangan | Iterasi diuji | Iterasi signifikan (%) | Iterasi '+' (%) | Iterasi '-' (%) | p min | p akhir | Tanda akhir | Signifikan stabil sejak evaluasi |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Persediaan (Q,r) | 20 | DE vs PSO | 999 | 98.2 | 0 | 98.2 | 1.5705e-04 | 0.005159 | - | 1800 |
| Persediaan (Q,r) | 20 | SPSRDEMMS vs DE | 999 | 95.7 | 73.77 | 21.92 | 1.5705e-04 | 2.1218e-04 | + | 1.32e+04 |
| Persediaan (Q,r) | 20 | SPSRDEMMS vs PSO | 999 | 37.64 | 0 | 37.64 | 6.6973e-04 | 1 | ≈ | NaN |

Log lengkap setiap iterasi: `outputs/laporan_iterasi_persediaan_statistik.csv.gz` dan `outputs/laporan_iterasi_persediaan_wilcoxon.csv.gz`.


### Solusi Layak Terbaik 10 Barang (PSO, seed = 2)
| Barang | k_kemasan | mu | Q_opt | r_opt | SS_opt | TC_Item | Gudang_m3 | Modal_RibuRp |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1.00 | 10.00 | 200.00 | 220.00 | 268.00 | 68.00 | 13444.53 | 5.76 | 15130.00 |
| 2.00 | 20.00 | 230.77 | 500.00 | 339.00 | 108.23 | 14289.35 | 6.08 | 14329.23 |
| 3.00 | 5.00 | 150.00 | 125.00 | 199.00 | 49.00 | 22670.31 | 8.70 | 27875.00 |
| 4.00 | 10.00 | 319.23 | 310.00 | 450.00 | 130.77 | 14112.58 | 6.61 | 17146.15 |
| 5.00 | 5.00 | 115.38 | 80.00 | 147.00 | 31.62 | 24773.66 | 8.93 | 30078.46 |
| 6.00 | 50.00 | 355.77 | 750.00 | 541.00 | 185.23 | 9461.69 | 5.61 | 10084.15 |
| 7.00 | 10.00 | 157.69 | 190.00 | 212.00 | 54.31 | 17494.58 | 7.33 | 19410.00 |
| 8.00 | 20.00 | 392.31 | 280.00 | 512.00 | 119.69 | 15382.39 | 4.80 | 19476.92 |
| 9.00 | 5.00 | 126.92 | 135.00 | 178.00 | 51.08 | 19034.06 | 7.44 | 22529.62 |
| 10.00 | 25.00 | 182.69 | 375.00 | 274.00 | 91.31 | 12356.48 | 3.73 | 13940.38 |

**Total Solusi Terbaik**: TC = `163,019.63` ribu Rp/tahun | Gap = `0.0263%` | Gudang = `64.9935 m^3 <= 65 m^3` | Modal = `189,999.92 <= 190.000` | Layak = `True`.

## 7. Daftar Berkas Gambar (300 dpi) di `outputs/figures/`

- `outputs/figures/anova_interaksi_tuning.png`
- `outputs/figures/kontur_ackley.png`
- `outputs/figures/kontur_fungsi_benchmark.png`
- `outputs/figures/kontur_rastrigin.png`
- `outputs/figures/kontur_rosenbrock.png`
- `outputs/figures/kontur_sphere.png`
- `outputs/figures/kontur_titik_ackley.png`
- `outputs/figures/kontur_titik_algoritma.png`
- `outputs/figures/kontur_titik_rastrigin.png`
- `outputs/figures/kontur_titik_rosenbrock.png`
- `outputs/figures/kontur_titik_sphere.png`
- `outputs/figures/konvergensi_ackley_n10.png`
- `outputs/figures/konvergensi_ackley_n30.png`
- `outputs/figures/konvergensi_benchmark_n10.png`
- `outputs/figures/konvergensi_benchmark_n30.png`
- `outputs/figures/konvergensi_persediaan.png`
- `outputs/figures/konvergensi_rastrigin_n10.png`
- `outputs/figures/konvergensi_rastrigin_n30.png`
- `outputs/figures/konvergensi_rosenbrock_n10.png`
- `outputs/figures/konvergensi_rosenbrock_n30.png`
- `outputs/figures/konvergensi_sphere_n10.png`
- `outputs/figures/konvergensi_sphere_n30.png`
- `outputs/figures/perbandingan_kendala_persediaan.png`
- `outputs/figures/pvalue_iterasi_benchmark_n10.png`
- `outputs/figures/pvalue_iterasi_benchmark_n30.png`
- `outputs/figures/pvalue_iterasi_persediaan.png`
- `outputs/figures/rsm_desain_ccd.png`
- `outputs/figures/rsm_permukaan_respons.png`
- `outputs/figures/rsm_vs_grid_konfirmasi.png`
- `outputs/figures/tuning_heatmap.png`
