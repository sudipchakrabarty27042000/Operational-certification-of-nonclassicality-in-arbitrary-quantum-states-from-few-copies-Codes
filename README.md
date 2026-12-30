# Operational certification of nonclassicality in arbitrary quantum states from few copies

Code accompanying the manuscript *Operational certification of nonclassicality in arbitrary quantum states from few copies* by Sudip Chakrabarty, Bivas Mallick, Ananda G. Maity and A. S. Majumdar.

One self-contained Jupyter notebook, `wigner_negativity_moments_reproduction.ipynb`, reproduces every number, table and figure of the Letter, its End Matter and the Supplemental Material (SM). All functions are defined inside the notebook and no data files are needed. The notebook in this repository is stored fully executed, so every output and figure can be read without running it.

## Quick start

```bash
git clone <this repository>
cd wigner-moments-certification
pip install -r requirements.txt
jupyter notebook wigner_negativity_moments_reproduction.ipynb
```

The first code cell also installs the required packages (NumPy, SciPy, mpmath, QuTiP, Matplotlib) if they are missing. The second code cell holds a single switch.

| `QUICK` | What it does | Run time (2 CPU cores) |
|---|---|---|
| `True` | Fewer repetitions and lower orders, for a fast end-to-end check | about 20 minutes |
| `False` (default) | Reproduces the published numbers | about 5 hours |

Results are written to `data/*.json` and the figures to `figs/*.pdf`, with the file names used in the manuscript. The stored run used Python 3.13, NumPy 2.5, SciPy 1.18, mpmath 1.3, QuTiP 5.4 and Matplotlib 3.11. Figures use the TeX Gyre Termes font when it is installed and otherwise fall back to a Times-like serif font. Every figure cell ends with an automatic check that no legend box covers a plotted point.

## Conventions

Quadratures are x = (a + a†)/√2 and p = (a − a†)/(√2 i) with ħ = 1, so the vacuum has W = exp(−x² − p²)/π. The Wigner moments are wₙ = ∫ Wⁿ dx dp. The interferometer of Theorem 1 measures the parity biases sₙ = n πⁿ⁻¹ wₙ. All certificates use confidence 1 − δ = 0.95 and report the smallest total number of copies for which at least 90% of simulated experiments certify.

Every strategy is charged for every copy it uses. A k-copy shot of the interferometer counts as k copies. Homodyne tomography and Haar-random shadows estimate w₂ and w₃ from separate sets of single-copy snapshots, and both sets are counted.

## Contents of the notebook

| Section | Result in the paper |
|---|---|
| 1 | Core functions: polynomial Wigner kernel, exact moments by Gauss-Hermite quadrature, exact moments of noisy cat states |
| 2 | Theorem 1 verified with an explicit Helmert interferometer in Fock space (agreement to 10⁻¹⁵, SM C) |
| 3 | Fig. 1(a) and SM Table I: exact detection sets of the LP, LC and Hankel hierarchies for λ\|0⟩⟨0\| + (1 − λ)\|1⟩⟨1\|, at 150 digits (SM D) |
| 4 | Fig. 1(b): detection sets up to n = 20 for the noisy even cat state with α = 2 (SM D) |
| 5 | SM Fig. 1: detection rates on random Hilbert-Schmidt states with cutoffs N = 1, …, 8 (SM D) |
| 6 | Gaussian value of L₄, the monotone M₄, loss (including a state for which loss switches on the L₄ test), readout errors, and L₄ of a single photon after Gaussian channels (SM E, G) |
| 7 | Fig. 4(c), Proposition 2, SM G: finite-copy Γ₃ and H₂ certificates, sufficient budget, false-certification rates |
| 8 | Fig. 4(a, b), SM H: interferometer, displaced-parity tomography and Haar shadows for ρ₀.₂ and a noisy odd cat with α = 1, the bias check of the tomography estimator, and the unbiasedness check of the shadows |
| 9 | Table I, SM G: non-adaptive displaced-parity search versus an unknown displacement |
| 9b | Fig. 4(d), Table I, SM G and SM Table III: calibrated and model-free adaptive strategies versus the moment certificate, for noisy cat states up to n̄ = 144 |
| 9c | Fig. 4(a, b), Fig. 2, SM H: unbiased homodyne tomography with pattern functions, simulated and as a leading-order estimate |
| 10 | Fig. 2, SM H and SM Table VII: energy scaling for noisy odd cat states |
| 11 | SM G and SM Table IV: Fock states \|0⟩, …, \|10⟩ |
| 12 | SM G: imperfect mode overlap (permanent model, exact thresholds); Table II: heralded sources with the exact power of the allocation |
| 12b | SM G and SM Table V: detector efficiency required by the certificates |
| 13 | SM Fig. 3 and SM Table VIII: cost of Haar-shadow certification versus Fock truncation, against the interferometer |
| 14 | Fig. 3, Table I, SM I: Fock-fidelity witnesses and Bochner (characteristic-function) certificates under unknown squeezing and phase |
| 15 | SM Fig. 2 and SM E: L, L₄, L₆ for N00N and photon-added coherent states |
| 16 | All figures of the Letter, the End Matter and the SM |

