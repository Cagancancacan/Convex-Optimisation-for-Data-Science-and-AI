# Assignment 6 — results

## Computer
- CPU: Intel64 Family 6 Model 140 Stepping 1, GenuineIntel
- cores: 4 physical (8 logical), BLAS threads: 8
- RAM: 15.7 GB total, 6.2 GB available after loading the data; memory budget used: 5.3 GB
- largest exact n that fits: 24320 (float64), 34394 (float32); largest Nyström rank that fits: 16600
- QUICK mode: False

## Model choice (validation set of 5000 training images)
γ = 0.02, λ = 0.01; validation error 3.38% (n=4000). Grid (error %):

| γ \ λ | 0.0001 | 0.001 | 0.01 | 0.1 | 1 |
|---|---|---|---|---|---|
| 0.005 | 4.08 | 4.06 | 4.10 | 4.66 | 7.08 |
| 0.01 | 3.66 | 3.58 | 3.58 | 3.74 | 5.72 |
| 0.02 | 3.38 | 3.38 | 3.38 | 3.52 | 4.52 |
| 0.04 | 3.60 | 3.60 | 3.66 | 3.70 | 4.60 |

## All runs (time = build + solve, seconds; times exclude prediction and residual checks)

| method | n | m / rank | precision | build | solve | total | rel. residual | iters | val. error % | matrix GB |
|---|---|---|---|---|---|---|---|---|---|---|
| CG | 1000 | 1000 | float64 | 0.0 | 0.1 | 0.2 | 5.1e-07 | 141 | 6.42 | 0.01 |
| CG | 1500 | 1500 | float64 | 0.1 | 0.4 | 0.5 | 6.3e-07 | 180 | 5.18 | 0.02 |
| CG | 2200 | 2200 | float64 | 0.2 | 1.6 | 1.7 | 5.2e-07 | 236 | 4.36 | 0.04 |
| CG | 3400 | 3400 | float64 | 0.4 | 5.5 | 5.9 | 6.4e-07 | 303 | 3.58 | 0.09 |
| CG | 5100 | 5100 | float64 | 0.7 | 17.8 | 18.6 | 7.4e-07 | 391 | 3.04 | 0.21 |
| CG | 7600 | 7600 | float64 | 1.9 | 50.9 | 52.7 | 6.5e-07 | 499 | 2.54 | 0.46 |
| CG | 11400 | 11400 | float64 | 4.5 | 146.9 | 151.4 | 4.9e-07 | 648 | 2.44 | 1.04 |
| CG | 17100 | 17100 | float64 | 8.4 | 443.6 | 452.0 | 6.0e-07 | 803 | 1.92 | 2.34 |
| CG + Nystrom prec. | 5100 | 2000 | float64 | 0.8 | 7.5 | 8.4 | 6.3e-07 | 51 | 3.04 | 0.21 |
| CG + Nystrom prec. | 7600 | 2000 | float64 | 1.7 | 12.9 | 14.6 | 6.6e-07 | 60 | 2.54 | 0.46 |
| CG + Nystrom prec. | 11400 | 2000 | float64 | 3.6 | 25.0 | 28.6 | 7.0e-07 | 67 | 2.44 | 1.04 |
| CG + Nystrom prec. | 17100 | 2000 | float64 | 6.9 | 46.6 | 53.5 | 6.5e-07 | 80 | 1.92 | 2.34 |
| CG + Nystrom prec. | 24320 | 2000 | float64 | 13.6 | 115.1 | 128.7 | 6.2e-07 | 94 | 1.70 | 4.73 |
| CG + Nystrom prec. f32 | 24320 | 2000 | float32 | 17.5 | 60.7 | 78.2 | 6.6e-05 | 71 | 1.70 | 2.37 |
| CG + prec. matrix-free | 55000 | 2000 | float32 blocks | 0.0 | 1229.3 | 1229.3 | 1.2e-01 | 34 | 1.10 | 1.34 |
| Cholesky f32 | 3400 | 3400 | float32 | 0.5 | 0.2 | 0.7 | 4.0e-06 |  | 3.58 | 0.05 |
| Cholesky f32 | 24320 | 24320 | float32 | 16.7 | 25.2 | 42.0 | 1.5e-05 |  | 1.70 | 2.37 |
| Cholesky f32 | 34394 | 34394 | float32 | 33.7 | 74.3 | 107.9 | 1.9e-05 |  | 1.46 | 4.73 |
| Cholesky f64 | 1000 | 1000 | float64 | 0.0 | 0.1 | 0.2 | 3.3e-15 |  | 6.42 | 0.01 |
| Cholesky f64 | 1500 | 1500 | float64 | 0.1 | 0.0 | 0.1 | 4.7e-15 |  | 5.18 | 0.02 |
| Cholesky f64 | 2200 | 2200 | float64 | 0.2 | 0.1 | 0.2 | 6.0e-15 |  | 4.36 | 0.04 |
| Cholesky f64 | 3400 | 3400 | float64 | 0.3 | 0.2 | 0.6 | 8.6e-15 |  | 3.58 | 0.09 |
| Cholesky f64 | 5100 | 5100 | float64 | 0.8 | 0.8 | 1.6 | 1.1e-14 |  | 3.04 | 0.21 |
| Cholesky f64 | 7600 | 7600 | float64 | 1.8 | 1.9 | 3.8 | 1.5e-14 |  | 2.54 | 0.46 |
| Cholesky f64 | 11400 | 11400 | float64 | 3.5 | 6.3 | 9.8 | 1.9e-14 |  | 2.44 | 1.04 |
| Cholesky f64 | 17100 | 17100 | float64 | 8.1 | 20.3 | 28.5 | 2.5e-14 |  | 1.92 | 2.34 |
| Cholesky f64 | 24320 | 24320 | float64 | 13.9 | 45.7 | 59.6 | 3.2e-14 |  | 1.70 | 4.73 |
| Eigendecomposition (ref.) | 1000 | 1000 | float64 | 0.0 | 0.2 | 0.2 | 4.6e-15 |  | 6.42 | 0.02 |
| Eigendecomposition (ref.) | 1500 | 1500 | float64 | 0.1 | 0.6 | 0.7 | 8.8e-15 |  | 5.18 | 0.04 |
| Eigendecomposition (ref.) | 2200 | 2200 | float64 | 0.2 | 1.9 | 2.1 | 1.0e-14 |  | 4.36 | 0.08 |
| Eigendecomposition (ref.) | 3400 | 3400 | float64 | 0.4 | 6.2 | 6.7 | 1.5e-14 |  | 3.58 | 0.18 |
| Eigendecomposition (ref.) | 5100 | 5100 | float64 | 1.5 | 22.2 | 23.7 | 2.3e-14 |  | 3.04 | 0.42 |
| Eigendecomposition (ref.) | 7600 | 7600 | float64 | 2.0 | 69.1 | 71.1 | 2.7e-14 |  | 2.54 | 0.92 |
| Eigendecomposition (ref.) | 11400 | 11400 | float64 | 3.6 | 220.0 | 223.6 | 4.9e-14 |  | 2.44 | 2.08 |
| Nystrom | 1000 | 500 | float64 | 0.1 | 0.0 | 0.1 | 4.0e-16 |  | 8.04 | 0.00 |
| Nystrom | 1500 | 750 | float64 | 0.1 | 0.0 | 0.1 | 4.2e-16 |  | 6.14 | 0.00 |
| Nystrom | 2200 | 1100 | float64 | 0.3 | 0.0 | 0.3 | 3.5e-16 |  | 5.22 | 0.01 |
| Nystrom | 3400 | 1700 | float64 | 0.6 | 0.2 | 0.9 | 3.5e-16 |  | 4.16 | 0.02 |
| Nystrom | 5100 | 2000 | float64 | 1.2 | 0.1 | 1.2 | 2.9e-16 |  | 3.72 | 0.03 |
| Nystrom | 7600 | 2000 | float64 | 1.7 | 0.1 | 1.7 | 3.2e-16 |  | 3.74 | 0.03 |
| Nystrom | 11400 | 2000 | float64 | 2.2 | 0.1 | 2.3 | 2.9e-16 |  | 3.10 | 0.03 |
| Nystrom | 17100 | 2000 | float64 | 3.2 | 0.1 | 3.3 | 2.9e-16 |  | 3.12 | 0.03 |
| Nystrom | 24320 | 2000 | float64 | 4.8 | 0.1 | 4.9 | 3.2e-16 |  | 2.68 | 0.03 |
| Nystrom | 55000 | 1000 | float64 | 4.9 | 0.0 | 4.9 | 4.1e-16 |  | 3.60 | 0.01 |
| Nystrom | 55000 | 2000 | float64 | 10.3 | 0.1 | 10.3 | 3.6e-16 |  | 2.56 | 0.03 |
| Nystrom | 55000 | 5000 | float64 | 42.3 | 0.7 | 43.0 | 5.4e-16 |  | 2.06 | 0.20 |
| Nystrom | 55000 | 10000 | float64 | 146.6 | 4.1 | 150.7 | 4.7e-16 |  | 1.68 | 0.80 |
| Nystrom | 55000 | 15000 | float64 | 310.7 | 13.1 | 323.8 | 4.1e-16 |  | 1.38 | 1.80 |

