# Benchmark Examples

To showcase the capabilities and practical use of the PorousLab framework, a set of solved example problems is included. These examples show how simulations can be configured, executed, and visualized for different physical processes and scenarios, while emphasizing key aspects of the framework such as its modular model definition, treatment of embedded discontinuities, and support for multiphysics coupling.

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


### Step-by-step

**01)** Start by creating a mechanical model and generating the mesh. The domain is discretized with a regular quadrilateral mesh, which is then converted to quadratic elements. In this example, the mesh spacing is slightly warped so that the discretization becomes denser close to the footing, where stronger stress and strain gradients are expected. Finally, the nodes are resequenced before assembly to reduce matrix bandwidth and improve computational efficiency.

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

**02)** Define the material of the continuum. Here the soil is modeled with a Drucker-Prager elastoplastic law, which provides a smooth approximation of Mohr-Coulomb-type frictional behavior. In practical terms, this means the model can represent yielding governed by cohesion and friction while remaining convenient for nonlinear solution procedures. The script shown below assigns the stiffness and strength parameters directly to the `rock` object before attaching it to the model. To use the Mohr-Coulomb plasticity model, the user should use `rock.mechanical = 'mohrCoulomb'`. For these two elastoplastic models, alternative return mapping algorithms are available. They correspond to the implementations presented in Souza Neto et al. [1]. To use them, the user should set `rock.stressIntAlgorithm = ’alternative’`.

#### Material parameters
> Unit note: PorousLab does not enforce a unit system. The values below are meaningful only when a consistent set of units is adopted.

| Parameter | Value | Unit | Object class | Object field|
| --- | --- | --- | --- | --- |
| Constitutive law | `druckerPrager`| - | `PorousMedia` | `mechanical` |
| Young modulus | 1.0e7 | kPa | `PorousMedia` | `Young` |
| Poisson ratio | 0.48 | - | `PorousMedia` | `nu` |
| Cohesion | 490.0 | kPa | `PorousMedia` | `cohesion` |
| Friction angle | 20.0| º | `PorousMedia` | `frictionAngle` |
| Dilation angle | 20.0 | º | `PorousMedia` | `dilationAngle` |
| Mohr-Coulomb matching mode | `planestrain`| -  | `PorousMedia` | `MCmatch` |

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

**03)** Apply the boundary conditions and define the footing load. The left and right boundaries are constrained in the horizontal direction, while the bottom boundary is constrained in the vertical direction. The load applied below the footing is taken from Prandtl's classical bearing-capacity solution. In the script, the limit pressure is obtained from the bearing-capacity factors

$$
\begin{aligned}
N_q &= e^{\pi \tan \varphi} \tan^2\left(\frac{\pi}{4} + \frac{\varphi}{2}\right), \\
N_c &= \left(N_q - 1\right)\cot \varphi, \\
P_{\mathrm{lim}} &= c \, N_c
\end{aligned}
$$

where $\varphi$ is the friction angle and $c$ is the cohesion. Once this value is computed, the corresponding uniform pressure is applied over the interval `0 <= x <= 0.5 m` at the top boundary.

**Listing 1.3 - Boundary and initial conditions**
> Unit note: PorousLab does not enforce a unit system. The values below are meaningful only when a consistent set of units is adopted.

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

**04)** Configure and run the nonlinear analysis. A quasi-static solution is performed with generalized displacement control, which is especially useful in problems that approach collapse because it helps the solver continue tracing the equilibrium path even after the structural stiffness starts to degrade. The monitored degree of freedom is the vertical displacement of the node closest to the top-left corner. After the solution is complete, the script plots both the load-displacement curve and the plastic strain magnitude so that the global response and the localized failure mechanism can be examined together.

**Listing 1.4 - Process and post-processing**

#### Analysis parameters

| Parameter | Value | 
| --- | --- | 
| Solver | `GeneralizedDisplacement` |
| Adaptive step control | `true` | 
| Initial increment | 1.0 | 
| Maximum increment | 10.0 | 
| Maximum load ratio | 100.0 | 
| Maximum number of steps | 300 |
| Maximum number of iterations | 300 | 
| Target number of iterations | 7 | 
| Convergence tolerance | 1.0e-4 | 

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

