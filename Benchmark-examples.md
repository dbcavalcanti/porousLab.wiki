# Benchmark Examples

To showcase the capabilities and practical use of the PorousLab framework, a set of solved example problems is included. These examples show how simulations can be configured, executed, and visualized for different physical processes and scenarios, while emphasizing key aspects of the framework such as its modular model definition, treatment of embedded discontinuities, and support for multiphysics coupling.

> Unit note: PorousLab does not enforce a unit system. The values below are meaningful only when a consistent set of units is adopted.

**Contents**

- [Strip footing bearing capacity](#strip-footing-bearing-capacity)
- [Stress changes along a fault in a pressurized reservoir](#stress-changes-along-a-fault-in-a-pressurized-reservoir)
- [Fluid flow through the foundation of a dam](#fluid-flow-through-the-foundation-of-a-dam)
- [Fluid injection into a single fracture](#fluid-injection-into-a-single-fracture)
- [McWhorter problem](#mcwhorter-problem)
- [Liakopoulos test](#liakopoulos-test)
- [References](#references)

---

## Strip footing bearing capacity

Script: [example_m_strip_footing.m](https://github.com/dbcavalcanti/porousLab/blob/main/examples/M/example_m_strip_footing.m)

This example is a good entry point if you want to become familiar with the mechanical workflow in PorousLab. It verifies the elastoplastic implementation with the classical strip-footing problem in plane strain, where a rigid footing applies a uniform vertical pressure over a finite width at the ground surface. The soil is assumed to be weightless, so the response is controlled mainly by the constitutive model, the applied load, and the prescribed boundary conditions.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/stripFooting_geom.svg" width="360" />
</p>

*Geometry and boundary conditions for the strip-footing problem.*

### Parameter tables

The tables below summarize the main quantities used to define the model, grouped by their role in the setup. This organization helps connect the physical description of the problem with the corresponding PorousLab objects, properties, and setup calls used in the script.

#### Model and mesh

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Domain width | `5.0 m` | `regularMesh` | `Lx` |
| Domain height | `5.0 m` | `regularMesh` | `Ly` |
| Elements along x | `30` | `regularMesh` | `nx` |
| Elements along y | `30` | `regularMesh` | `ny` |
| Base element type | `ISOQ4` | `regularMesh` | `elemType` |
| Mesh warp controls near the footing | `0.1, 0.92, 1.0, 0.7` | `regularMesh` | trailing warp arguments |
| Final interpolation | Quadratic elements | `convertToQuadraticMesh` | mesh conversion call |
| Integration order | `2` | `Model_M` | `mdl.intOrder` |

#### Material parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Constitutive law | `druckerPrager` | `PorousMedia` | `rock.mechanical` |
| Young modulus | `1.0e7 kPa` | `PorousMedia` | `rock.Young` |
| Poisson ratio | `0.48` | `PorousMedia` | `rock.nu` |
| Cohesion | `490.0 kPa` | `PorousMedia` | `rock.cohesion` |
| Friction angle | `20.0*pi/180 rad` | `PorousMedia` | `rock.frictionAngle` |
| Dilation angle | `20.0*pi/180 rad` | `PorousMedia` | `rock.dilationAngle` |
| Mohr-Coulomb matching mode | `planestrain` | `PorousMedia` | `rock.MCmatch` |

#### Boundary and loading parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Left boundary displacement | `[0.0, NaN]` | `Model_M` | `mdl.setDisplacementDirichletBCAtBorder('left', ...)` |
| Right boundary displacement | `[0.0, NaN]` | `Model_M` | `mdl.setDisplacementDirichletBCAtBorder('right', ...)` |
| Bottom boundary displacement | `[NaN, 0.0]` | `Model_M` | `mdl.setDisplacementDirichletBCAtBorder('bottom', ...)` |
| Footing load interval | `[0.0, 0.5] m` | `Model_M` | `mdl.addLoadAtBorder('top', 2, -Plim, [0.0, 0.5])` |
| Applied footing pressure | `-Plim`, computed from Prandtl's solution | `Model_M` | `mdl.addLoadAtBorder(...)` |

#### Analysis parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Solver | `GeneralizedDisplacement` | `Anl_NonlinearQuasiStatic` | constructor argument |
| Adaptive step control | `true` | `Anl_NonlinearQuasiStatic` | `anl.adjustStep` |
| Initial increment | `1.0` | `Anl_NonlinearQuasiStatic` | `anl.increment` |
| Maximum increment | `10.0` | `Anl_NonlinearQuasiStatic` | `anl.max_increment` |
| Maximum load ratio | `100.0` | `Anl_NonlinearQuasiStatic` | `anl.max_lratio` |
| Maximum number of steps | `300` | `Anl_NonlinearQuasiStatic` | `anl.max_step` |
| Maximum number of iterations | `300` | `Anl_NonlinearQuasiStatic` | `anl.max_iter` |
| Target number of iterations | `7` | `Anl_NonlinearQuasiStatic` | `anl.trg_iter` |
| Convergence tolerance | `1.0e-4` | `Anl_NonlinearQuasiStatic` | `anl.tol` |
| Monitored degree of freedom | top-left node, vertical dof `2` | `Anl_NonlinearQuasiStatic` | `anl.setPlotDof(ndId, 2)` |

### Step-by-step

1. Start by creating a mechanical model and generating the mesh. The domain is discretized with a regular quadrilateral mesh, which is then converted to quadratic elements. In this example, the mesh spacing is slightly warped so that the discretization becomes denser close to the footing, where stronger stress and strain gradients are expected. Finally, the nodes are resequenced before assembly to reduce matrix bandwidth and improve computational efficiency.

**Listing 1.1 - Model and mesh**

```matlab
%% MODEL
mdl = Model_M();
mdl.intOrder = 2;

%% MESH
[node, elem] = regularMesh(5.0, 5.0, 30, 30, [], [], 'ISOQ4', 0.1, 0.92, 1.0, 0.7);
[node, elem] = convertToQuadraticMesh(node, elem);
mdl.setMesh(node, elem);
mdl.resequenceNodes();
```

2. Define the material of the continuum. Here the soil is modeled with a Drucker-Prager elastoplastic law, which provides a smooth approximation of Mohr-Coulomb-type frictional behavior. In practical terms, this means the model can represent yielding governed by cohesion and friction while remaining convenient for nonlinear solution procedures. The script shown below assigns the stiffness and strength parameters directly to the `rock` object before attaching it to the model.

**Listing 1.2 - Material**

```matlab
%% MATERIALS
rock = PorousMedia('rock');
rock.mechanical    = 'druckerPrager';
rock.Young         = 1.0e+7;
rock.nu            = 0.48;
rock.cohesion      = 490.0;
rock.frictionAngle = 20.0*pi/180;
rock.dilationAngle = 20.0*pi/180;
rock.MCmatch       = "planestrain";

mdl.setMaterial(rock);
```

3. Apply the boundary conditions and define the footing load. The left and right boundaries are constrained in the horizontal direction, while the bottom boundary is constrained in the vertical direction. The load applied below the footing is taken from Prandtl's classical bearing-capacity solution. In the script, the limit pressure is obtained from the bearing-capacity factors

\begin{equation}
\begin{aligned}
N_q &= e^{\pi \tan \varphi} \tan^2\left(\frac{\pi}{4} + \frac{\varphi}{2}\right), \\
N_c &= \left(N_q - 1\right)\cot \varphi, \\
P_{\mathrm{lim}} &= c \, N_c,
\end{aligned}
\end{equation}

where $\varphi$ is the friction angle and $c$ is the cohesion. Once this value is computed, the corresponding uniform pressure is applied over the interval `0 <= x <= 0.5 m` at the top boundary.

**Listing 1.3 - Boundary and initial conditions**

```matlab
%% DIRICHLET BOUNDARY CONDITIONS
mdl.setDisplacementDirichletBCAtBorder('left',   [0.0, NaN]);
mdl.setDisplacementDirichletBCAtBorder('right',  [0.0, NaN]);
mdl.setDisplacementDirichletBCAtBorder('bottom', [NaN, 0.0]);

%% NEUMANN BOUNDARY CONDITIONS
Nq = exp(pi*tan(rock.frictionAngle)) * tan(pi/4 + rock.frictionAngle/2)^2;
Nc = (Nq - 1.0) * cot(rock.frictionAngle);
Plim = rock.cohesion * Nc;

mdl.addLoadAtBorder('top', 2, -Plim, [0.0, 0.5]);
```

4. Configure and run the nonlinear analysis. A quasi-static solution is performed with generalized displacement control, which is especially useful in problems that approach collapse because it helps the solver continue tracing the equilibrium path even after the structural stiffness starts to degrade. The monitored degree of freedom is the vertical displacement of the node closest to the top-left corner. After the solution is complete, the script plots both the load-displacement curve and the plastic strain magnitude so that the global response and the localized failure mechanism can be examined together.

**Listing 1.4 - Process and post-processing**

```matlab
%% PROCESS
anl = Anl_NonlinearQuasiStatic('GeneralizedDisplacement');
anl.adjustStep    = true;
anl.increment     = 1.0;
anl.max_increment = 10.0;
anl.max_lratio    = 100.0;
anl.max_step      = 300;
anl.max_iter      = 300;
anl.trg_iter      = 7;
anl.tol           = 1.0e-4;

ndId = mdl.closestNodeToPoint([0.0, 5.0]);
anl.setPlotDof(ndId, 2);
anl.run(mdl);

%% POST-PROCESS
anl.plotCurves();
mdl.plotField('PEMAG', [0.0, 0.01]);
```

### Results

The results illustrate two complementary aspects of the benchmark. The plastic strain magnitude reveals the expected failure mechanism beneath the footing, while the load-displacement curve shows the progressive approach to collapse. Taken together, these results confirm that the numerical solution converges to the limit pressure predicted by Prandtl's solution and that the elastoplastic response is being captured in a consistent and physically meaningful way.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/stripFooting_pemag_mc.svg" width="48%" />
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/stripFooting_result.svg" width="48%" />
</p>

*Strip footing results: plastic strain magnitude at the final step (left) and load-factor evolution with the monitored displacement (right).*

---

## Stress changes along a fault in a pressurized reservoir

Script: [example_m_pressurized_reservoir_fault.m](https://github.com/dbcavalcanti/porousLab/blob/main/examples/M/example_m_pressurized_reservoir_fault.m)

This benchmark assesses the stress changes caused by reservoir pressurization in the presence of a fault using the `M` physics. The model starts from an initial pore pressure `P0 = 35 MPa`, and a reservoir overpressure `Delta P = 20 MPa` is then applied.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/ex_pressurizedReservoir_fault_geom.svg" width="420" />
</p>

*Geometry and boundary conditions for the pressurized-reservoir fault problem.*

### Parameter tables

#### Model and mesh

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Domain width | `4000.0 m` | `regularMesh` | `Lx` |
| Domain height | `1000.0 m` | `regularMesh` | `Ly` |
| Elements along x | `60` | `regularMesh` | `nx` |
| Elements along y | `60` | `regularMesh` | `ny` |
| Base element type | `ISOQ4` | `regularMesh` | `elemType` |
| Mesh warp controls | `0.5, 0.7, 0.5, 0.8` | `regularMesh` | trailing warp arguments |
| External pore-pressure contribution | `true` | `Model_M` | `mdl.addPorePressure` |

#### Material parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Young modulus | `11868.0e6 Pa` | `PorousMedia` | `rock.Young` |
| Poisson ratio | `0.29` | `PorousMedia` | `rock.nu` |

#### Boundary and loading parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Left boundary displacement | `[0.0, NaN]` | `Model_M` | `mdl.setDisplacementDirichletBCAtBorder('left', ...)` |
| Right boundary displacement | `[0.0, NaN]` | `Model_M` | `mdl.setDisplacementDirichletBCAtBorder('right', ...)` |
| Bottom boundary displacement | `[NaN, 0.0]` | `Model_M` | `mdl.setDisplacementDirichletBCAtBorder('bottom', ...)` |
| Top compressive load | `-70.0e6 Pa` | `Model_M` | `mdl.addLoadAtBorder('top', 2, -70.0e6)` |
| Initial pore pressure | `35.0e6 Pa` | `Model_M` | `mdl.setPorePressureField(P)` |
| Reservoir pressure increment | `+20.0e6 Pa` | local pore-pressure vector | `P(reservoir == 1) = P0 + 20.0e6` |
| Reservoir layer bounds | `350.0 m <= y <= 650.0 m` | `isInsideRectangle` | rectangle corners |

#### Discontinuity parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Fault geometry | `[1711.325, 0.0]` to `[2288.675, 1000.0]` | `Discontinuity` | constructor polyline `Xd` |
| Cohesive law | `elastic` | `Discontinuity` | `fault.cohesiveLaw` |
| Normal stiffness | `1.0e15 Pa/m` | `Discontinuity` | `fault.normalStiffness` |
| Shear stiffness | `kn * (1 - 2*nu)/(2*(1 - nu))` | `Discontinuity` | `fault.shearStiffness` |
| Condensation of enriched dofs | `false` | `Model_M` | `mdl.condenseEnrDofs` |
| Symmetric SDA EFEM | `false` | `Model_M` | `mdl.symmetricSDAEFEM` |

#### Analysis parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Solver | `linear analysis` | `Anl_Linear` | constructor |
| Solution stages | in-situ initialization plus reservoir pressurization update | `Anl_Linear` | `anl.run(mdl)` |
| Displacement reset between stages | `true` | `Model_M` | `mdl.resetDisplacements()` |

### Step-by-step

1. Create the mechanical model, activate pore-pressure loading, and generate the structured mesh.

**Listing 2.1 - Model and mesh**

```matlab
%% MODEL
Lx = 4000.0;
Ly = 1000.0;

mdl = Model_M();
mdl.addPorePressure = true;

%% MESH
[node, elem] = regularMesh(Lx, Ly, 60, 60, [], [], 'ISOQ4', 0.5, 0.7, 0.5, 0.8);
mdl.setMesh(node, elem);
```

2. Define a linear elastic continuum.

**Listing 2.2 - Material**

```matlab
%% MATERIALS
rock = PorousMedia('rock');
rock.Young = 11868.0e+6;
rock.nu    = 0.29;

mdl.setMaterial(rock);
```

3. Impose displacement constraints, apply the top compressive load, and initialize the nodal pore-pressure field.

**Listing 2.3 - Boundary and initial conditions**

```matlab
%% BOUNDARY CONDITIONS
mdl.setDisplacementDirichletBCAtBorder('left',   [0.0, NaN]);
mdl.setDisplacementDirichletBCAtBorder('right',  [0.0, NaN]);
mdl.setDisplacementDirichletBCAtBorder('bottom', [NaN, 0.0]);

mdl.addLoadAtBorder('top', 2, -70.0e6);

P0 = 35.0e6;
P = P0 * ones(mdl.nnodes, 1);
mdl.setPorePressureField(P);
```

4. Define the fault as a pre-existing embedded discontinuity with elastic cohesive behavior and the EFEM options used in the paper.

**Listing 2.4 - Discontinuity**

```matlab
%% DISCONTINUITIES
Xd = [1711.325,    0.0;
      2288.675, 1000.0];
fault = Discontinuity(Xd, true);

fault.cohesiveLaw     = 'elastic';
fault.normalStiffness = 1.0e15;
fault.shearStiffness  = fault.normalStiffness * (1 - 2*rock.nu)/(2*(1 - rock.nu));

mdl.condenseEnrDofs  = false;
mdl.symmetricSDAEFEM = false;
mdl.addPreExistingDiscontinuities(fault);
```

5. Run a first linear analysis to recover the in-situ state, reset displacements, increase pressure only inside the reservoir layer, solve again, and post-process both continuum stresses and fault tractions.

**Listing 2.5 - Process**

```matlab
%% PROCESS
anl = Anl_Linear();
anl.run(mdl);

mdl.resetDisplacements();

tol = 1.0e-5;
reservoir = isInsideRectangle(mdl.NODE, [0.0 - tol, 350.0 - tol], [Lx + tol, 650.0 + tol]);
P(reservoir == 1) = P0 + 20.0e6;

mdl.setPorePressureField(P);
anl.run(mdl);
```

**Listing 2.6 - Post-processing**

```matlab
%% POST-PROCESS
mdl.plotFieldAlongSegment('Sy', [0.5*Lx, 0.0], [0.5*Lx, Ly], 100, 'y');
mdl.plotFieldAlongSegment('Sx', [0.5*Lx, 0.0], [0.5*Lx, Ly], 100, 'y');
mdl.plotFieldAlongDiscontinuiy('St', 1, 'y');
mdl.plotFieldAlongDiscontinuiy('Sn', 1, 'y');
```

### Results

The verification target is the elastic at-rest response for an isotropic medium with no lateral strain,

`sigma_h' = nu/(1 - nu) * sigma_v'`, `Delta sigma_h' = nu/(1 - nu) * Delta sigma_v'`, and `Delta sigma_v' = alpha * Delta p`.

The continuum effective stresses and the rotated cohesive tractions along the fault show excellent agreement with the analytical reference discussed in the paper.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/ex_pressurizedReservoir_Sy.svg" width="48%" />
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/ex_pressurizedReservoir_Sx.svg" width="48%" />
</p>
<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/ex_pressurizedReservoir_Sn_60.svg" width="48%" />
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/ex_pressurizedReservoir_St_60.svg" width="48%" />
</p>

*Pressurized reservoir results: vertical profiles of continuum effective stresses (top) and cohesive traction components along the fault (bottom).*

---

## Fluid flow through the foundation of a dam

Script: [example_h_fluid_flow_dam.m](https://github.com/dbcavalcanti/porousLab/blob/main/examples/H/example_h_fluid_flow_dam.m)

This benchmark solves steady single-phase seepage beneath a gravity dam with three configurations: intact foundation, a set of parallel fractures, and a random fracture network.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/ExDamGeometry.svg" width="420" />
</p>

*Geometry and boundary conditions for the dam-foundation flow example.*

### Parameter tables

#### Model and mesh

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Domain width | `24.0 m` | `regularMesh` | `Lx` |
| Domain height | `6.0 m` | `regularMesh` | `Ly` |
| Elements along x | `48` | `regularMesh` | `nx` |
| Elements along y | `12` | `regularMesh` | `ny` |
| Physics model | single-phase flow | `Model_H` | constructor |

#### Material parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Fluid instance | `water` | `Fluid` | constructor |
| Intrinsic permeability | `1.0194e-14 m2` | `PorousMedia` | `rock.K` |
| Porosity | `0.3` | `PorousMedia` | `rock.phi` |

#### Boundary and loading parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Left top pressure | `120.0e3 Pa` on `[0.0, 8.0] m` | `Model_H` | `mdl.setPressureDirichletBCAtBorder('top', 120.0e3, [0.0, 8.0])` |
| Right top pressure | `60.0e3 Pa` on `[12.0, 24.0] m` | `Model_H` | `mdl.setPressureDirichletBCAtBorder('top', 60.0e3, [12.0, 24.0])` |

#### Discontinuity parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Random-number seed | `123` with `twister` generator | `rng` | seed setup call |
| Parallel-fracture angle | `-pi/4.0 rad` | `generateParallelFractures` | angle argument |
| Parallel-fracture spacing | `1.0 m` | `generateParallelFractures` | spacing argument |
| Random-fracture count | `20` | `generateRandomFractures` | `nFractures` argument |
| Random-fracture minimum length | `1.0 m` | `generateRandomFractures` | minimum-length argument |
| Random-fracture seed | `12345` | `generateRandomFractures` | `'Seed'` option |
| Fracture fluid | `water` | `Discontinuity` | `fractures(i).liquidFluid` |
| Initial aperture | `1.0e-4 m` | `Discontinuity` | `fractures(i).initialAperture` |

#### Analysis parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Solver | `linear analysis` | `Anl_Linear` | constructor |
| Solution type | steady-state seepage | `Anl_Linear` | `anl.run(mdl)` |
| Field output | pore-pressure field | `Model_H` | `mdl.plotField('Pressure')` |
| Sampling line for profile | from `[0.0, 3.0]` to `[24.0, 3.0]` | `Model_H` | `mdl.plotFieldAlongSegment(...)` |
| Number of sampling points | `500` | `Model_H` | `mdl.plotFieldAlongSegment(..., 500, 'x')` |

### Step-by-step

1. Create the single-phase flow model and generate the structured mesh.

**Listing 3.1 - Model and mesh**

```matlab
%% MODEL
Lx = 24.0;
Ly = 6.0;

mdl = Model_H();

%% MESH
[node, elem] = regularMesh(Lx, Ly, 48, 12);
mdl.setMesh(node, elem);
```

2. Define the fluid and the porous medium.

**Listing 3.2 - Material**

```matlab
%% MATERIALS
water = Fluid('water');

rock = PorousMedia('rock');
rock.K   = 1.0194e-14;
rock.phi = 0.3;

mdl.setMaterial(rock, water);
```

3. Prescribe the pore pressure associated with the water table on the top boundary; all other boundaries remain no-flow.

**Listing 3.3 - Boundary and initial conditions**

```matlab
%% BOUNDARY CONDITIONS
mdl.setPressureDirichletBCAtBorder('top', 120.0e3, [0.0, 8.0]);
mdl.setPressureDirichletBCAtBorder('top',  60.0e3, [12.0, 24.0]);
```

4. Generate either a parallel or a random discontinuity set, assign the fracture aperture, and add the discontinuities to the model.

**Listing 3.4 - Discontinuities**

```matlab
%% DISCONTINUITIES
rng(123, 'twister');

FractureDataDamFoundation = generateParallelFractures(Lx, Ly, -pi/4.0, 1.0);
% FractureDataDamFoundation = generateRandomFractures(Lx, Ly, 20, 1.0, 'Seed', 12345);

nd = length(FractureDataDamFoundation);
fractures(1, nd) = Discontinuity();
for i = 1:nd
    fractures(i) = Discontinuity(FractureDataDamFoundation{i}, true);
end

for i = 1:nd
    fractures(i).liquidFluid = water;
    fractures(i).initialAperture = 1e-4;
end

mdl.addPreExistingDiscontinuities(fractures);
```

5. Run a linear analysis to obtain the steady state and post-process the pressure field and the pressure profile along the segment at `y = 3 m`.

**Listing 3.5 - Process and post-processing**

```matlab
%% PROCESS
anl = Anl_Linear();
anl.run(mdl);

%% POST-PROCESS
mdl.plotField('Pressure');
mdl.plotFieldAlongSegment('Pressure', [0.0, 3.0], [24.0, 3.0], 500, 'x');
```

### Results

For the intact case, the solution matches the structured-grid finite-difference reference. For the fractured case with parallel discontinuities, the results agree with the interface-element solution reported by Segura and Carol. The random network is included as an additional capability example.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/ex_dam_pressurefield.svg" width="48%" />
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/ex_dam_pressureprofile.svg" width="48%" />
</p>
<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/ex_dam_pressurefield_fract_parallel1.svg" width="48%" />
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/ex_dam_pressureprofile_fract_parallel1.svg" width="48%" />
</p>
<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/ex_dam_pressurefield_fract_random.svg" width="48%" />
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/ex_dam_pressureprofile_fract_random.svg" width="48%" />
</p>

*Dam-foundation results: intact domain (top), parallel fractures (middle), and random fractures (bottom). Left: pore-pressure field. Right: horizontal profile at `y = 3 m`.*

---

## Fluid injection into a single fracture

Source: the workflow below follows the benchmark listings documented in `docs/wiki/pp_porousLab/2_body.tex`, since no standalone Wijesinghe example is currently available under `examples/` in this checkout.

This benchmark follows the semi-analytical problem proposed by Wijesinghe for fluid injection into a single fracture embedded in an elastic porous medium. The example uses the `HM` physics and updates the fracture aperture during the transient stage.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/ex_wijesinghe_geometry.svg" width="380" />
</p>

*Geometry and boundary conditions for the Wijesinghe problem.*

### Parameter tables

#### Model and mesh

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Domain width | `25.0 m` | `regularMesh` | `Lx` |
| Domain height | `1.0 m` | `regularMesh` | `Ly` |
| Elements along x | `50` | `regularMesh` | `nx` |
| Elements along y | `21` | `regularMesh` | `ny` |
| Base element type | `ISOQ4` | `regularMesh` | `elemType` |
| Mesh warp controls | `0.0, 0.8, 0.5, 0.95` | `regularMesh` | trailing warp arguments |
| Physics model | hydro-mechanical | `Model_HM` | constructor |

#### Material parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Fluid instance | `water` | `Fluid` | constructor |
| Intrinsic permeability | `1.0e-21 m2` | `PorousMedia` | `rock.K` |
| Porosity | `0.001` | `PorousMedia` | `rock.phi` |
| Young modulus | `60.0e9 Pa` | `PorousMedia` | `rock.Young` |
| Poisson ratio | `0.0` | `PorousMedia` | `rock.nu` |

#### Boundary and loading parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Bottom boundary displacement | `[0.0, 0.0]` | `Model_HM` | `mdl.setDisplacementDirichletBCAtBorder('bottom', ...)` |
| Left boundary displacement | `[0.0, NaN]` | `Model_HM` | `mdl.setDisplacementDirichletBCAtBorder('left', ...)` |
| Right boundary displacement | `[0.0, NaN]` | `Model_HM` | `mdl.setDisplacementDirichletBCAtBorder('right', ...)` |
| Top compressive load | `-50.0e6 Pa` | `Model_HM` | `mdl.addLoadAtBorder('top', 2, -50.0e6)` |
| Initial domain pressure | `11.0e6 Pa` | `Model_HM` | `mdl.setPressureDirichletBCAtDomain(11.0e6)` |
| Injection pressure at fracture mouth | `11.9e6 Pa` | `Model_HM` | `mdl.setPressureDirichletBCAtNode(i, 11.9e6)` |
| Right boundary pressure in stage 2 | `11.0e6 Pa` | `Model_HM` | `mdl.setPressureDirichletBCAtBorder('right', 11.0e6)` |

#### Discontinuity parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Fracture geometry | horizontal segment from `[0.0, 0.5]` to `[25.0, 0.5]` | `Discontinuity` | constructor polyline `Xd` |
| Cohesive law | `elastic` | `Discontinuity` | `fracture.cohesiveLaw` |
| Shear stiffness | `100.0e9 Pa/m` | `Discontinuity` | `fracture.shearStiffness` |
| Normal stiffness | `100.0e9 Pa/m` | `Discontinuity` | `fracture.normalStiffness` |
| Initial aperture | `1.0e-5 m` | `Discontinuity` | `fracture.initialAperture` |
| Fracture fluid | `water` | `Discontinuity` | `fracture.fluid` |
| Aperture update during transient stage | `true` | `Model_HM` | `mdl.setUpdateAperture(true)` |

#### Analysis parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Solver | Newton transient analysis | `Anl_Transient` | constructor argument |
| Stage 1 time range | `ti = 0.0`, `dt = 1.0`, `tf = 1.0` | `Anl_Transient` | `anl.setUpTransientSolver(0.0, 1.0, 1.0)` |
| Stage 2 time range | `ti = 0.0`, `dt = 0.01`, `tf = 500.0` | `Anl_Transient` | `anl.setUpTransientSolver(...)` |
| Stage 2 adaptive-step limits | `dtmax = 1.0`, `dtmin = 0.0001`, `adaptStep = true` | `Anl_Transient` | `anl.setUpTransientSolver(..., 1.0, 0.0001, true)` |

### Step-by-step

1. Create the hydro-mechanical model and generate a structured mesh with refinement toward the embedded fracture.

**Listing 4.1 - Model and mesh**

```matlab
%% MODEL
mdl = Model_HM();

%% MESH
[node, elem] = regularMesh(25.0, 1.0, 50, 21, [], [], 'ISOQ4', 0.0, 0.8, 0.5, 0.95);
mdl.setMesh(node, elem);
```

2. Define the fluid and the elastic porous medium.

**Listing 4.2 - Material**

```matlab
%% MATERIALS
water = Fluid('water');

rock = PorousMedia('rock');
rock.K     = 1.0e-21;
rock.phi   = 0.001;
rock.Young = 60.0e+9;
rock.nu    = 0.0;

mdl.setMaterial(rock, water);
```

3. Fix the base, constrain the lateral boundaries in the normal direction, apply the top traction, and initialize the pore-pressure field.

**Listing 4.3 - Boundary conditions**

```matlab
%% BOUNDARY AND INITIAL CONDITIONS
mdl.setDisplacementDirichletBCAtBorder('bottom', [0.0, 0.0]);
mdl.setDisplacementDirichletBCAtBorder('left',   [0.0, NaN]);
mdl.setDisplacementDirichletBCAtBorder('right',  [0.0, NaN]);

mdl.addLoadAtBorder('top', 2, -50.0e6);
mdl.setPressureDirichletBCAtDomain(11.0e6);
```

4. Insert the horizontal fracture as a pre-existing discontinuity and assign its hydraulic and mechanical properties.

**Listing 4.4 - Discontinuity**

```matlab
%% DISCONTINUITY
Xd = [ 0.0, 0.5;
      25.0, 0.5];
fracture = Discontinuity(Xd, true);

fracture.cohesiveLaw     = 'elastic';
fracture.shearStiffness  = 100.0e9;
fracture.normalStiffness = 100.0e9;
fracture.initialAperture = 1.0e-5;
fracture.fluid           = water;

mdl.addPreExistingDiscontinuities(fracture);
```

5. Run the problem in two stages: first initialize the in-situ state, then reset the pressure boundary conditions, impose injection at the left fracture mouth, allow aperture updates, and advance the transient response.

**Listing 4.5 - Process**

```matlab
%% PROCESS
anl = Anl_Transient("Newton");

anl.setUpTransientSolver(0.0, 1.0, 1.0);
anl.run(mdl);

mdl.resetPressureDirichletBC();
for i = 1:mdl.nnodes
    if mdl.NODE(i,1) < 1.0e-12 && abs(mdl.NODE(i,2) - 0.5) < 0.03
        mdl.setPressureDirichletBCAtNode(i, 11.9e6);
    end
end
mdl.setPressureDirichletBCAtBorder('right', 11.0e6);
mdl.updateDirichletBC();

mdl.setUpdateAperture(true);

anl.setUpTransientSolver(0.0, 0.01, 500.0, 1.0, 0.0001, true);
anl.run(mdl);
```

**Listing 4.6 - Post-processing**

```matlab
%% POST-PROCESS
mdl.plotFieldAlongDiscontinuiy('Aperture', 1, 'x');
mdl.plotFieldAlongDiscontinuiy('Pressure', 1, 'x');
```

### Results

At `t = 500 s`, both the pore-pressure profile and the aperture evolution along the fracture agree well with the semi-analytical solution reported by Wijesinghe.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/ex_wijesinghe_pressure_500s.svg" width="48%" />
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/ex_wijesinghe_aperture_500s.svg" width="48%" />
</p>

*Wijesinghe benchmark results at `t = 500 s`: pore pressure along the fracture (left) and fracture aperture (right).*

---

## McWhorter problem

Script: [example_h2_mcwhorter.m](https://github.com/dbcavalcanti/porousLab/blob/main/examples/H2/example_h2_mcwhorter.m)

This benchmark verifies the two-phase formulation with the McWhorter-Sunada infiltration problem. The formulation uses liquid and gas pore pressures as primary variables, so the boundary saturation data from the literature are imposed through the capillary-pressure relation.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/mcwhorter_geom.svg" width="440" />
</p>

*Geometry and boundary conditions for the McWhorter-Sunada problem.*

### Parameter tables

#### Model and mesh

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Domain width | `2.6 m` | `regularMesh` | `Lx` |
| Domain height | `0.5 m` | `regularMesh` | `Ly` |
| Elements along x | `100` | `regularMesh` | `nx` |
| Elements along y | `1` | `regularMesh` | `ny` |
| Physics model | two-phase flow | `Model_H2` | constructor |

#### Material parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Water instance | `water` | `Fluid` | constructor |
| Gas viscosity | `0.005 Pa s` | `Fluid` | `gas.mu` |
| Intrinsic permeability | `1.0e-10 m2` | `PorousMedia` | `rock.K` |
| Porosity | `0.15` | `PorousMedia` | `rock.phi` |
| Residual liquid saturation | `0.02` | `PorousMedia` | `rock.Slr` |
| Residual gas saturation | `0.001` | `PorousMedia` | `rock.Sgr` |
| Gas-entry pressure | `5.0e3 Pa` | `PorousMedia` | `rock.Pb` |
| Brooks-Corey lambda | `3.0` | `PorousMedia` | `rock.lambda` |
| Liquid relative permeability law | `BrooksCorey` | `PorousMedia` | `rock.liqRelPermeability` |
| Gas relative permeability law | `BrooksCorey` | `PorousMedia` | `rock.gasRelPermeability` |
| Capillary pressure law | `BrooksCorey` | `PorousMedia` | `rock.capillaryPressure` |

#### Boundary and initial parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Capillary-pressure helper law | `pc(Sl)` from Brooks-Corey relation | local function handle | `pc = @(Sl) ...` |
| Left gas pressure | `1.0e5 Pa` | `Model_H2` | `mdl.setGasPressureDirichletBCAtBorder('left', 1.0e5)` |
| Left liquid saturation target | `0.8`, imposed through `p_l = p_g - pc(0.8)` | `Model_H2` | `mdl.setPressureDirichletBCAtBorder('left', 1.0e5 - pc(0.8))` |
| Initial gas pressure | `1.0e5 Pa` | `Model_H2` | `mdl.setInitialGasPressureAtDomain(1.0e5)` |
| Initial liquid saturation target | `0.05`, imposed through `p_l = p_g - pc(0.05)` | `Model_H2` | `mdl.setInitialPressureAtDomain(1.0e5 - pc(0.05))` |

#### Analysis parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Solver | Newton transient analysis | `Anl_Transient` | constructor argument |
| Time range | `ti = 1.0e-3`, `dt = 1.0e-3`, `tf = 1.0e3` | `Anl_Transient` | `anl.setUpTransientSolver(...)` |
| Adaptive-step limits | `dtmax = 5.0`, `dtmin = 1.0e-7`, `adaptStep = true` | `Anl_Transient` | `anl.setUpTransientSolver(..., 5.0, 1.0e-7, true)` |

### Step-by-step

1. Create the two-phase flow model and generate the structured mesh.

**Listing 5.1 - Model and mesh**

```matlab
%% MODEL
mdl = Model_H2();

%% MESH
[node, elem] = regularMesh(2.6, 0.5, 100, 1);
mdl.setMesh(node, elem);
```

2. Define water, gas, and the porous medium with Brooks-Corey relative permeabilities and capillary pressure.

**Listing 5.2 - Material**

```matlab
%% MATERIALS
water = Fluid('water');
gas   = Fluid('gas');
gas.mu = 0.005;

rock = PorousMedia('rock');
rock.K                  = 1.0e-10;
rock.phi                = 0.15;
rock.Slr                = 0.02;
rock.Sgr                = 0.001;
rock.Pb                 = 5.0e+3;
rock.lambda             = 3.0;
rock.liqRelPermeability = 'BrooksCorey';
rock.gasRelPermeability = 'BrooksCorey';
rock.capillaryPressure  = 'BrooksCorey';

mdl.setMaterial(rock, water, gas);
```

3. Convert the target saturation data into liquid pressure using the capillary-pressure law, then apply the left boundary and initial conditions.

**Listing 5.3 - Boundary and initial conditions**

```matlab
%% BOUNDARY AND INITIAL CONDITIONS
pc = @(Sl) (rock.Pb * ((Sl - rock.Slr)/(1.0 - rock.Slr - rock.Sgr))^(-1/rock.lambda));

mdl.setPressureDirichletBCAtBorder('left', 1.0e5 - pc(0.8));
mdl.setGasPressureDirichletBCAtBorder('left', 1.0e5);

mdl.setInitialPressureAtDomain(1.0e5 - pc(0.05));
mdl.setInitialGasPressureAtDomain(1.0e5);
```

4. Run a transient Newton solve with adaptive time stepping and post-process the saturation profile along the bottom boundary.

**Listing 5.4 - Process and post-processing**

```matlab
%% PROCESS
anl = Anl_Transient("Newton");
anl.setUpTransientSolver(1.0e-3, 1.0e-3, 1.0e3, 5.0, 1.0e-7, true);
anl.run(mdl);

%% POST-PROCESS
mdl.plotField('CapillaryPressure');
mdl.plotFieldAlongSegment('LiquidSaturation', [0.0, 0.0], [2.6, 0.0], 500, 'x');
```

### Results

The liquid-saturation profile at `t = 1000 s` reproduces the semi-analytical reference solution used in the paper, including the sharp advancing front highlighted in the zoomed view.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/mcwhorter_liqsat.svg" width="48%" />
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/mcwhorter_liqsat_zoom.svg" width="48%" />
</p>

*McWhorter benchmark results at `t = 1000 s`: full liquid-saturation profile (left) and zoom near the advancing front (right).*

---

## Liakopoulos test

Script: [example_h2m_liakopoulos.m](https://github.com/dbcavalcanti/porousLab/blob/main/examples/H2M/example_h2m_liakopoulos.m)

This benchmark verifies the coupled two-phase flow and deformation implementation with the Liakopoulos vertical column test. Gravity is activated, and the porous medium uses the Liakopoulos capillary-pressure and liquid relative-permeability laws.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/liakopoulos_geom.svg" width="260" />
</p>

*Geometry and boundary conditions for the Liakopoulos test.*

### Parameter tables

#### Model and mesh

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Domain width | `0.1 m` | `regularMesh` | `Lx` |
| Domain height | `1.0 m` | `regularMesh` | `Ly` |
| Elements along x | `1` | `regularMesh` | `nx` |
| Elements along y | `100` | `regularMesh` | `ny` |
| Gravity activation | `true` | `Model_H2M` | `mdl.gravityOn` |

#### Material parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Water bulk modulus surrogate | `1.0e25` | `Fluid` | `water.K` |
| Gas type | ideal gas | `IdealGas` | constructor |
| Gas viscosity | `1.8e-5 Pa s` | `IdealGas` | `gas.mu` |
| Gas molar mass | `0.028949 kg mol^-1` | `IdealGas` | `gas.M` |
| Gas temperature | `300 K` | `IdealGas` | `gas.T` |
| Intrinsic permeability | `4.5e-13 m2` | `PorousMedia` | `rock.K` |
| Porosity | `0.2975` | `PorousMedia` | `rock.phi` |
| Solid bulk modulus | `1.0e25 Pa` | `PorousMedia` | `rock.Ks` |
| Residual liquid saturation | `0.2` | `PorousMedia` | `rock.Slr` |
| Lambda | `3.0` | `PorousMedia` | `rock.lambda` |
| Young modulus | `1.3e6 Pa` | `PorousMedia` | `rock.Young` |
| Poisson ratio | `0.4` | `PorousMedia` | `rock.nu` |
| Density | `2000.0 kg/m3` | `PorousMedia` | `rock.rho` |
| Liquid relative permeability law | `Liakopoulos` | `PorousMedia` | `rock.liqRelPermeability` |
| Gas relative permeability law | `BrooksCorey` | `PorousMedia` | `rock.gasRelPermeability` |
| Capillary pressure law | `Liakopoulos` | `PorousMedia` | `rock.capillaryPressure` |
| Minimum gas relative permeability | `1.0e-4` | `PorousMedia` | `rock.setMinGasRelPermeability(1.0e-4)` |

#### Boundary and initial parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Bottom boundary displacement | `[NaN, 0.0]` | `Model_H2M` | `mdl.setDisplacementDirichletBCAtBorder('bottom', ...)` |
| Left boundary displacement | `[0.0, NaN]` | `Model_H2M` | `mdl.setDisplacementDirichletBCAtBorder('left', ...)` |
| Right boundary displacement | `[0.0, NaN]` | `Model_H2M` | `mdl.setDisplacementDirichletBCAtBorder('right', ...)` |
| Bottom liquid pressure | `101225.0 Pa` | `Model_H2M` | `mdl.setPressureDirichletBCAtBorder('bottom', 101225.0)` |
| Initial liquid pressure | `101225.0 Pa` | `Model_H2M` | `mdl.setInitialPressureAtDomain(101225.0)` |
| Top gas pressure | `101325.0 Pa` | `Model_H2M` | `mdl.setGasPressureDirichletBCAtBorder('top', 101325.0)` |
| Bottom gas pressure | `101325.0 Pa` | `Model_H2M` | `mdl.setGasPressureDirichletBCAtBorder('bottom', 101325.0)` |
| Initial gas pressure | `101325.0 Pa` | `Model_H2M` | `mdl.setInitialGasPressureAtDomain(101325.0)` |
| Initial stress tensor | `[101325; 101325; 0.0; 0.0] Pa` | integration point state | `elem.intPoint(i).stressOld` |

#### Analysis parameters

| Parameter | Value | Object class | Object field / setup API |
| --- | --- | --- | --- |
| Solver | Newton transient analysis | `Anl_Transient` | constructor argument |
| Time range | `ti = 1.0e-2`, `dt = 1.0e-2`, `tf = 3.0e2` | `Anl_Transient` | `anl.setUpTransientSolver(...)` |
| Adaptive-step limits | `dtmax = 60.0`, `dtmin = 1.0e-4`, `adaptStep = true` | `Anl_Transient` | `anl.setUpTransientSolver(..., 60.0, 1.0e-4, true)` |
| Linear-system scaling | `true` | `Anl_Transient` | `anl.setScaleLinearSystem(true)` |
| Maximum Newton iterations | `15` | `Anl_Transient` | `anl.maxIter` |

### Step-by-step

1. Create the coupled `H2M` model, activate gravity, and discretize the vertical column with a structured mesh.

**Listing 6.1 - Model and mesh**

```matlab
%% MODEL
Lx = 0.1;
Ly = 1.0;

mdl = Model_H2M();
mdl.gravityOn = true;

%% MESH
[node, elem] = regularMesh(Lx, Ly, 1, 100);
mdl.setMesh(node, elem);
```

2. Define the nearly incompressible water, the ideal gas, and the porous medium with Liakopoulos and Brooks-Corey laws.

**Listing 6.2 - Material**

```matlab
%% MATERIALS
water = Fluid('water');
water.K = 1.0e+25;

gas = IdealGas('gas');
gas.mu = 1.8e-5;
gas.M  = 0.028949;
gas.T  = 300;

rock = PorousMedia('rock');
rock.K                  = 4.5e-13;
rock.phi                = 0.2975;
rock.Ks                 = 1.0e+25;
rock.Slr                = 0.2;
rock.lambda             = 3.0;
rock.Young              = 1.3e+6;
rock.nu                 = 0.4;
rock.rho                = 2000.0;
rock.liqRelPermeability = 'Liakopoulos';
rock.gasRelPermeability = 'BrooksCorey';
rock.capillaryPressure  = 'Liakopoulos';
rock.setMinGasRelPermeability(1.0e-4);

mdl.setMaterial(rock, water, gas);
```

3. Apply displacement, liquid-pressure, and gas-pressure boundary conditions. Then call `preComputations()` before assigning the initial stress state at each integration point.

**Listing 6.3 - Boundary and initial conditions**

```matlab
%% BOUNDARY AND INITIAL CONDITIONS
mdl.setDisplacementDirichletBCAtBorder('bottom', [NaN, 0.0]);
mdl.setDisplacementDirichletBCAtBorder('left',   [0.0, NaN]);
mdl.setDisplacementDirichletBCAtBorder('right',  [0.0, NaN]);

mdl.setPressureDirichletBCAtBorder('bottom', 101225.0);
mdl.setInitialPressureAtDomain(101225.0);

mdl.setGasPressureDirichletBCAtBorder('top',    101325.0);
mdl.setGasPressureDirichletBCAtBorder('bottom', 101325.0);
mdl.setInitialGasPressureAtDomain(101325.0);

mdl.preComputations();
for el = 1:mdl.nelem
    elem = mdl.element(el).type;
    for i = 1:elem.nIntPoints
        elem.intPoint(i).stressOld = [101325; 101325; 0.0; 0.0];
    end
end
```

4. Run the transient Newton solve, scale the linear system, and extract profiles along the vertical centerline for the key fields used in the paper.

**Listing 6.4 - Process and post-processing**

```matlab
%% PROCESS
anl = Anl_Transient("Newton");
anl.setUpTransientSolver(1.0e-2, 1.0e-2, 3.0e2, 60.0, 1.0e-4, true);
anl.setScaleLinearSystem(true);
anl.maxIter = 15;
anl.run(mdl);

%% POST-PROCESS
Xi = [Lx/2.0, 0.0];
Xf = [Lx/2.0, Ly];
mdl.plotFieldAlongSegment('LiquidPressure', Xi, Xf, 500, 'x');
mdl.plotFieldAlongSegment('CapillaryPressure', Xi, Xf, 500, 'x');
mdl.plotFieldAlongSegment('GasPressure', Xi, Xf, 500, 'x');
mdl.plotFieldAlongSegment('LiquidSaturation', Xi, Xf, 500, 'x');
mdl.plotFieldAlongSegment('Uy', Xi, Xf, 500, 'x');
```

### Results

The benchmark compares PorousLab with OGS-6 at selected times. The capillary pressure, gas pressure, liquid saturation, and vertical displacement profiles show close agreement over the full height of the column.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/liakopoulos_pc.svg" width="48%" />
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/liakopoulos_pg.svg" width="48%" />
</p>
<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/liakopoulos_sl.svg" width="48%" />
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/liakopoulos_uy.svg" width="48%" />
</p>

*Liakopoulos benchmark results: capillary pressure and gas pressure (top), liquid saturation and vertical displacement (bottom).*

---

## References

1. de Souza Neto, E. A., Peric, D., and Owen, D. R. J. *Computational Methods for Plasticity: Theory and Applications*. John Wiley & Sons, 2011.
2. Fjaer, E., Holt, R. M., Horsrud, P., and Raaen, A. M. *Petroleum Related Rock Mechanics*. Elsevier, 2008.
3. Novikov, A. V., Shokrollahzadeh Behbahani, S., Voskov, D., Hajibeygi, H., and Jansen, J. D. "Benchmarking Analytical and Numerical Simulation of Induced Fault Slip." *57th U.S. Rock Mechanics/Geomechanics Symposium*, ARMA-2023-0695, 2023. https://doi.org/10.56952/ARMA-2023-0695
4. Smith, G. D. *Numerical Solution of Partial Differential Equations: Finite Difference Methods*. Oxford University Press, 1985.
5. Segura, J. M., and Carol, I. "On zero-thickness interface elements for diffusion problems." *International Journal for Numerical and Analytical Methods in Geomechanics* 28(9), 947-962, 2004. https://doi.org/10.1002/nag.358
6. Wijesinghe, A. M. *Exact similarity solution for coupled deformation and fluid flow in discrete fractures*. Lawrence Livermore National Laboratory, 1986.
7. Watanabe, N., Wang, W., Taron, J., Gorke, U. J., and Kolditz, O. "Lower-dimensional interface elements with local enrichment: application to coupled hydro-mechanical problems in discretely fractured porous media." *International Journal for Numerical Methods in Engineering* 90(8), 1010-1034, 2012.
8. McWhorter, D. B., and Sunada, D. K. "Exact integral solutions for two-phase flow." *Water Resources Research* 26(3), 399-413, 1990.
9. Fucik, J. "Exact and semi-analytical solutions of immiscible two-phase flow equations in porous media." 2021. https://mmg.fjfi.cvut.cz/~fucik/index.php?page=exact
10. Grunwald, N., Lehmann, C., Massmann, J., Naumov, D., Kolditz, O., and Nagel, T. "Non-isothermal two-phase flow in deformable porous media: systematic open-source implementation and verification procedure." *Geomechanics and Geophysics for Geo-Energy and Geo-Resources* 8(3), 2022. https://doi.org/10.1007/s40948-022-00394-2
