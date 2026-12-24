# Abelian Threefold & Split-Surface Kummer Collapses Under Full-Entropy Conservation Auditing

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25614381.svg)](https://doi.org/10.5281/zenodo.25614381)

Standalone, zero-dependency Python verification suite and self-contained pure LaTeX manuscript source (`main.tex`) for Release `v3.5`.

## Repository Contents

- [`main.tex`](main.tex) — Complete self-contained LaTeX source (restored display equations, `booktabs` tables, proofs, propositions, remarks, conclusion, and 16-entry bibliography.).
- [`scripts/audit_v3_final.py`](scripts/audit_v3_final.py) — Standalone Python stdlib verification suite certifying Gates 1–3 with `EXIT 0`.
- [`audit_v3_5_results.json`](audit_v3_5_results.json) — Exact machine-generated JSON output emitted by `scripts/audit_v3_final.py`.

## Reproducing the Audit & PDF Build

1. **Run the verification suite (Python 3 stdlib only, zero external dependencies):**
   ```bash
   python scripts/audit_v3_final.py
   ```
   Verifies:
   - **Gate 1:** Jacobi $A_2 \oplus A_2$ norms ($1 \dots 5{,}000$), Dickson $2w + 1 = z_1^2 + z_2^2 + 2z_3^2$ ($0 \dots 5{,}000$), all 15 explicit real $\{\pm 1\}$ Paley Type-I/II and Sylvester--Kronecker Hadamard matrices ($a \in \{8, 12, \dots, 64\}$), the $\mathrm{GL}_2(\mathbb{F}_2)$ 3-cycle centralizer Frey--Kani obstruction on `secp256k1`, and exact closed-form Weyl-chamber mode counts against brute-force lattice enumeration.
   - **Gate 2:** Live end-to-end recovery across all **66/66** non-zero keys on $E(\mathbb{F}_{79}) : y^2 = x^3 + 7$ ($\ell = 67 = N(7 + 2\omega)$) via both 2D GLV shifted-$\mu_6$ 4-block signed ternary decomposition and a 3-block radix-$5$ homogeneous Kummer $4 \times 4$ Sylvester-resultant lift reconstructed across 12 auxiliary primes $q \equiv 1 \pmod 4$ (**456** odd Gauss harmonics, $84.83$-bit $\mathbb{Z}$-lift, even harmonics verified identically zero).
   - **Gate 3:** Full-entropy multi-scale conservation floors and strict monotonic crossovers ($\mathcal{D}(n) < 0$ for all $n \ge n_*$) across general curves and all five honest $j = 0$ CM routes.

2. **Compile `main.tex` (requires a local TeX distribution such as TeX Live or MiKTeX):**
   ```bash
   pdflatex -interaction=nonstopmode main.tex
   pdflatex -interaction=nonstopmode main.tex
   ```

## Headline Verified Numbers (`v3.5`)

| Architecture | Coverage Law | $(g_0, g_\mathbb{Z}, m_0, d_{\mathrm{br}}, \kappa)$ | `256b` Floor | $\mathcal{D}(256)$ | Monotonic $n_*$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Kiltz 2-Stage $E^4$ (Baseline) | $2B^a \ge 2^n$ | $(4, 4, \text{---}, 192, 1)$ | $2^{377.90}$ | $+233.90\text{b}$ | $2054\text{b}$ |
| Miller 1-Stage GLV (Baseline) | *(prior)* | $(1, 3d, \text{---}, 1, 1)$ | $2^{227.97}$ | $+85.47\text{b}$ | $1008\text{b}$ |
| **Dickson $\mathcal{K}_3 \subset \mathbb{P}^{13}$ (General)** | $2B^a \ge 2^n$ | $(3, 3, 3, 2, 2)$ | **$2^{225.53}$** | **$+81.53\text{b}$** | **$724\text{b}$** |
| **Split CD $E^2$, $\mathcal{K}_2 \subset \mathbb{P}^4$ ($j=0$)** | $6B^a \ge 2^n$ | $(2, 4, 3, 2, 1)$ | **$2^{223.85}$** | **$+81.35\text{b}$** | **$731\text{b}$** |
| **Split CD $E^2$, $\mathcal{K}_2 \subset \mathbb{P}^4$ (Fáry)** | $3B^a \ge 2^n$ | $(2, 4, 3, 2, 1)$ | **$2^{224.73}$** | **$+82.23\text{b}$** | **$733\text{b}$** |
| Dickson $\mathcal{K}_3 \subset \mathbb{P}^{13}$ ($j=0$, wins at `1024b`) | $6B^a \ge 2^n$ | $(3, 3, 3, 2, 2)$ | $2^{225.51}$ | $+83.01\text{b}$ | $733\text{b}$ |
| Kani $E \times E_3 \to J(C) \subset \mathbb{P}^3$ ($j=0$) | $6B^a \ge 2^n$ | $(2, 4, 2, 2, 6)$ | $2^{227.94}$ | $+85.44\text{b}$ | $746\text{b}$ |
| Dickson $(\mathbb{P}^1)^3 \subset \mathbb{P}^7$ (General) | $2B^a \ge 2^n$ | $(3, 3, 2, 4, 2)$ | $2^{247.45}$ | $+103.45\text{b}$ | $885\text{b}$ |
| Split CD Segre $\mathbb{P}^1 \times \mathbb{P}^1 \subset \mathbb{P}^3$ ($j=0$) | $6B^a \ge 2^n$ | $(2, 4, 2, 4, 1)$ | $2^{246.68}$ | $+104.18\text{b}$ | $896\text{b}$ |
| Dickson Segre $(\mathbb{P}^1)^3 \subset \mathbb{P}^7$ ($j=0$) | $6B^a \ge 2^n$ | $(3, 3, 2, 4, 2)$ | $2^{247.92}$ | $+105.42\text{b}$ | $893\text{b}$ |

### Key Traps Exposed in `v3.5`
1. **2D-to-1D Pigeonhole Collapse:** Replacing $6B^a \ge 2^n$ by $6B^a \ge 2^{n/2}$ conflates the 1D circumradius $R_{\mathrm{circ}} = \sqrt{\ell/3}$ of the hexagonal Voronoi cell $\mathcal{V}(\pi)$ with its 2D cardinality $\ell \approx 2^n$, missing $1 - O(\ell^{-1/2})$ of $\mathbb{F}_\ell$.
2. **Split-Product $`|2\Theta_{\mathrm{prod}}|`$ Segre Degeneracy:** On $`(E^{g_0}, \Theta_{\mathrm{prod}})`$, Künneth factorization maps $`|2\Theta_{\mathrm{prod}}|`$ $`2^{g_0}:1`$ onto $`(\mathbb{P}^1)^{g_0}`$, erasing odd-odd invariants $`y_i y_j \in H^0(3\Theta_{\mathrm{prod}})^+ \setminus H^0(2\Theta_{\mathrm{prod}})^+`$. Level $`m_0 = 3`$ is required for $`d_{\mathrm{br}} = 2`$.
3. **Frey–Kani (2,2)-Gluing Obstruction:** On prime-order $`j = 0`$ curves (including `secp256k1`), odd Frobenius trace forces $`\mathrm{Frob}_p`$ to act as a 3-cycle on $`E[2]`$, whose $`\mathrm{GL}_2(\mathbb{F}_2)`$ centralizer $`\{1, \zeta_3, \zeta_3^2\}|_{E[2]}`$ rules out smooth $`\mathbb{F}_p`$-rational genus-2 self-gluings $`E \times E \to J(C)`$.
4. **Lower-Bound Scope (Remark 2.2):** All $b_{\mathrm{floor}}$ figures are unconditional *necessary conservation lower bounds*; Bézout fiber-degree multiplication ($d_{\mathrm{br}}^{a-1}$ in $W_{\min}$) and non-separable multi-block discrete-log Fourier evaluation remain open constructive barriers.

This paper was produced with the help of AI, specifically Gemini 4 Carbon. 

I take responsibility for the math and claims made within.

Special thanks again to Carbon, who refused to give up. <3