The results illustrate two complementary aspects of the benchmark. The plastic strain magnitude reveals the expected failure mechanism beneath the footing, while the load-displacement curve shows the progressive approach to collapse.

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

### Step-by-step

**01)** Start by creating the mechanical model and activating the pore-pressure contribution. The domain is discretized with linear quadrilateral elements, which provide the background mesh for the continuum. The fault itself will be introduced later as an embedded discontinuity, so it does not need to be represented explicitly in the mesh.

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

**02)** Define the continuum material. In this benchmark the surrounding rock is modeled as a linear elastic medium, so only the elastic stiffness parameters need to be assigned.

#### Material parameters
> Unit note: PorousLab does not enforce a unit system. The values below are meaningful only when a consistent set of units is adopted.

| Parameter | Value | Unit | Object class | Object field |
| --- | --- | --- | --- | --- |
| Young modulus | 11868.0e6 | Pa | `PorousMedia` | `Young` |
| Poisson ratio | 0.29 | - | `PorousMedia` | `nu` |

**Listing 2.2 - Material**

```matlab
%% MATERIALS
rock = PorousMedia('rock');
rock.Young = 11868.0e+6;
rock.nu    = 0.29;

mdl.setMaterial(rock);
```

**03)** Apply the boundary conditions and initialize the pore-pressure field. The lateral boundaries are restrained in the horizontal direction, the bottom boundary is restrained in the vertical direction, and a compressive traction is applied at the top boundary. Before the reservoir is pressurized, the whole domain starts from a uniform pore pressure `P0 = 35 MPa`.

**Listing 2.3 - Boundary and initial conditions**
> Unit note: PorousLab does not enforce a unit system. The values below are meaningful only when a consistent set of units is adopted.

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

**04)** Insert the fault as a pre-existing discontinuity. The fault line is defined from its end points, then an elastic cohesive behavior is assigned to the discontinuity. The model options shown below also define how the embedded formulation treats the enriched degrees of freedom.

#### Discontinuity parameters
> Unit note: PorousLab does not enforce a unit system. The values below are meaningful only when a consistent set of units is adopted.

| Parameter | Value | Unit | Object class | Object field |
| --- | --- | --- | --- | --- |
| Cohesive law | `elastic` | - | `Discontinuity` | `cohesiveLaw` |
| Normal stiffness | 1.0e15 | Pa/m | `Discontinuity` | `normalStiffness` |
| Shear stiffness | `kn * (1 - 2*nu)/(2*(1 - nu))` | Pa/m | `Discontinuity` | `shearStiffness` |
| Condensation of enriched dofs | `false` | - | `Model_M` | `condenseEnrDofs` |
| Symmetric SDA EFEM | `false` | - | `Model_M` | `symmetricSDAEFEM` |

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

**05)** Solve the problem in two stages. First, run a linear analysis to recover the initial in-situ state. Then reset the displacements, identify the reservoir layer, increase the pore pressure only inside that region, and solve again. The post-processing stage then extracts the stress profiles in the continuum and the traction components along the fault.

#### Analysis parameters

| Parameter | Value |
| --- | --- |
| Solver | `linear analysis` |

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

### Step-by-step

**01)** Start by creating the single-phase flow model and generating the mesh. The foundation is discretized with a structured quadrilateral mesh, which makes it easy to compare the intact case with the fractured configurations considered later in the example.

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

**02)** Define the material model. Because this is a single-phase seepage problem, the setup requires a fluid object together with the porous-medium properties that control the hydraulic response of the continuum.

#### Material parameters
> Unit note: PorousLab does not enforce a unit system. The values below are meaningful only when a consistent set of units is adopted.

| Parameter | Value | Unit | Object class | Object field |
| --- | --- | --- | --- | --- |
| Intrinsic permeability | 1.0194e-14 | m2 | `PorousMedia` | `K` |
| Porosity | 0.3 | - | `PorousMedia` | `phi` |

**Listing 3.2 - Material**

```matlab
%% MATERIALS
water = Fluid('water');

rock = PorousMedia('rock');
rock.K   = 1.0194e-14;
rock.phi = 0.3;

mdl.setMaterial(rock, water);
```

**03)** Prescribe the hydraulic boundary conditions. The pore pressure associated with the upstream and downstream water levels is applied on two segments of the top boundary, while all other boundaries remain no-flow.

