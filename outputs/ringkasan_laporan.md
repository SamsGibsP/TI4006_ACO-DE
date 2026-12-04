

# Ringkasan Laporan Tugas 2 (Kelompok) TI 4006 — Optimisasi Numerik (DE, PSO, jDE)

Dokumen ini dihasilkan otomatis dari `AOM_T2_Program_Kelompok.ipynb`.

## 1. Spesifikasi Lingkungan & Konfigurasi Reproducibility

- **Waktu Eksekusi**: 2026-12-04 22:42:40
- **Python**: `3.13.5` | **Platform**: `Windows-11-10.0.26200-SP0`
- **Prosesor**: `Intel64 Family 6 Model 154 Stepping 3, GenuineIntel` (`20` logical cores)
- **Versi Library**: NumPy `2.5.2`, SciPy `1.18.1`, Matplotlib `3.11.1`, Pandas `2.3.3`, OpenPyXL `3.1.5`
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

### 3.3 Modifikasi: jDE (Self-Adaptive DE, Sinkron)
```text
Sama seperti DE/rand/1/bin sinkron, ditambah vektor F_vec <- 0.5 dan CR_vec <- 0.9 per individu:
Pada setiap generasi, untuk setiap individu i:
  F_trial[i]  <- F_l + rand()*F_u jika rand() < tau1, else F_vec[i]   (F_l=0.1, F_u=0.9, tau1=0.1)
  CR_trial[i] <- rand()             jika rand() < tau2, else CR_vec[i]  (tau2=0.1)
  Gunakan F_trial[i] pada mutasi dan CR_trial[i] pada crossover binomial
  Jika u_i menang seleksi satu-lawan-satu: perbarui pop[i], fit[i], F_vec[i] <- F_trial[i], CR_vec[i] <- CR_trial[i]
```

### 3.4 Aturan Kelayakan Deb (untuk Kasus Persediaan Berkendala)
```text
Kandidat A lebih baik dari B jika salah satu terpenuhi:
  1. A layak (seluruh g_k(A) <= 1e-9) dan B tidak layak;
  2. Keduanya layak dan TC(A) <= TC(B) (ketat < pada pembaruan p_i, g PSO);
  3. Keduanya tidak layak dan total pelanggaran cv(A) <= cv(B), dengan cv(x) = sum(max(0, g_k(x))).
```

## 4. Hasil Tuning Parameter (Tahap 2: n=10, 5 seed, 100.000 evaluasi)

### Grid Search DE (NP = 50)
| F | CR | Rosenbrock_rata | Rosenbrock_median | Rastrigin_rata | Rastrigin_median | rank_gabungan |
| --- | --- | --- | --- | --- | --- | --- |
| 0.6000 | 0.5000 | 0.0772 | 0.0090 | 0.0000 | 0.0000 | 2.0000 |
| 0.8000 | 0.5000 | 0.1876 | 0.1549 | 0.0000 | 0.0000 | 2.5000 |
| 0.4000 | 0.2000 | 0.2361 | 0.2898 | 0.0000 | 0.0000 | 3.0000 |
| 0.6000 | 0.2000 | 0.5241 | 0.3233 | 0.0000 | 0.0000 | 3.5000 |
| 0.8000 | 0.2000 | 0.6239 | 0.5669 | 0.0000 | 0.0000 | 4.0000 |
| 0.6000 | 0.9000 | 3.9559e-27 | 9.1828e-29 | 5.6414 | 1.9899 | 4.5000 |
| 0.4000 | 0.5000 | 5.7863 | 5.8930 | 0.0000 | 0.0000 | 5.0000 |
| 0.8000 | 0.9000 | 3.8773e-10 | 3.5579e-10 | 14.3002 | 12.1433 | 5.5000 |
| 0.4000 | 0.9000 | 5.0149 | 5.3002 | 0.9950 | 0.9950 | 7.5000 |

