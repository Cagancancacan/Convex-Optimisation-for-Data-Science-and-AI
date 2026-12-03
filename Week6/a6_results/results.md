# Assignment 6 — results

## Computer
- CPU: Intel64 Family 6 Model 140 Stepping 1, GenuineIntel
- cores: 4 physical (8 logical), BLAS threads: 8
- RAM: 15.7 GB total, 6.7 GB available after loading the data; memory budget used: 5.7 GB
- largest exact n that fits: 25299 (float64), 35778 (float32); largest Nyström rank that fits: 17600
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

| method | n | m / rank | precision | λ | build | solve | total | rel. residual | iters | val. error % | matrix GB |
|---|---|---|---|---|---|---|---|---|---|---|---|
| CG | 1000 | 1000 | float64 | 0.01 | 0.1 | 0.2 | 0.3 | 5.1e-07 | 141 | 6.42 | 0.01 |
| CG | 1500 | 1500 | float64 | 0.01 | 0.1 | 0.4 | 0.5 | 6.3e-07 | 180 | 5.18 | 0.02 |
| CG | 2200 | 2200 | float64 | 0.01 | 0.3 | 1.3 | 1.6 | 5.2e-07 | 236 | 4.36 | 0.04 |
| CG | 3400 | 3400 | float64 | 0.01 | 0.5 | 5.3 | 5.8 | 6.4e-07 | 303 | 3.58 | 0.09 |
| CG | 5100 | 5100 | float64 | 0.01 | 0.9 | 16.1 | 17.0 | 7.4e-07 | 391 | 3.04 | 0.21 |
| CG | 7600 | 7600 | float64 | 0.01 | 2.7 | 47.6 | 50.2 | 6.5e-07 | 499 | 2.54 | 0.46 |
| CG | 11400 | 11400 | float64 | 0.01 | 4.5 | 139.9 | 144.4 | 4.9e-07 | 648 | 2.44 | 1.04 |
| CG | 17100 | 17100 | float64 | 0.01 | 8.0 | 396.5 | 404.4 | 6.0e-07 | 803 | 1.92 | 2.34 |
| CG + Nystrom prec. | 5100 | 2000 | float64 | 0.01 | 1.2 | 7.5 | 8.7 | 6.3e-07 | 51 | 3.04 | 0.21 |
| CG + Nystrom prec. | 7600 | 2000 | float64 | 0.01 | 2.3 | 13.2 | 15.5 | 6.6e-07 | 60 | 2.54 | 0.46 |
| CG + Nystrom prec. | 11400 | 2000 | float64 | 0.01 | 4.4 | 25.6 | 30.0 | 7.0e-07 | 67 | 2.44 | 1.04 |
| CG + Nystrom prec. | 17100 | 2000 | float64 | 0.01 | 7.5 | 55.5 | 63.0 | 6.5e-07 | 80 | 1.92 | 2.34 |
| CG + Nystrom prec. | 25299 | 2000 | float64 | 0.01 | 16.6 | 122.2 | 138.9 | 6.0e-07 | 96 | 1.74 | 5.12 |
| CG + Nystrom prec. (K recomputed) | 55000 | 3000 | float32 blocks | 0.01 | 0.0 | 1822.9 | 1822.9 | 6.8e-03 | 43 | 1.12 | 1.70 |
| CG + Nystrom prec. f32 | 25299 | 2000 | float32 | 0.01 | 17.4 | 66.6 | 84.0 | 5.4e-05 | 78 | 1.74 | 2.56 |
| Cholesky f32 | 3400 | 3400 | float32 | 0.01 | 0.5 | 0.1 | 0.7 | 4.0e-06 |  | 3.58 | 0.05 |
| Cholesky f32 | 25299 | 25299 | float32 | 0.01 | 18.0 | 29.0 | 47.0 | 1.6e-05 |  | 1.74 | 2.56 |
| Cholesky f32 | 35778 | 35778 | float32 | 0.01 | 33.9 | 72.6 | 106.5 | 2.0e-05 |  | 1.42 | 5.12 |
| Cholesky f32 | 35778 | 35778 | float32 | 0.001 | 32.6 | 71.4 | 104.0 | 2.9e-05 |  | 1.40 | 5.12 |
| Cholesky f32 | 35778 | 35778 | float32 | 0.1 | 33.0 | 75.7 | 108.7 | 9.2e-06 |  | 1.52 | 5.12 |
| Cholesky f32 | 35778 | 35778 | float32 | 1 | 33.0 | 72.5 | 105.5 | 2.2e-06 |  | 2.12 | 5.12 |
| Cholesky f64 | 1000 | 1000 | float64 | 0.01 | 0.1 | 0.0 | 0.1 | 3.3e-15 |  | 6.42 | 0.01 |
| Cholesky f64 | 1500 | 1500 | float64 | 0.01 | 0.1 | 0.1 | 0.2 | 4.7e-15 |  | 5.18 | 0.02 |
| Cholesky f64 | 2200 | 2200 | float64 | 0.01 | 0.2 | 0.1 | 0.3 | 6.0e-15 |  | 4.36 | 0.04 |
| Cholesky f64 | 3400 | 3400 | float64 | 0.01 | 0.4 | 0.2 | 0.6 | 8.6e-15 |  | 3.58 | 0.09 |
| Cholesky f64 | 5100 | 5100 | float64 | 0.01 | 1.1 | 0.8 | 1.9 | 1.1e-14 |  | 3.04 | 0.21 |
| Cholesky f64 | 7600 | 7600 | float64 | 0.01 | 2.1 | 1.9 | 4.0 | 1.5e-14 |  | 2.54 | 0.46 |
| Cholesky f64 | 11400 | 11400 | float64 | 0.01 | 4.4 | 6.0 | 10.4 | 1.9e-14 |  | 2.44 | 1.04 |
| Cholesky f64 | 17100 | 17100 | float64 | 0.01 | 7.7 | 18.0 | 25.8 | 2.5e-14 |  | 1.92 | 2.34 |
| Cholesky f64 | 25299 | 25299 | float64 | 0.01 | 17.3 | 55.5 | 72.9 | 3.4e-14 |  | 1.74 | 5.12 |
| Eigendecomposition (ref.) | 1000 | 1000 | float64 | 0.01 | 0.0 | 0.3 | 0.4 | 4.6e-15 |  | 6.42 | 0.02 |
| Eigendecomposition (ref.) | 1500 | 1500 | float64 | 0.01 | 0.1 | 1.3 | 1.4 | 8.8e-15 |  | 5.18 | 0.04 |
| Eigendecomposition (ref.) | 2200 | 2200 | float64 | 0.01 | 0.2 | 2.5 | 2.7 | 1.0e-14 |  | 4.36 | 0.08 |
| Eigendecomposition (ref.) | 3400 | 3400 | float64 | 0.01 | 0.4 | 8.5 | 8.8 | 1.5e-14 |  | 3.58 | 0.18 |
| Eigendecomposition (ref.) | 5100 | 5100 | float64 | 0.01 | 1.2 | 27.4 | 28.6 | 2.3e-14 |  | 3.04 | 0.42 |
| Eigendecomposition (ref.) | 7600 | 7600 | float64 | 0.01 | 2.3 | 68.2 | 70.5 | 2.7e-14 |  | 2.54 | 0.92 |
| Eigendecomposition (ref.) | 11400 | 11400 | float64 | 0.01 | 4.3 | 229.5 | 233.8 | 4.9e-14 |  | 2.44 | 2.08 |
| Nystrom | 1000 | 500 | float64 | 0.01 | 0.2 | 0.0 | 0.2 | 4.0e-16 |  | 8.04 | 0.00 |
| Nystrom | 1500 | 750 | float64 | 0.01 | 0.2 | 0.0 | 0.2 | 4.2e-16 |  | 6.14 | 0.00 |
| Nystrom | 2200 | 1100 | float64 | 0.01 | 0.2 | 0.0 | 0.3 | 3.5e-16 |  | 5.22 | 0.01 |
| Nystrom | 3400 | 1700 | float64 | 0.01 | 0.6 | 0.0 | 0.6 | 3.5e-16 |  | 4.16 | 0.02 |
| Nystrom | 5100 | 2000 | float64 | 0.01 | 1.0 | 0.1 | 1.1 | 2.9e-16 |  | 3.72 | 0.03 |
| Nystrom | 7600 | 2000 | float64 | 0.01 | 1.4 | 0.1 | 1.5 | 3.2e-16 |  | 3.74 | 0.03 |
| Nystrom | 11400 | 2000 | float64 | 0.01 | 2.1 | 0.1 | 2.2 | 2.9e-16 |  | 3.10 | 0.03 |
| Nystrom | 17100 | 2000 | float64 | 0.01 | 3.2 | 0.1 | 3.2 | 2.9e-16 |  | 3.12 | 0.03 |
| Nystrom | 25299 | 2000 | float64 | 0.01 | 4.6 | 0.1 | 4.7 | 3.3e-16 |  | 2.92 | 0.03 |
| Nystrom | 55000 | 1000 | float64 | 0.01 | 3.8 | 0.0 | 3.8 | 4.1e-16 |  | 3.60 | 0.01 |
| Nystrom | 55000 | 2000 | float64 | 0.01 | 10.0 | 0.1 | 10.0 | 3.6e-16 |  | 2.56 | 0.03 |
| Nystrom | 55000 | 5000 | float64 | 0.01 | 39.0 | 0.6 | 39.6 | 5.4e-16 |  | 2.06 | 0.20 |
| Nystrom | 55000 | 10000 | float64 | 0.01 | 132.1 | 3.8 | 135.9 | 4.7e-16 |  | 1.68 | 0.80 |
| Nystrom | 55000 | 15000 | float64 | 0.01 | 487.7 | 27.0 | 514.6 | 4.1e-16 |  | 1.38 | 1.80 |