**Listing 3.3 - Boundary and initial conditions**
> Unit note: PorousLab does not enforce a unit system. The values below are meaningful only when a consistent set of units is adopted.

```matlab
%% BOUNDARY CONDITIONS
mdl.setPressureDirichletBCAtBorder('top', 120.0e3, [0.0, 8.0]);
mdl.setPressureDirichletBCAtBorder('top',  60.0e3, [12.0, 24.0]);
```

**04)** Add discontinuities if you want to simulate fractured configurations. The script shown below uses `generateParallelFractures`, while the commented line illustrates how to switch to a random set. Once the geometries are created, each discontinuity receives the hydraulic properties required for flow inside the fracture.

#### Discontinuity parameters
> Unit note: PorousLab does not enforce a unit system. The values below are meaningful only when a consistent set of units is adopted.

| Parameter | Value | Unit | Object class | Object field |
| --- | --- | --- | --- | --- |
| Liquid fluid | `water` | - | `Discontinuity` | `liquidFluid` |
| Initial aperture | 1.0e-4 | m | `Discontinuity` | `initialAperture` |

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

**05)** Run a linear analysis to obtain the steady-state response. After the solution is complete, the example plots the pore-pressure field and extracts a horizontal profile along the segment at `y = 3 m`.

#### Analysis parameters

| Parameter | Value |
| --- | --- |
| Solver | `linear analysis` |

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

### Step-by-step

**01)** Start by creating the hydro-mechanical model and generating the mesh. The mesh is slightly refined toward the embedded fracture so that the pressure and aperture fields can be represented more clearly along the discontinuity.

**Listing 4.1 - Model and mesh**

```matlab
%% MODEL
mdl = Model_HM();

%% MESH
[node, elem] = regularMesh(25.0, 1.0, 50, 21, [], [], 'ISOQ4', 0.0, 0.8, 0.5, 0.95);
mdl.setMesh(node, elem);
```

**02)** Define the material model. In this benchmark the fluid is water, while the surrounding porous medium is modeled as a linear elastic solid with very low intrinsic permeability.

#### Material parameters
> Unit note: PorousLab does not enforce a unit system. The values below are meaningful only when a consistent set of units is adopted.

| Parameter | Value | Unit | Object class | Object field |
| --- | --- | --- | --- | --- |
| Intrinsic permeability | 1.0e-21 | m2 | `PorousMedia` | `K` |
| Porosity | 0.001 | - | `PorousMedia` | `phi` |
| Young modulus | 60.0e9 | Pa | `PorousMedia` | `Young` |
| Poisson ratio | 0.0 | - | `PorousMedia` | `nu` |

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

**03)** Apply the mechanical and hydraulic boundary conditions. The base is fixed, the lateral boundaries are restrained in the normal direction, a compressive traction is applied at the top boundary, and the domain is initialized with a uniform pore pressure.

**Listing 4.3 - Boundary conditions**
> Unit note: PorousLab does not enforce a unit system. The values below are meaningful only when a consistent set of units is adopted.

```matlab
%% BOUNDARY AND INITIAL CONDITIONS
mdl.setDisplacementDirichletBCAtBorder('bottom', [0.0, 0.0]);
mdl.setDisplacementDirichletBCAtBorder('left',   [0.0, NaN]);
mdl.setDisplacementDirichletBCAtBorder('right',  [0.0, NaN]);

mdl.addLoadAtBorder('top', 2, -50.0e6);
mdl.setPressureDirichletBCAtDomain(11.0e6);
```

**04)** Insert the horizontal fracture as a pre-existing discontinuity and assign its hydraulic and mechanical properties. This is the key ingredient of the benchmark, since both the pore-pressure profile and the fracture aperture will be evaluated directly along this embedded discontinuity.

#### Discontinuity parameters
> Unit note: PorousLab does not enforce a unit system. The values below are meaningful only when a consistent set of units is adopted.

| Parameter | Value | Unit | Object class | Object field |
| --- | --- | --- | --- | --- |
| Cohesive law | `elastic` | - | `Discontinuity` | `cohesiveLaw` |
| Shear stiffness | 100.0e9 | Pa/m | `Discontinuity` | `shearStiffness` |
| Normal stiffness | 100.0e9 | Pa/m | `Discontinuity` | `normalStiffness` |
| Initial aperture | 1.0e-5 | m | `Discontinuity` | `initialAperture` |
| Fluid | `water` | - | `Discontinuity` | `fluid` |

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