## Crossovers
- Nyström (m = min(2000, n/2)) vs Cholesky: **Nystrom overtakes Cholesky**, n ≈ 4200
- Eigendecomposition vs Cholesky at n=11400: eigh 219.7 s once + 0.261 s per λ; Cholesky 8.15 s per λ → break-even at ≈ 28 values of λ (you check about 5, so it loses)
- CG time / Cholesky time at equal n (float64): {'CG': [(1000, 1.02), (1500, 3.67), (2200, 7.02), (3400, 10.32), (5100, 11.78), (7600, 14.0), (11400, 15.38), (17100, 15.87)], 'CG + Nystrom prec.': [(5100, 5.29), (7600, 3.87), (11400, 2.91), (17100, 1.88), (24320, 2.16)]}  (values > 1: CG is slower)

## Primal = dual
n=1500, m=600: max |W_primal − Φᵀ A_dual| = 1.3e-12; primal 0.043 s, dual 0.289 s

## A situation where methods are inaccurate (n=2000)

| γ | λ | cond | Cholesky f64 res | Cholesky f32 res | CG (≤500 it) res | val err f64 / f32 / CG % |
|---|---|---|---|---|---|---|
| 0.02 | 0.01 | 1.7e+04 | 5.6e-15 | 2.6e-06 | 6.2e-07 | 4.64 / 4.64 / 4.64 |
| 0.02 | 1e-06 | 3.9e+04 | 6.1e-15 | 2.9e-06 | 5.2e-07 | 4.64 / 4.64 / 4.64 |
| 0.02 | 1e-10 | 3.9e+04 | 6.2e-15 | 3.0e-06 | 5.9e-07 | 4.64 / 4.64 / 4.64 |
| 0.0005 | 0.01 | 1.9e+05 | 1.0e-12 | 4.9e-04 | 2.9e-07 | 10.12 / 10.12 / 10.12 |
| 0.0005 | 1e-06 | 2.7e+08 | 3.3e-11 | 1.6e-02 | 2.5e-01 | 7.3999999999999995 / 7.24 / 11.06 |
| 0.0005 | 1e-10 | 3.2e+08 | 3.9e-11 | 2.1e-02 | 1.0e-01 | 7.380000000000001 / 7.28 / 7.64 |