## Crossovers
- Nyström (m = min(2000, n/2)) vs Cholesky: **Nystrom overtakes Cholesky**, n ≈ 1400
- Eigendecomposition vs Cholesky at n=11400: eigh 229.3 s once + 0.238 s per λ; Cholesky 7.61 s per λ → break-even at ≈ 31 values of λ (you check about 5, so it loses)
- CG time / Cholesky time at equal n (float64): {'CG': [(1000, 3.51), (1500, 2.62), (2200, 6.24), (3400, 9.44), (5100, 8.97), (7600, 12.47), (11400, 13.87), (17100, 15.7)], 'CG + Nystrom prec.': [(5100, 4.58), (7600, 3.85), (11400, 2.88), (17100, 2.45), (25299, 1.91)]}  (values > 1: CG is slower)

## Primal = dual
n=1500, m=600: max |W_primal − Φᵀ A_dual| = 1.3e-12; primal 0.361 s, dual 0.352 s

## A situation where methods are inaccurate (n=2000)

| γ | λ | cond | Cholesky f64 res | Cholesky f32 res | CG (≤500 it) res | val err f64 / f32 / CG % |
|---|---|---|---|---|---|---|
| 0.02 | 0.01 | 1.7e+04 | 5.6e-15 | 2.6e-06 | 6.2e-07 | 4.64 / 4.64 / 4.64 |
| 0.02 | 1e-06 | 3.9e+04 | 6.1e-15 | 2.9e-06 | 5.2e-07 | 4.64 / 4.64 / 4.64 |
| 0.02 | 1e-10 | 3.9e+04 | 6.2e-15 | 3.0e-06 | 5.9e-07 | 4.64 / 4.64 / 4.64 |
| 0.0005 | 0.01 | 1.9e+05 | 1.0e-12 | 4.9e-04 | 2.9e-07 | 10.12 / 10.12 / 10.12 |
| 0.0005 | 1e-06 | 2.7e+08 | 3.3e-11 | 1.6e-02 | 2.5e-01 | 7.40 / 7.24 / 11.06 |
| 0.0005 | 1e-10 | 3.2e+08 | 3.9e-11 | 2.1e-02 | 1.0e-01 | 7.38 / 7.28 / 7.64 |