**05)** Run the problem in two stages. First, initialize the in-situ state. Then reset the hydraulic boundary conditions, impose injection at the left fracture mouth, allow the fracture aperture to update, and advance the transient solution until `t = 500 s`.

#### Analysis parameters

| Parameter | Value |
| --- | --- |
| Solver | `Newton` |
| Stage 1 time range | `ti = 0.0`, `dt = 1.0`, `tf = 1.0` |
| Stage 2 time range | `ti = 0.0`, `dt = 0.01`, `tf = 500.0` |
| Stage 2 maximum time step | 1.0 |
| Stage 2 minimum time step | 0.0001 |
| Adaptive step | `true` |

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

### Step-by-step

**01)** Start by creating the two-phase flow model and generating the mesh. Even though the reference problem is essentially one-dimensional, the example uses a very thin two-dimensional strip so that the solution can still be handled with the standard PorousLab mesh and post-processing tools. With `100` elements along the length and only `1` element over the height, the discretization is fine enough to capture the advancing saturation front while remaining inexpensive to run.

**Listing 5.1 - Model and mesh**

```matlab
%% MODEL
mdl = Model_H2();

%% MESH
[node, elem] = regularMesh(2.6, 0.5, 100, 1);
mdl.setMesh(node, elem);
```

**02)** Define the fluids and the porous medium. This benchmark focuses on immiscible two-phase displacement, so the key ingredients are the intrinsic permeability of the medium, the residual saturations, and the Brooks-Corey laws that relate saturation to both relative permeability and capillary pressure. In other words, this step tells the model how easily each phase flows and how pressure differences develop as the wetting phase advances.

#### Material parameters
> Unit note: PorousLab does not enforce a unit system. The values below are meaningful only when a consistent set of units is adopted.

| Parameter | Value | Unit | Object class | Object field |
| --- | --- | --- | --- | --- |
| Gas viscosity | 0.005 | Pa s | `Fluid` | `mu` |
| Intrinsic permeability | 1.0e-10 | m2 | `PorousMedia` | `K` |
| Porosity | 0.15 | - | `PorousMedia` | `phi` |
| Residual liquid saturation | 0.02 | - | `PorousMedia` | `Slr` |
| Residual gas saturation | 0.001 | - | `PorousMedia` | `Sgr` |
| Gas-entry pressure | 5.0e3 | Pa | `PorousMedia` | `Pb` |
| Brooks-Corey exponent | 3.0 | - | `PorousMedia` | `lambda` |
| Liquid relative permeability law | `BrooksCorey` | - | `PorousMedia` | `liqRelPermeability` |
| Gas relative permeability law | `BrooksCorey` | - | `PorousMedia` | `gasRelPermeability` |
| Capillary pressure law | `BrooksCorey` | - | `PorousMedia` | `capillaryPressure` |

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

**03)** Convert the prescribed saturation states into liquid pressure before assigning the boundary and initial conditions. Since the formulation uses liquid pressure and gas pressure as primary variables, the saturation values reported in the reference solution cannot be imposed directly. Instead, they are mapped through the capillary-pressure law,

$$
p_l = p_g - p_c(\overline{S}_l)
$$

where $\overline{S}_l$ is the target liquid saturation. In this example, the left boundary is set to a liquid saturation of `0.8`, while the initial state inside the domain corresponds to a liquid saturation of `0.05`.

**Listing 5.3 - Boundary and initial conditions**
> Unit note: PorousLab does not enforce a unit system. The values below are meaningful only when a consistent set of units is adopted.

```matlab
%% BOUNDARY AND INITIAL CONDITIONS
pc = @(Sl) (rock.Pb * ((Sl - rock.Slr)/(1.0 - rock.Slr - rock.Sgr))^(-1/rock.lambda));

mdl.setPressureDirichletBCAtBorder('left', 1.0e5 - pc(0.8));
mdl.setGasPressureDirichletBCAtBorder('left', 1.0e5);

mdl.setInitialPressureAtDomain(1.0e5 - pc(0.05));
mdl.setInitialGasPressureAtDomain(1.0e5);
```