**Setelan DE terpilih**: `NP=50, F=0.6, CR=0.5` (rank gabungan = 2.00; seimbang antara Rosenbrock *non-separable* dan Rastrigin *multimodal*).

### Grid Search PSO (ukuran = 30)
| w | c1 | Rosenbrock_rata | Rosenbrock_median | Rastrigin_rata | Rastrigin_median | rank_gabungan |
| --- | --- | --- | --- | --- | --- | --- |
| 0.7298 | 1.4962 | 0.8011 | 0.0042 | 7.1637 | 3.9798 | 2.0000 |
| 0.9000 | 1.0000 | 0.8549 | 0.8334 | 2.9849 | 1.9899 | 2.0000 |
| 0.7298 | 2.0000 | 4.9058 | 4.8962 | 1.1260e-07 | 2.2693e-09 | 2.5000 |
| 0.4000 | 2.0000 | 2.5306 | 3.1766 | 8.5566 | 8.9546 | 3.5000 |
| 0.7298 | 1.0000 | 6.1326 | 6.2991 | 16.7153 | 11.9395 | 5.7500 |
| 0.9000 | 1.4962 | 94.8000 | 101.1504 | 11.7979 | 12.0828 | 5.7500 |
| 0.4000 | 1.4962 | 138.5972 | 110.8417 | 14.5264 | 13.9294 | 6.7500 |
| 0.4000 | 1.0000 | 2297.1704 | 1280.8156 | 14.9121 | 16.9524 | 8.0000 |
| 0.9000 | 2.0000 | 1939.9566 | 2226.9307 | 24.9214 | 25.1573 | 8.7500 |

**Setelan PSO terpilih**: `ukuran=30, w=0.7298, c1=c2=1.49618` (rank gabungan = 2.00).

## 5. Hasil Eksperimen Benchmark & Uji Wilcoxon (Tahap 3 & 4: 10 seed, anggaran 10.000*n)

### Ringkasan Statistik Benchmark (DE, PSO, jDE)
| Fungsi | n | Algoritma | terbaik | rata | median | terburuk | sd | waktu_rata | seed_median |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sphere | 10 | DE | 2.8736e-71 | 4.1566e-70 | 3.4013e-70 | 1.0180e-69 | 3.6734e-70 | 0.1409 | 9 |
| Sphere | 10 | PSO | 2.9509e-161 | 4.4639e-158 | 2.9791e-159 | 4.0110e-157 | 1.2544e-157 | 0.0959 | 6 |
| Sphere | 10 | jDE | 4.0199e-97 | 5.2401e-95 | 4.3851e-96 | 2.9070e-94 | 9.3326e-95 | 0.1523 | 5 |
| Rosenbrock | 10 | DE | 0.0024 | 0.0714 | 0.0076 | 0.3512 | 0.1322 | 0.1515 | 5 |
| Rosenbrock | 10 | PSO | 8.0784e-04 | 0.8065 | 0.0049 | 4.0279 | 1.6879 | 0.1311 | 3 |
| Rosenbrock | 10 | jDE | 7.4202e-30 | 1.9192e-16 | 5.4508e-19 | 1.5710e-15 | 4.9226e-16 | 0.1663 | 2 |
| Rastrigin | 10 | DE | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.1483 | 6 |
| Rastrigin | 10 | PSO | 0.9950 | 7.0642 | 4.9748 | 15.9193 | 4.6538 | 0.1039 | 8 |
| Rastrigin | 10 | jDE | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.1665 | 6 |
| Ackley | 10 | DE | 4.4409e-16 | 3.6415e-15 | 3.9968e-15 | 3.9968e-15 | 1.1235e-15 | 0.1549 | 5 |
| Ackley | 10 | PSO | 3.9968e-15 | 3.9968e-15 | 3.9968e-15 | 3.9968e-15 | 0.0000 | 0.1261 | 6 |
| Ackley | 10 | jDE | 4.4409e-16 | 3.2863e-15 | 3.9968e-15 | 3.9968e-15 | 1.4980e-15 | 0.1795 | 6 |
| Sphere | 30 | DE | 6.0937e-49 | 3.9644e-48 | 3.7243e-48 | 8.1998e-48 | 2.0991e-48 | 0.4135 | 7 |
| Sphere | 30 | PSO | 1.2835e-173 | 1.8695e-151 | 6.3544e-163 | 1.8695e-150 | 5.9119e-151 | 0.3439 | 7 |
| Sphere | 30 | jDE | 2.8514e-129 | 1.0016e-126 | 7.3651e-128 | 8.5783e-126 | 2.6775e-126 | 0.5092 | 5 |
| Rosenbrock | 30 | DE | 8.9534 | 9.4664 | 9.4783 | 9.8275 | 0.2547 | 0.4751 | 10 |
| Rosenbrock | 30 | PSO | 1.2232e-05 | 310.1243 | 0.1971 | 3018.5837 | 951.9138 | 0.4328 | 2 |
| Rosenbrock | 30 | jDE | 3.0537e-14 | 0.0017 | 2.1654e-05 | 0.0163 | 0.0051 | 0.5613 | 8 |
| Rastrigin | 30 | DE | 91.5442 | 106.6262 | 107.8653 | 118.1081 | 9.8394 | 0.5360 | 3 |
| Rastrigin | 30 | PSO | 55.7176 | 77.0096 | 77.1091 | 114.4198 | 20.8767 | 0.4200 | 9 |
| Rastrigin | 30 | jDE | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.5691 | 6 |
| Ackley | 30 | DE | 3.9968e-15 | 5.4179e-15 | 3.9968e-15 | 7.5495e-15 | 1.8346e-15 | 0.5161 | 7 |
| Ackley | 30 | PSO | 1.4655e-14 | 1.6552 | 1.5740 | 3.2843 | 0.8903 | 0.4749 | 9 |
| Ackley | 30 | jDE | 3.9968e-15 | 3.9968e-15 | 3.9968e-15 | 3.9968e-15 | 0.0000 | 0.5879 | 6 |