## What extra cores buy (n=8000 for build and Cholesky, GEMM at n=3000)

| threads | GEMM GFlop/s | build K, threaded BLAS (s) | build K, k parallel blocks (s) | speed-up of blocks | Cholesky solve (s) | speed-up Cholesky |
|---|---|---|---|---|---|---|
| 1 | 51 | 2.58 | 3.11 | 0.8× | 4.60 | 1.0× |
| 2 | 97 | 1.83 | 1.86 | 1.4× | 3.02 | 1.5× |
| 4 | 117 | 1.79 | 1.62 | 1.6× | 2.90 | 1.6× |
| 8 | 125 | 1.77 | 1.43 | 1.8× | 2.87 | 1.6× |

## Does the best λ change with n? (float32 Cholesky, n=35778, validation error %)

| λ | 0.001 | 0.01 | 0.1 | 1 |
|---|---|---|---|---|
| val. error | 1.40 | 1.42 | 1.52 | 2.12 |

λ used for the n=55000 runs (Nyström sweep, matrix-free CG): **0.01** (the small-n choice was 0.01).

## Matrix-free preconditioned CG: validation error per iteration (n=55000, preconditioner rank 3000, λ = 0.01)

| iteration | time (s) | rel. residual | val. error % |
|---|---|---|---|
| 5 | 258 | 8.96e-01 | 25.62 |
| 10 | 491 | 7.76e-01 | 4.56 |
| 15 | 702 | 5.69e-01 | 1.26 |
| 20 | 904 | 3.76e-01 | 1.08 |
| 25 | 1104 | 2.04e-01 | 1.12 |
| 30 | 1354 | 1.04e-01 | 1.16 |
| 35 | 1548 | 4.94e-02 | 1.14 |
| 40 | 1765 | 2.28e-02 | 1.12 |

Stopped after 43 iterations; converged (rel. residual ≤ 0.001): **False**; true rel. residual 6.75e-03.

## Final classifier
CG + Nystrom prec. (K recomputed), n = 55000, m = 3000, λ = 0.01, γ = 0.02; build 0.0 s + solve 1822.9 s; validation error 1.12%; **test error 1.24%** (once); most confused pair 4-9 (14 images).

> **Note:** the selected solver stopped before convergence (true relative residual 6.75e-03); the classifier is an early-stopped iterate, not the exact kernel ridge solution.

## keynumbers.csv
```
key,value
student_number,i6194134
method,CG + Nystrom prec. (K recomputed) on 55000 images (float32 blocks) with Nystrom preconditioner rank 3000
kernel,rbf
approximation,none
n_train,55000
rank,55000
lambda,1.0e-02
gamma,2.0e-02
time_build,0.0
time_solve,1822.9
memory_gb,1.7
rel_residual,6.8e-03
cond,
val_error,1.12
test_error,1.24
confused_pair,4-9
n_exact,25299
exact_factor,cholesky
time_exact,55.5
crossover,Nystrom overtakes Cholesky
crossover_n,1400
cores,4
ram_gb,15.7
```