# Competing Chirality and Alignment Generate Active Turbulence

Source data for selected figures from simulations of a two-dimensional active mixture with two oppositely rotating polar species. The simulations explore how intrinsic rotation and alignment affect segregation, vortex formation and velocity fluctuations.

## Data guide

The 68 whitespace-separated text files are grouped by manuscript figure. Ω denotes the magnitude of the intrinsic rotation frequency and v₀ the self-propulsion speed. In the filename patterns below, `*` stands for the varying part of the name.

| Folder | Files | Contents |
| --- | ---: | --- |
| [fig_1](fig_1/) | 8 | Density differences and streamline fields |
| [fig_2](fig_2/) | 12 | Snapshots at four combinations of Ω and v₀ |
| [fig_4](fig_4/) | 26 | Segregation, fluctuations, polar order, length scales and flow statistics |
| [fig_5](fig_5/) | 14 | Kinetic energy spectra, transfers and fluxes |
| [fig_6](fig_6/) | 8 | Scaling exponent ratios and hyperflatness |

This collection has no dedicated files for Figure 3, panel 4e or panels 5c–d. The Figure 2 folder covers only the parameter combinations listed below.

## Figures 1 and 2 · Spatial fields

Each snapshot contains 262,144 rows on a 512 × 512 grid. Columns 1 and 2 give the grid indices x and y, both starting at 1. The x index varies fastest.

| Filename contains | Remaining columns |
| --- | --- |
| `density` | 3 — local density difference Δρ = ρ₊ − ρ₋ |
| `vorticity` | 3 — scalar vorticity |
| `streamline` | 3 and 4 — paired field values for the streamline plot. The files have no header identifying their representation. |

For Figure 1a, pair `fig1a_density.dat` with `fig1a_streamline.dat`. For Figure 1b, match the suffixes `active_tur`, `coherent_flock` and `homogeneous` across the density and streamline files.

For Figure 2, match files by `_om_<Ω>_v_<v₀>.dat`. Both Ω = 0.01 and 0.05 are available at v₀ = 0.5 and 1.0.

## Figure 4 · Collective order and flow statistics

| Panel and file | Columns in order |
| --- | --- |
| 4a · `fig4a.dat` | Ω, then three pairs of segregation order parameter and error. The caption lists v₀ = 1.0, 0.5 and 0.1. The file does not label the pair order. |
| 4b · `fig4b_*.dat` | Mean subcell particle number per species, standard deviation. The suffix gives Ω. |
| 4c · `fig4c_<Ω>.dat` | Wavenumber k, density structure factor Sρ(k) |
| 4c inset · `fig4c_inset.dat` | Ω, peak wavenumber, error. See the data note below. |
| 4d · `fig4d_*.dat` | Ω, mean polar order, error. The suffix gives v₀. |
| 4f · `fig4f.dat` | Ω, then length and error pairs for velocity, density, density difference and vorticity, respectively |
| 4g · `fig4g_*.dat` | Normalized Okubo–Weiss parameter Λ/Λrms, probability density. The suffix gives Ω. |
| 4h · `fig4h_red.dat` | Ω, effective Reynolds number |
| 4h · `fig4h_blue.dat` | Ω, skewness of the Okubo–Weiss parameter |

**Data note.** At Ω = 0.3 in [the inset table](fig_4/fig4c_inset.dat), the error field reads `0 .0000004`. Treat this uncertainty as unverified. To load only Ω and peak wavenumber, use `np.loadtxt("fig_4/fig4c_inset.dat", usecols=(0, 1))`. The two curves in panel 4h also have different Ω grids. Use each file’s own first column.

## Figures 5 and 6 · Spectra and velocity statistics

The seven Ω values are 0.05, 0.08, 0.1, 0.2, 0.3, 0.4 and 0.5.

| Panel and file | Columns in order |
| --- | --- |
| 5a · `fig5a_<Ω>.dat` | k, shell-averaged kinetic energy spectrum E(k) |
| 5b · `fig5b_<Ω>.dat` | k, shell-averaged energy transfer, energy flux ΠE, shell-averaged enstrophy transfer, enstrophy flux ΠZ |
| 6a · [fig6a.dat](fig_6/fig6a.dat) | Ω, moment order p, exponent ratio βₚ, lower error, upper error |
| 6b · `fig6b_<Ω>.dat` | Normalized separation r/L, hyperflatness F₄ = S₄/S₂² |

For panel 5b, plot column 3 against column 1. For panel 6a, the fit interval endpoints were varied to estimate the range of βₚ. Subtract column 4 from column 3 for the lower bound and add column 5 to column 3 for the upper bound.

## Example · Plot Figure 6b

Run this example from the repository root with NumPy and Matplotlib installed. The first line of each Figure 6b file is an uncommented header.

```python
from pathlib import Path
import numpy as np
import matplotlib.pyplot as plt

for path in sorted(Path("fig_6").glob("fig6b_*.dat")):
    omega = path.stem.split("_")[-1]
    r, f4 = np.loadtxt(path, skiprows=1, unpack=True)
    plt.loglog(r, f4, label=f"Ω = {omega}")

plt.axhline(3, color="gray", linestyle="--", label="Gaussian value")
plt.xlabel("r/L")
plt.ylabel("F₄")
plt.legend()
plt.tight_layout()
plt.show()
```

## Citation

If you use these data, please cite *Competing Chirality and Alignment Generate Active Turbulence* and link to the repository commit or release used in your analysis.
