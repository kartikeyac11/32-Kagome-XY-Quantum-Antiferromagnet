# 32 - Kagome XY Quantum Antiferromagnet

## Overview
**Simulation and analysis of the 2D XY Quantum Antiferromagnet on the Kagome lattice**. Studies the frustrated quantum spin liquid state arising from the geometry of the Kagome lattice using mean-field theory, Abrikosov fermion decomposition, and tight-binding band structure analysis.

## Files
| File | Description |
|------|-------------|
| `kagome_xy_simulation.py` | Main simulation script (~17 KB) |
| `free_energy_analysis.py` | Free energy analysis (~11 KB) |
| `kagome_xy_report.tex` | Full LaTeX report (~35 KB) |
| `kagome_xy_report.pdf` | Compiled PDF (~8.4 MB) |
| `*.png` | Band structure, DOS, Dirac points, dispersion (3D and contours), lattice |

## Physics

### Model
**XY Hamiltonian on the Kagome Lattice:**
```
H = J Σ_{⟨ij⟩} (S^x_i S^x_j + S^y_i S^y_j)
```
with antiferromagnetic coupling J > 0 and the highly frustrated Kagome geometry.

### Method: Abrikosov Fermion Decomposition
Decomposes spin operators into fermionic spinons:
```
S^+_i = f^†_{i↑} f_{i↓},   S^-_i = f^†_{i↓} f_{i↑}
```
treating the constraint `Σ_σ f^†_{iσ} f_{iσ} = 1` at mean-field level.

### Tight-Binding Model
- 3-site unit cell on triangular Bravais lattice
- Nearest-neighbor hopping `t` on Kagome bonds
- Band structure reveals **3 bands**: 2 dispersive + 1 flat band

### Key Result: U(1) Dirac Spin Liquid
The band structure shows **Dirac points** at the K and K' high-symmetry points of the Brillouin zone, indicating a U(1) Dirac Spin Liquid ground state — a quantum spin liquid with emergent Dirac fermions.

### Brillouin Zone Points
| Point | Location | Physics |
|-------|----------|---------|
| Γ | (0, 0) | Zone center |
| K | (4π/3a, 0) | Dirac point |
| K' | (-4π/3a, 0) | Dirac point |
| M | (π/a, π/√3a) | Saddle point |

## Outputs
| Output | Description |
|--------|-------------|
| Band structure | E(k) along Γ-K-M-Γ path |
| Density of states | DOS showing Dirac linear dispersion |
| Dirac point analysis | Energy gap/closing at K points |
| 3D dispersion | Surface plot of bands over Brillouin zone |
| Lattice structure | Kagome unit cell and Bravais vectors |

## Dependencies
- `numpy`
- `scipy`
- `matplotlib`

## Usage
```bash
python kagome_xy_simulation.py
python free_energy_analysis.py
```