## What extra cores buy (threaded BLAS within one solve, n=3000)

| threads | GEMM GFlop/s | build K (s) | Cholesky solve (s) | speed-up Cholesky |
|---|---|---|---|---|
| 1 | 43 | 0.42 | 0.37 | 1.0× |
| 2 | 84 | 0.33 | 0.34 | 1.1× |
| 4 | 104 | 0.31 | 0.31 | 1.2× |
| 8 | 116 | 0.32 | 0.31 | 1.2× |

## Final classifier
CG + prec. matrix-free, n = 55000, m = 2000, λ = 0.01, γ = 0.02; build 0.0 s + solve 1229.3 s; validation error 1.10%; **test error 1.18%** (once); most confused pair 4-9 (14 images).

## keynumbers.csv
```
key,value
student_number,i6194134
method,CG + prec. matrix-free on 55000 images (float32 blocks) with Nystrom preconditioner rank 2000
kernel,rbf
approximation,none
n_train,55000
rank,55000
lambda,1.0e-02
gamma,2.0e-02
time_build,0.0
time_solve,1229.3
memory_gb,1.3
rel_residual,1.2e-01
cond,
val_error,1.10
test_error,1.18
confused_pair,4-9
n_exact,24320
exact_factor,cholesky
time_exact,45.7
crossover,Nystrom overtakes Cholesky
crossover_n,4200
cores,4
ram_gb,15.7
```