## Reference values (full mode)

| Quantity | Value |
|---|---|
| Hankel thresholds λₙ, mixed Fock state, n = 1, …, 5 | 0.30923, 0.41919, 0.45271, 0.46816, 0.47678 |
| Hankel threshold, n = 20 / n = 40 | 0.49719 / 0.49909 (exact boundary 1/2) |
| Hankel threshold, noisy even cat, n = 20 | 0.99597 (exact boundary 0.99966) |
| Copies to estimate Γ₃ to 20%, ρ₀.₂ / odd cat α = 1 | interferometer 1.3×10⁴ / 1.8×10³, shadows 1.8×10⁴ / 4.6×10³, homodyne 1.8×10⁴ / 9.1×10³, tomography 1.1×10⁵ / 5×10⁴ |
| Copies to estimate Γ₃ to 20%, odd cats n̄ = 1.3 to 25 | interferometer about 2×10³, tomography 4.8×10⁴ to 3.5×10⁵ (25-fold to 184-fold) |
| Moment certificate, ρ₀.₂ / odd cat α = 4 | 2.5×10⁴ / 4.4×10³ copies |
| Point search, r_u = 10, ρ₀.₂ / odd cat | 1.5×10⁵ / 1.8×10⁵ copies |
| Point search, r_u = 20, ρ₀.₂ / odd cat | 5.6×10⁵ / 8.3×10⁵ copies (22 and 190 times the moment certificate) |
| Bochner certificate, ρ₀.₂ (known frame) | 1.0×10⁵ copies, fails from 3 dB of squeezing |
| Bochner certificate, odd cat, phase-robust | 8.9×10⁴ copies |
| Mode overlap below which false certificates are possible | V < 0.483 (Γ₃) and V < 0.477 (L₄), i.e. visibilities below 0.233 |
| Calibrated targeted test, unknown frame, ρ₀.₂ / cat α = 4 | 165 to 256 / 476 to 534 copies |
| Model-free scan and test, cats at n̄ = 1.3 / 16 / 144 | 850 / 3.9×10³ / 2.6×10⁴ copies (moments: about 4×10³) |
| Model-free scan restricted to s ≤ 2.2, cat at n̄ = 144 | 1.8×10⁵ copies |
| Homodyne tomography, 20% error, cats n̄ = 1.3 to 25 (leading-order estimate) | 1.4×10³ to 7.9×10³ copies |
| Heralded ρ₀.₁, 679 two-copy and 553 three-copy shots | exact power 0.900 |
| Efficiency needed by the Γ₃ certificate, ρ₀.₂ | η > 0.864 |

Monte Carlo budgets can differ between machines, typically by 10 to 25%, because tiny floating-point differences change the random path of the budget searches. The numbers in the manuscript are those of the run stored in this repository.

## License

MIT, see `LICENSE`.
