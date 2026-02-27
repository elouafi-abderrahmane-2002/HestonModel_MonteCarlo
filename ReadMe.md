# 🎲 Heston Model — Monte Carlo Simulator (C++)

![Language](https://img.shields.io/badge/language-C%2B%2B17-blue?style=flat-square)
![Build](https://img.shields.io/badge/build-passing-brightgreen?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)
![Domain](https://img.shields.io/badge/domain-Stochastic%20Vol%20Models-purple?style=flat-square)

> High-performance Monte Carlo simulation of the Heston stochastic volatility model in C++17. Prices European and barrier options where Black-Scholes assumptions break down.

---

## 🎯 Overview

Black-Scholes assumes constant volatility — a simplification that fails in practice (volatility smile, skew). The **Heston model** introduces *stochastic volatility*, making it far more realistic for pricing complex derivatives.

This project implements the full Heston simulation pipeline in C++, optimized for speed using Mersenne Twister, Box-Muller transform, and OpenMP parallelism.

```
  Heston SDE System (Euler-Maruyama Discretization)
  ─────────────────────────────────────────────────
  dS = μ·S·dt + √V·S·dW₁            (asset price)
  dV = κ·(θ - V)·dt + σᵥ·√V·dW₂    (variance process)

  Corr(dW₁, dW₂) = ρ                 (leverage effect)

  Parameters: κ (mean reversion), θ (long-run var),
              σᵥ (vol of vol), ρ (correlation), V₀ (init var)
```

---

## 🧠 Features

| Feature | Description |
|---|---|
| Heston SDE | Full two-factor stochastic vol simulation |
| European Options | Call / Put pricing with confidence intervals |
| Barrier Options | Up-and-out, Down-and-in path-dependent |
| Variance Reduction | Antithetic variates, control variates |
| RNG | Mersenne Twister + Box-Muller transform |
| Parallelism | OpenMP multi-threaded simulation |
| Calibration | Nelder-Mead fitting to market implied vols |

---

## 🚀 Getting Started

### Prerequisites
- C++17 compiler (GCC ≥ 9)
- CMake ≥ 3.14
- OpenMP (optional, for parallelism)

### Build & Run

```bash
git clone https://github.com/elouafi-abderrahmane-2002/HestonModel_MonteCarlo.git
cd HestonModel_MonteCarlo
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DUSE_OPENMP=ON
make -j4
./heston_mc
```

### Example Usage

```cpp
#include "HestonMC.hpp"

HestonParams params {
    .S0    = 100.0,   // spot price
    .K     = 105.0,   // strike
    .T     = 1.0,     // maturity (years)
    .r     = 0.05,    // risk-free rate
    .kappa = 2.0,     // mean reversion speed
    .theta = 0.04,    // long-run variance
    .sigma = 0.3,     // volatility of volatility
    .rho   = -0.7,    // spot-vol correlation
    .V0    = 0.04     // initial variance
};

HestonMC mc(params, /*n_simulations=*/1'000'000, /*n_steps=*/252);
auto result = mc.price_european_call();

std::cout << "Price:     " << result.price     << "\n"; // 8.47
std::cout << "Std Error: " << result.std_error << "\n"; // 0.012
std::cout << "95% CI:    [" << result.ci_low << ", " << result.ci_high << "]\n";
```

---

## 📊 Performance

| Config | Simulations | Steps | Time | Std Error |
|---|---|---|---|---|
| Single thread | 100K | 252 | ~180ms | ±0.038 |
| OpenMP (4T) | 1M | 252 | ~430ms | ±0.012 |
| + Antithetic | 1M | 252 | ~460ms | ±0.007 |

Antithetic variates reduce variance by ~65% with only ~7% overhead.

---

## 📐 Project Structure

```
HestonModel_MonteCarlo/
├── include/
│   ├── HestonMC.hpp
│   ├── HestonParams.hpp
│   ├── RNG.hpp                # Mersenne Twister + Box-Muller
│   └── VarianceReduction.hpp
├── src/
│   ├── HestonMC.cpp
│   ├── Calibration.cpp        # Nelder-Mead fitting
│   └── main.cpp
├── tests/
│   └── heston_tests.cpp
└── CMakeLists.txt
```

---

## 📚 What I Learned

- **Feller condition** — the constraint `2κθ > σᵥ²` ensures variance stays positive. When violated, the process hits zero and the simulation breaks. Debugging this taught me to always validate parameter regimes before running.
- **Discretization matters** — naive Euler-Maruyama can produce negative variance. The QE (quadratic exponential) scheme handles this correctly; implementing both and comparing outputs was a revealing exercise.
- **Variance reduction is not free** — antithetic variates help a lot for smooth payoffs but less so for discontinuous ones (like barrier options). Control variates require choosing a good correlated estimator, which requires intuition.
- **Calibration is the hard part** — fitting model parameters to market implied vols is a non-convex optimization problem. Even with Nelder-Mead, convergence depends heavily on the initial guess.

---

## 👤 Author

**Abderrahmane Elouafi**
Final-year Engineering Student — Big Data & Cloud Computing, ENSET Mohammedia
[LinkedIn](https://www.linkedin.com/in/abderrahmane-elouafi-43226736b/) · [Portfolio](https://my-first-porfolio-six.vercel.app/) · [GitHub](https://github.com/elouafi-abderrahmane-2002)

---

*Volatility is not risk. Not understanding volatility is.*