### Uji Wilcoxon Rank-Sum (alpha = 0.05; `+` berarti kiri lebih baik, `-` kanan lebih baik, `≈` tidak signifikan)
| Fungsi | n | DE vs PSO (p) | DE vs PSO | jDE vs DE (p) | jDE vs DE | jDE vs PSO (p) | jDE vs PSO |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Sphere | 10 | 1.5705e-04 | - | 1.5705e-04 | + | 1.5705e-04 | - |
| Rosenbrock | 10 | 0.4963 | ≈ | 1.5705e-04 | + | 1.5705e-04 | + |
| Rastrigin | 10 | 1.5705e-04 | + | 1.0000 | ≈ | 1.5705e-04 | + |
| Ackley | 10 | 0.7055 | ≈ | 0.7055 | ≈ | 0.4497 | ≈ |
| Sphere | 30 | 1.5705e-04 | - | 1.5705e-04 | + | 1.5705e-04 | - |
| Rosenbrock | 30 | 0.0233 | - | 1.5705e-04 | + | 0.0015 | + |
| Rastrigin | 30 | 0.0041 | - | 1.5705e-04 | + | 1.5705e-04 | + |
| Ackley | 30 | 1.5705e-04 | + | 0.1306 | ≈ | 1.5705e-04 | + |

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
| Penalti Linier (R=1e7) + Proyeksi | DE | 100.00 | 1.6325e+05 | 1.6332e+05 | 0.17 | 0.00 | 0.18 |
| Penalti Linier (R=1e7) + Proyeksi | PSO | 100.00 | 3.7053e+05 | 1.0743e+06 | 127.35 | 0.00 | 0.19 |
| Penalti Linier (R=1e7) + Proyeksi | jDE | 100.00 | 1.6303e+05 | 1.6306e+05 | 0.04 | 0.00 | 0.19 |
| Penalti Kuadrat (R=1e10) + Proyeksi | DE | 80.00 | 1.6321e+05 | 1.6327e+05 | 0.14 | 2.8527e-06 | 0.18 |
| Penalti Kuadrat (R=1e10) + Proyeksi | PSO | 40.00 | 7.8061e+05 | 8.7754e+05 | 378.97 | 7.1255e-06 | 0.20 |
| Penalti Kuadrat (R=1e10) + Proyeksi | jDE | 60.00 | 1.6304e+05 | 1.6306e+05 | 0.04 | 8.7854e-06 | 0.20 |
| Aturan Deb + Proyeksi | DE | 100.00 | 1.6324e+05 | 1.6333e+05 | 0.16 | 0.00 | 0.21 |
| Aturan Deb + Proyeksi | PSO | 100.00 | 7.9219e+05 | 1.4013e+06 | 386.08 | 0.00 | 0.26 |
| Aturan Deb + Proyeksi | jDE | 100.00 | 1.6304e+05 | 1.6307e+05 | 0.04 | 0.00 | 0.22 |
| Aturan Deb + Pantul | DE | 100.00 | 1.6322e+05 | 1.6332e+05 | 0.15 | 0.00 | 0.25 |
| Aturan Deb + Pantul | PSO | 100.00 | 1.6302e+05 | 1.6315e+05 | 0.03 | 0.00 | 0.29 |
| Aturan Deb + Pantul | jDE | 100.00 | 1.6304e+05 | 1.6306e+05 | 0.04 | 0.00 | 0.22 |

