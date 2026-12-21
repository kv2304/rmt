# Random matrix theory

Samples random matrices and tracks how their eigenvalues repel. Checks gap ratios against GOE, GUE and Poisson theory.

<p align="center">
  <img src="figures/crossings.png" alt="Avoided crossings of GOE levels and crossings of diagonal levels" width="720">
</p>

Eigenvalues of $H(t) = A\cos t + B\sin t$. Coupled GOE levels avoid each other, uncoupled diagonal levels cross.

## Run

Needs Python 3.11+.

```bash
git clone https://github.com/kv2304/rmt.git
cd rmt
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
python scripts/01_density.py
python scripts/02_ratios.py
```

Full analysis in `notebooks/`, which need `pip install -e ".[dev]"`.

## Accuracy and speed

Mean gap ratio, 500 spectra of 200 levels ([plot](figures/ratios.png)):

| | $\langle r \rangle$ | Large $N$ | Error |
|---|---|---|---|
| Poisson | 0.3860 ± 0.0011 | 0.3863 | 0.08% |
| GOE | 0.5305 ± 0.0010 | 0.5307 | 0.05% |
| GUE | 0.5994 ± 0.0009 | 0.5996 | 0.04% |

GOE density is within 0.15% of the semicircle at $N = 1000$ ([plot](figures/density.png)).

Both scripts run in ~6 s.

## Equations

```math
\rho(\lambda) = \frac{1}{2\pi}\sqrt{4 - \lambda^2}
```

```math
r_n = \frac{\min(s_n, s_{n+1})}{\max(s_n, s_{n+1})}, \qquad P(r) \propto r^\beta
```

$s_n$ are the level spacings. At small $r$, $\beta = 0$ for Poisson, 1 for GOE, 2 for GUE. Curves and large $N$ values from Atas et al. (2013).
