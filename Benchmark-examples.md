**List of benchmark problems**

- [Single-phase fluid flow](#single-phase-fluid-flow)
  - [Cell of a naturally fractured reservoir](#cell-of-a-naturally-fractured-reservoir)
- [Two-phase fluid flow](#two-phase-fluid-flow)
  - [McWhorter](#McWhorter)
  - [Buckley-Leverett](#buckley-leverett)
  - [Kueper and Frind](#kueper-and-frind)
- [Mechanical](#Mechanical)
  - [Elastoplastic pressurized cylinder](#elastoplastic-pressurized-cylinder)
- [Hydro Mechanical](#hydro-mechanical)

---
# Single-phase fluid flow

## Cell of a naturally fractured reservoir

[This](https://github.com/dbcavalcanti/porousLab/blob/main/benchmarks/H/Example_FracturedReservoirCell.m) example solves a cell of 200 x 200 m of a naturally fractured reservoir submitted to a pressure gradient.

The 23 fractures are incorporated using the embedded finite element formulation.

The result below corresponds to the pressure field at the time 127 s.

<p align="center">
<img src="https://github.com/dbcavalcanti/porousLab/blob/main/figures/Ex_FracturedCellFluidFlow.png"  width="400"/>
</p>

### Reference

1. Mejia, C., Roehl, D., Rueda, J., & Quevedo, R. (2021). A new approach for modeling three-dimensional fractured reservoirs with embedded complex fracture networks. Computers and Geotechnics, 130, 103928.

---
# Two-phase fluid flow

## McWhorter

🚨 **Important:** In progress.

[This](https://github.com/dbcavalcanti/porousLab/blob/main/benchmarks/H2/Example_McWhorterPcPg.m) problem is used to validate the two-phase flow formulation. McWhorter's problem is a capillary pressure-driven benchmark example for two-phase flow in porous media.

🚨 _TODO_: Add figure 

<p align="center">
<img src="https://github.com/dbcavalcanti/porousLab/blob/add-wiki-figures/figures/McWhorterScheme.png"  width="450"/>
</p>

**Material parameters**

| Parameter                                            | Symbol               | Value             |
|------------------------------------------------------|----------------------|-------------------|
| Porosity                                             | $\phi$               | 0.3               |
| Intrinsic permeability ($m^2$)                       | $k$                  | 1e-10             |
| Residual saturation of liquid phase                  | $s_{l}^{res}$        | 0.0               |
| Residual saturation of gas phase                     | $s_{g}^{res}$        | 0.0               |
| Dynamic viscosity of the liquid phase ($Pa \cdot s$) | $\mu_l$              | 1e-3              |
| Dynamic viscosity of the gas phase ($Pa \cdot s$)    | $\mu_l$              | 1e-3              |
| Brooks and Corey entry pressure ($Pa$)               | $p_{b}$              | 5e3               |
| Brooks and Corey curve fitting parameter             | $\lambda$            | 2                 |

**Problem parameters**

| Parameter                                           | Symbol               | Value             |
|-----------------------------------------------------|----------------------|-------------------|
| Initial capillary pressure ($Pa$)                   | $p_c (t=0)$          | 5e4               |
| Initial gas pressure ($Pa$)                         | $p_g (t=0)$          | 0                 |
| Left boundary capillary pressure ($Pa$)             | $p_c (x=0)$          | 5e3               |
| Left boundary gas pressure ($Pa$)                   | $p_g (x=0)$          | 2e5               |

🚨 _TODO_: Add result   

<p align="center">
<img src="https://github.com/dbcavalcanti/porousLab/blob/add-wiki-figures/figures/McWhorterResult.png"  width="450"/>
</p>

### Reference

1. McWhorter, D. B., & Sunada, D. K. (1990). Exact integral solutions for two-phase flow. Water Resources Research, 26(3), 399–413. https://doi.org/10.1029/WR026i003p00399

## Buckley-Leverett

Coming soon...

## Kueper and Frind

[This](https://github.com/dbcavalcanti/porousLab/blob/main/benchmarks/H2/Example_CO2InjectionPcPg.m) example

### Reference

1. Islam, M., Huerta, N., & Dilmore, R. (2020). Effect of Computational schemes on coupled flow and geo-mechanical modeling of CO2 leakage through a compromised well. Computation, 8(4), 98.

---

# Mechanical

## Elastoplastic pressurized cylinder

[This](https://github.com/dbcavalcanti/porousLab/blob/main/benchmarks/M/Example_PressurizedCylinder.m) problem is used to validate the elastoplastic constitutive material model.

<p align="center">
<img src="https://github.com/user-attachments/assets/c8693628-2e62-4aee-856a-c0eb09313624" />
</p>

Due to symmetry a quarter of the domain is used.

The material parameters are

| Parameter                                      | Symbol               | Value  |
|-----------------------------------------------|----------------------|--------|
| Elastic modulus (MPa)                         | $E$                  | 210000 |
| Poisson's ratio                               | $\nu$                | 0.3    |
| Yield stress in uniaxial tension state (MPa) | $\sigma_y^p$         | 240    |
| Reference strain                              | $\varepsilon_{ref}$  | 0.0001 |
| Cylinder inner radius (m)                     | $a$                  | 0.1    |
| Cylinder outer radius (m)                     | $b$                  | 0.2    |

A cylindrical arc length control is adopted to obtain the Load vs. Displacement response of the cylinder. The displacement evaluated is the internal radial displacement in the inner edge of the cylinder.

<p align="center">
<img src="https://github.com/dbcavalcanti/porousLab/blob/main/benchmarks/M/Example_PressurizedCylinder_Result.png" />
</p>

### Reference

1. Hill, R. (1998). The mathematical theory of plasticity (Vol. 11). Oxford University Press.
2. Souza Neto, E. A., Peric, D., & Owen, D. R. (2011). Computational methods for plasticity: theory and applications. John Wiley & Sons.

---

# Hydro Mechanical

---