**Temuan Kunci Diagnostik**:
1. **Penalti Kuadrat ($R=10^{10}$)** menurunkan kelayakan karena pada pelanggaran kecil $\epsilon \ll 1$, nilai $\epsilon^2 \ll \epsilon$ sehingga penalti $R\epsilon^2$ lebih kecil daripada penghematan biaya TC.
2. **Efek *Boundary Trapping* PSO pada `batas_proyeksi`**: karena ~99% ruang inisialisasi awal $[L_{\text{INV}}, U_{\text{INV}}]$ tidak layak, partikel PSO terdorong keras ke arah bawah dan menempel pada dinding $Q_i = k_i$ (menyebabkan $A_i D_i / Q_i$ melonjak dan konvergensi prematur).
3. **`Aturan Kelayakan Deb + batas_pantul`** memantulkan komponen yang menabrak batas kembali ke interior domain dan memprioritaskan penurunan pelanggaran kendala secara bersih, menghasilkan 100% kelayakan dan gap < 0,2% untuk seluruh algoritma.


### Statistik Utama Kasus Persediaan (Aturan Kelayakan Deb + batas_pantul)
| Algoritma | Layak (%) | TC Terbaik | Gap Terbaik (%) | TC Rata-rata | Gap Rata-rata (%) | TC Median | TC Terburuk | SD | Waktu Rata (s) | Seed Median |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DE | 100.00 | 1.6322e+05 | 0.15 | 1.6332e+05 | 0.21 | 1.6333e+05 | 1.6340e+05 | 51.98 | 0.21 | 8 |
| PSO | 100.00 | 1.6302e+05 | 0.03 | 1.6315e+05 | 0.11 | 1.6312e+05 | 1.6343e+05 | 137.67 | 0.27 | 8 |
| jDE | 100.00 | 1.6304e+05 | 0.04 | 1.6306e+05 | 0.05 | 1.6304e+05 | 1.6313e+05 | 27.69 | 0.22 | 9 |

### Uji Wilcoxon Kasus Persediaan
| Pasangan | Median A | Median B | p-value | Tanda |
| --- | --- | --- | --- | --- |
| DE vs PSO | 1.6333e+05 | 1.6312e+05 | 0.0052 | - |
| jDE vs DE | 1.6304e+05 | 1.6333e+05 | 1.5705e-04 | + |
| jDE vs PSO | 1.6304e+05 | 1.6312e+05 | 0.3258 | ≈ |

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
