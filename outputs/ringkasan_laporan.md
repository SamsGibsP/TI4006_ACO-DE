# Ringkasan Laporan Tugas 2 (Kelompok) TI 4006 — Optimisasi Numerik (DE, PSO, SPSRDEMMS)

Dokumen ini dihasilkan otomatis dari `AOM_T2_Program_Kelompok.ipynb`.

## 1. Spesifikasi Lingkungan & Konfigurasi Reproducibility

- **Waktu Eksekusi**: 2026-12-09 22:48:41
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
  Migrasi (Algoritma 1 & Pers. 8): jika terbaik(mainpop) lebih baik dari terbaik(bestpop) dan |d - 1| > d_eps,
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
| Sphere | 10 | DE | 2.8736e-71 | 4.1566e-70 | 3.4013e-70 | 1.0180e-69 | 3.6734e-70 | 0.1742 | 9 |
| Sphere | 10 | PSO | 2.9509e-161 | 4.4639e-158 | 2.9791e-159 | 4.0110e-157 | 1.2544e-157 | 0.1089 | 6 |
| Sphere | 10 | SPSRDEMMS | 2.3609e-78 | 1.3047e-72 | 5.2169e-75 | 9.2410e-72 | 3.0070e-72 | 1.1067 | 4 |
| Rosenbrock | 10 | DE | 0.0024 | 0.0714 | 0.0076 | 0.3512 | 0.1322 | 0.1970 | 5 |
| Rosenbrock | 10 | PSO | 8.0784e-04 | 0.8065 | 0.0049 | 4.0279 | 1.6879 | 0.1373 | 3 |
| Rosenbrock | 10 | SPSRDEMMS | 1.3646e-23 | 1.1821e-18 | 1.2792e-20 | 1.1252e-17 | 3.5399e-18 | 0.6930 | 9 |
| Rastrigin | 10 | DE | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.1874 | 6 |
| Rastrigin | 10 | PSO | 0.9950 | 7.0642 | 4.9748 | 15.9193 | 4.6538 | 0.1212 | 8 |
| Rastrigin | 10 | SPSRDEMMS | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.6187 | 6 |
| Ackley | 10 | DE | 4.4409e-16 | 3.6415e-15 | 3.9968e-15 | 3.9968e-15 | 1.1235e-15 | 0.1915 | 5 |
| Ackley | 10 | PSO | 3.9968e-15 | 3.9968e-15 | 3.9968e-15 | 3.9968e-15 | 0.0000 | 0.1472 | 6 |
| Ackley | 10 | SPSRDEMMS | 3.9968e-15 | 3.9968e-15 | 3.9968e-15 | 3.9968e-15 | 0.0000 | 0.6550 | 6 |
| Sphere | 30 | DE | 6.0937e-49 | 3.9644e-48 | 3.7243e-48 | 8.1998e-48 | 2.0991e-48 | 0.5049 | 7 |
| Sphere | 30 | PSO | 1.2835e-173 | 1.8695e-151 | 6.3544e-163 | 1.8695e-150 | 5.9119e-151 | 0.3968 | 7 |
| Sphere | 30 | SPSRDEMMS | 3.0890e-77 | 5.4206e-73 | 1.5082e-75 | 3.5638e-72 | 1.2078e-72 | 2.0583 | 7 |
| Rosenbrock | 30 | DE | 8.9534 | 9.4664 | 9.4783 | 9.8275 | 0.2547 | 0.5678 | 10 |
| Rosenbrock | 30 | PSO | 1.2232e-05 | 310.1243 | 0.1971 | 3018.5837 | 951.9138 | 0.5061 | 2 |
| Rosenbrock | 30 | SPSRDEMMS | 1.3193e-07 | 2.1716e-04 | 3.5756e-05 | 0.0017 | 5.1191e-04 | 2.2487 | 8 |
| Rastrigin | 30 | DE | 91.5442 | 106.6262 | 107.8653 | 118.1081 | 9.8394 | 0.6668 | 3 |
| Rastrigin | 30 | PSO | 55.7176 | 77.0096 | 77.1091 | 114.4198 | 20.8767 | 0.4673 | 9 |
| Rastrigin | 30 | SPSRDEMMS | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 1.8464 | 6 |
| Ackley | 30 | DE | 3.9968e-15 | 5.4179e-15 | 3.9968e-15 | 7.5495e-15 | 1.8346e-15 | 0.6388 | 7 |
| Ackley | 30 | PSO | 1.4655e-14 | 1.6552 | 1.5740 | 3.2843 | 0.8903 | 1.0285 | 9 |
| Ackley | 30 | SPSRDEMMS | 3.9968e-15 | 4.7073e-15 | 3.9968e-15 | 7.5495e-15 | 1.4980e-15 | 2.0318 | 8 |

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
| Penalti Linier (R=1e7) + Proyeksi | DE | 100.00 | 1.6325e+05 | 1.6332e+05 | 0.17 | 0.00 | 0.31 |
| Penalti Linier (R=1e7) + Proyeksi | PSO | 100.00 | 3.7053e+05 | 1.0743e+06 | 127.35 | 0.00 | 0.25 |
| Penalti Linier (R=1e7) + Proyeksi | SPSRDEMMS | 100.00 | 1.6303e+05 | 1.6308e+05 | 0.03 | 0.00 | 0.42 |
| Penalti Kuadrat (R=1e10) + Proyeksi | DE | 80.00 | 1.6321e+05 | 1.6327e+05 | 0.14 | 2.8527e-06 | 0.15 |
| Penalti Kuadrat (R=1e10) + Proyeksi | PSO | 40.00 | 7.8061e+05 | 8.7754e+05 | 378.97 | 7.1255e-06 | 0.16 |
| Penalti Kuadrat (R=1e10) + Proyeksi | SPSRDEMMS | 70.00 | 1.6305e+05 | 1.6308e+05 | 0.04 | 3.8648e-06 | 0.40 |
| Aturan Deb + Proyeksi | DE | 100.00 | 1.6324e+05 | 1.6333e+05 | 0.16 | 0.00 | 0.20 |
| Aturan Deb + Proyeksi | PSO | 100.00 | 7.9219e+05 | 1.4013e+06 | 386.08 | 0.00 | 0.24 |
| Aturan Deb + Proyeksi | SPSRDEMMS | 100.00 | 1.6306e+05 | 1.6312e+05 | 0.05 | 0.00 | 0.49 |
| Aturan Deb + Pantul | DE | 100.00 | 1.6322e+05 | 1.6332e+05 | 0.15 | 0.00 | 0.21 |
| Aturan Deb + Pantul | PSO | 100.00 | 1.6302e+05 | 1.6315e+05 | 0.03 | 0.00 | 0.26 |
| Aturan Deb + Pantul | SPSRDEMMS | 100.00 | 1.6304e+05 | 1.6311e+05 | 0.04 | 0.00 | 0.54 |