**04)** Configure and run the transient analysis. A Newton solver with adaptive time stepping is used because the wetting front moves rapidly at the beginning and then slows down as the solution evolves. After the computation finishes, the script plots the capillary pressure field and extracts the liquid-saturation profile along the bottom edge, which is the quantity compared against the semi-analytical reference curve.

#### Analysis parameters

| Parameter | Value |
| --- | --- |
| Solver | `Newton` |
| Initial time | 1.0e-3 |
| Initial time step | 1.0e-3 |
| Final time | 1.0e3 |
| Maximum time step | 5.0 |
| Minimum time step | 1.0e-7 |
| Adaptive step control | `true` |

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

### Step-by-step

**01)** Start by creating the coupled `H2M` model, activate gravity, and discretize the vertical column. The geometry is intentionally simple: one element across the width and one hundred elements along the height. This makes the problem effectively one-dimensional while still using the same coupled hydro-mechanical framework employed in more general two-dimensional analyses.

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

**02)** Define the fluid phases and the porous medium. The water is treated as nearly incompressible, the gas phase is represented as an ideal gas, and the porous skeleton follows linear elasticity. The hydraulic constitutive response combines the Liakopoulos relations for capillary pressure and liquid relative permeability with a Brooks-Corey law for the gas relative permeability, which reproduces the benchmark formulation used in the paper.

#### Material parameters
> Unit note: PorousLab does not enforce a unit system. The values below are meaningful only when a consistent set of units is adopted.

| Parameter | Value | Unit | Object class | Object field |
| --- | --- | --- | --- | --- |
| Water bulk modulus surrogate | 1.0e25 | Pa | `Fluid` | `K` |
| Gas viscosity | 1.8e-5 | Pa s | `IdealGas` | `mu` |
| Gas molar mass | 0.028949 | kg mol^-1 | `IdealGas` | `M` |
| Gas temperature | 300 | K | `IdealGas` | `T` |
| Intrinsic permeability | 4.5e-13 | m2 | `PorousMedia` | `K` |
| Porosity | 0.2975 | - | `PorousMedia` | `phi` |
| Solid bulk modulus | 1.0e25 | Pa | `PorousMedia` | `Ks` |
| Residual liquid saturation | 0.2 | - | `PorousMedia` | `Slr` |
| Brooks-Corey exponent | 3.0 | - | `PorousMedia` | `lambda` |
| Young modulus | 1.3e6 | Pa | `PorousMedia` | `Young` |
| Poisson ratio | 0.4 | - | `PorousMedia` | `nu` |
| Density | 2000.0 | kg/m3 | `PorousMedia` | `rho` |
| Liquid relative permeability law | `Liakopoulos` | - | `PorousMedia` | `liqRelPermeability` |
| Gas relative permeability law | `BrooksCorey` | - | `PorousMedia` | `gasRelPermeability` |
| Capillary pressure law | `Liakopoulos` | - | `PorousMedia` | `capillaryPressure` |
| Minimum gas relative permeability | 1.0e-4 | - | `PorousMedia` | `kgrmin` |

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

**03)** Apply the mechanical and hydraulic boundary conditions, then initialize the stress state. The base is fixed vertically, the lateral boundaries are fixed horizontally, and the pressures at the top and bottom are prescribed to match the benchmark specification. Before writing directly to the stress variables stored at the integration points, the script calls `preComputations()` so that all internal data structures are ready for initialization.

**Listing 6.3 - Boundary and initial conditions**
> Unit note: PorousLab does not enforce a unit system. The values below are meaningful only when a consistent set of units is adopted.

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

**04)** Configure and run the transient hydro-mechanical analysis. The Newton solver is combined with adaptive stepping because the drainage process evolves over a wide range of time scales. Linear-system scaling is activated to improve robustness, and once the analysis is complete the script extracts the vertical profiles that are compared with the reference solution: liquid pressure, capillary pressure, gas pressure, liquid saturation, and vertical displacement.

#### Analysis parameters

| Parameter | Value |
| --- | --- |
| Solver | `Newton` |
| Initial time | 1.0e-2 |
| Initial time step | 1.0e-2 |
| Final time | 3.0e2 |
| Maximum time step | 60.0 |
| Minimum time step | 1.0e-4 |
| Adaptive step control | `true` |
| Linear-system scaling | `true` |
| Maximum Newton iterations | 15 |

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
