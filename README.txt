# Soil Water Infiltration Modelling — 1D Richards Equation Solver

A Python-based 1D soil infiltration model incorporating rainfall boundary conditions, water retention curve fitting, and numerical solvers based on the Campbell and van Genuchten models.

This code formed the computational core of the Master's thesis:
> **"The Assessment of Water Retention of Microaggregated Soil with the Effect of Rainfall"**
> Abdullah Rumi Shishir — M.Sc. Environmental Science, University of Koblenz-Landau, Germany (2021)

---

## Overview

This project simulates soil water dynamics in a 1D soil profile by solving the Richards equation numerically. It combines:

- **Water retention curve fitting** using multiple pedotransfer models
- **Infiltration simulation** driven by real annual precipitation data
- **Numerical solvers** including the Thomas algorithm (tridiagonal matrix solver) and Newton-Raphson iteration

The model was applied to microaggregated and sandy soil samples using rainfall data from Belo Horizonte, Brazil, and was extended to simulate annual soil water dynamics (8760 hours) under varying initial saturation conditions.

---

## Scientific Background

### Water Retention Models
The fitting module supports the following models (Bittelli et al., 2015):

| # | Model |
|---|-------|
| 1 | Campbell |
| 2 | van Genuchten |
| 3 | van Genuchten (m = 1 – 1/n restriction) |
| 4 | Ippisch–van Genuchten |
| 5 | Campbell–Ippisch–van Genuchten |

The **Campbell model** was selected for this research as it provides the parameters required for downstream infiltration simulation:
- **Θs** — saturated volumetric water content
- **Ψe** — air entry potential
- **b** — shape parameter

### Infiltration Solvers
Three numerical solvers are available for the 1D Richards equation:

| # | Solver |
|---|--------|
| 1 | Cell-Centered Finite Volume |
| 2 | Matric Potential with Newton-Raphson |
| 3 | Matric Flux Potential with Newton-Raphson |

**Solver 2 (Matric Potential with Newton-Raphson)** was used in this work because it allowed direct modification of the mass balance equation to incorporate a precipitation source term.

### Rainfall Integration
The standard program was extended by adding a **precipitation source term** to the mass balance equation, converting rainfall input from mm/day to kg/m²s:

```
1 mm/day = 1 / (3600 × 24) kg/m²s
```

Annual rainfall data (Belo Horizonte, Brazil) was sourced from [Climate-data.org](https://en.climate-data.org/).

### Thomas Algorithm
The solver uses the **Thomas algorithm** — a computationally efficient tridiagonal matrix solver that reduces complexity from O(n³) to O(n). It consists of a forward elimination sweep followed by backward substitution, widely used for its numerical accuracy in PDE-based simulations.

---

## Repository Structure

```
├── PSP_infiltration1D.py       # Main infiltration simulation script (modified with rainfall term)
├── water_retention_fitting.py  # Curve fitting module for soil water retention data
├── rainfall_data/
│   └── belo_horizonte_rain.csv # Annual precipitation input data
├── soil_data/
│   └── sample_WRC.csv          # Example water retention curve measurements
├── outputs/
│   └── figures/                # Simulation output plots
└── README.md
```

---

## Getting Started

### Requirements

```bash
pip install numpy scipy matplotlib pandas
```

### 1. Fit the Water Retention Curve

```bash
python water_retention_fitting.py
```

The program will prompt you to:
- Select a model (e.g., `1` for Campbell)
- Provide your water potential and volumetric water content data with standard deviations

**Output:** Fitted curve plot + parameters (Θs, Ψe, b)

### 2. Run the Infiltration Simulation

```bash
python PSP_infiltration1D.py
```

The program will prompt you to select:
- **Model**: e.g., `1` for Campbell
- **Solver**: e.g., `2` for Matric Potential with Newton-Raphson
- **Initial degree of saturation**: tested at `0.2`, `0.4`, and `0.95`
- **Lower boundary condition**: `free drainage`
- **Simulation duration**: `8760` hours (1 year)

**Output:** Time-resolved plots of soil water content and infiltration rates within the soil profile.

---

## Key Parameters Used in This Study

| Parameter | Value |
|---|---|
| Soil types | Microaggregated soil, Sandy soil |
| Rainfall source | Belo Horizonte, Brazil (Climate-data.org) |
| Simulation duration | 8760 hours (1 year) |
| Lower boundary | Free drainage |
| Initial saturation (Θ₀) | 0.2, 0.4, 0.95 |
| Model | Campbell |
| Solver | Matric Potential with Newton-Raphson |

---

## Reference

Bittelli, M., Campbell, G. S., & Tomei, F. (2015). *Soil Physics with Python: Transport in the Soil-Plant-Atmosphere System*. Oxford University Press.

Climate-data.org. (n.d.). *Climate: Belo Horizonte*. Retrieved from https://en.climate-data.org/

---

## Author

**Abdullah Rumi Shishir**
M.Sc. Environmental Science — University of Koblenz-Landau, Germany
Supervised by: Prof. Dr. Eva Kröner (Forschungszentrum Jülich)
📧 rumishishir2@gmail.com

---

## License

This code was developed for academic research purposes. If you use or adapt this work, please cite the thesis and the original Bittelli et al. (2015) framework.