**Temuan Kunci Diagnostik**:
1. **Penalti Kuadrat ($R=10^{10}$)** menurunkan kelayakan karena pada pelanggaran kecil $\epsilon \ll 1$, nilai $\epsilon^2 \ll \epsilon$ sehingga penalti $R\epsilon^2$ lebih kecil daripada penghematan biaya TC.
2. **Efek *Boundary Trapping* PSO pada `batas_proyeksi`**: karena ~99% ruang inisialisasi awal $[L_{\text{INV}}, U_{\text{INV}}]$ tidak layak, partikel PSO terdorong keras ke arah bawah dan menempel pada dinding $Q_i = k_i$ (menyebabkan $A_i D_i / Q_i$ melonjak dan konvergensi prematur).
3. **`Aturan Kelayakan Deb + batas_pantul`** memantulkan komponen yang menabrak batas kembali ke interior domain dan memprioritaskan penurunan pelanggaran kendala secara bersih, menghasilkan 100% kelayakan dan gap < 0,2% untuk seluruh algoritma.


### Statistik Utama Kasus Persediaan (Aturan Kelayakan Deb + batas_pantul)
| Algoritma | Layak (%) | TC Terbaik | Gap Terbaik (%) | TC Rata-rata | Gap Rata-rata (%) | TC Median | TC Terburuk | SD | Waktu Rata (s) | Seed Median |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DE | 100.00 | 1.6322e+05 | 0.15 | 1.6332e+05 | 0.21 | 1.6333e+05 | 1.6340e+05 | 51.98 | 0.21 | 8 |
| PSO | 100.00 | 1.6302e+05 | 0.03 | 1.6315e+05 | 0.11 | 1.6312e+05 | 1.6343e+05 | 137.67 | 0.27 | 8 |
| SPSRDEMMS | 100.00 | 1.6304e+05 | 0.04 | 1.6311e+05 | 0.08 | 1.6310e+05 | 1.6326e+05 | 64.73 | 0.59 | 8 |

### Uji Wilcoxon Kasus Persediaan
| Pasangan | Median A | Median B | Statistik (z) | p-value | Tanda |
| --- | --- | --- | --- | --- | --- |
| DE vs PSO | 1.6333e+05 | 1.6312e+05 | 2.7969 | 0.0052 | - |
| SPSRDEMMS vs DE | 1.6310e+05 | 1.6333e+05 | -3.7041 | 2.1218e-04 | + |
| SPSRDEMMS vs PSO | 1.6310e+05 | 1.6312e+05 | 0.0000 | 1.0000 | ≈ |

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
- `outputs/figures/tuning_heatmap.png`
