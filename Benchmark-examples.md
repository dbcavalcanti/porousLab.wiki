# Benchmark Examples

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

This benchmark verifies the elastoplastic implementation with the classical strip-footing problem in plane strain. The soil is weightless, and a rigid footing applies a uniform vertical pressure over a finite width at the ground surface.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/stripFooting_geom.svg" width="360" />
</p>

*Geometry and boundary conditions for the strip-footing problem.*

### Parameters

| Category | Parameter | Value |
| --- | --- | --- |
| Geometry | Domain size | 5 x 5 m |
| Mesh | Base mesh | 30 x 30 linear quadrilaterals |
| Mesh | Final interpolation | Quadratic elements |
| Model | Integration order | 2 |
| Material | Constitutive law | Drucker-Prager |
| Material | Young modulus | 1.0e7 kPa |
| Material | Poisson ratio | 0.48 |
| Material | Cohesion | 490 kPa |
| Material | Friction angle | 20 deg |
| Material | Dilation angle | 20 deg |
| Material | Mohr-Coulomb matching | `planestrain` |
| Load | Footing pressure | Prandtl limit pressure over `0 <= x <= 0.5 m` |
| Analysis | Solver | `Anl_NonlinearQuasiStatic('GeneralizedDisplacement')` |

### Step-by-step

1. Create the mechanical model, generate a warped regular mesh, convert it to quadratic elements, and resequence the nodes before assembly.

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

2. Define the porous medium with a Drucker-Prager constitutive law. The same example can also be run with Mohr-Coulomb, as discussed in the paper.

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

3. Constrain the lateral and bottom boundaries, then compute Prandtl's limit pressure and apply it over the footing width.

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

4. Run a nonlinear quasi-static analysis with generalized displacement control, monitor the top-left vertical displacement, and post-process the load curve and the plastic strain magnitude.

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

The final plastic strain magnitude shows the expected collapse mechanism, and the load-displacement response converges to the limit pressure predicted by Prandtl's solution.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/stripFooting_pemag_mc.svg" width="48%" />
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/stripFooting_result.svg" width="48%" />
</p>

*Strip footing results: plastic strain magnitude at the final step (left) and load-factor evolution with the monitored displacement (right).*

---

## Stress changes along a fault in a pressurized reservoir

Script: [example_m_pressurized_reservoir_fault.m](https://github.com/dbcavalcanti/porousLab/blob/main/examples/M/example_m_pressurized_reservoir_fault.m)

This example uses the `M` physics to assess stress changes produced by reservoir pressurization in the presence of a fault. The model starts from an initial pore pressure `P0 = 35 MPa`, and a reservoir overpressure `Delta P = 20 MPa` is applied afterward.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/ex_pressurizedReservoir_fault_geom.svg" width="420" />
</p>

*Geometry and boundary conditions for the pressurized-reservoir fault problem.*

### Parameters

| Category | Parameter | Value |
| --- | --- | --- |
| Geometry | Domain size | 4000 x 1000 m |
| Mesh | Structured mesh | 60 x 60 linear quadrilaterals |
| Model | Pore-pressure coupling | `mdl.addPorePressure = true` |
| Continuum | Young modulus | 11868.0e6 Pa |
| Continuum | Poisson ratio | 0.29 |
| Boundary load | Top compressive load | 70 MPa |
| Initial state | Initial pore pressure | 35 MPa |
| Reservoir perturbation | Pressure increment | 20 MPa |
| Fault | End points | `[1711.325, 0.0]` to `[2288.675, 1000.0]` |
| Fault | Cohesive law | Elastic |
| Fault | Normal stiffness | 1.0e15 Pa/m |
| Fault | Shear stiffness | `kn * (1 - 2*nu)/(2*(1 - nu))` |
| Embedded options | Condense enriched dofs | `false` |
| Embedded options | Symmetric SDA EFEM | `false` |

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

### Parameters

| Category | Parameter | Value |
| --- | --- | --- |
| Geometry | Domain size | 24 x 6 m |
| Mesh | Structured mesh | 48 x 12 linear quadrilaterals |
| Physics | Model | `Model_H()` |
| Continuum | Intrinsic permeability | 1.0194e-14 m2 |
| Continuum | Porosity | 0.3 |
| Boundary condition | Left top pressure | 120 kPa on `0 <= x <= 8 m` |
| Boundary condition | Right top pressure | 60 kPa on `12 <= x <= 24 m` |
| Fractures | Aperture | 1.0e-4 m |
| Parallel set | Angle | `-pi/4` |
| Parallel set | Spacing | 1 m |
| Random set | Number of fractures | 20 |
| Random set | Minimum fracture length | 1 m |
| Random set | Seed | 12345 |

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

Source note: no standalone Wijesinghe example script was found under `examples/` in this checkout. The workflow below follows the benchmark listings documented in the paper section bundled in `docs/wiki/pp_porousLab/2_body.tex`.

This benchmark follows the semi-analytical problem proposed by Wijesinghe for fluid injection into a single fracture embedded in an elastic porous medium. The example uses the `HM` physics and updates the fracture aperture during the transient stage.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/benchmarks/ex_wijesinghe_geometry.svg" width="380" />
</p>

*Geometry and boundary conditions for the Wijesinghe problem.*

### Parameters

| Category | Parameter | Value |
| --- | --- | --- |
| Geometry | Domain size | 25 x 1 m |
| Mesh | Structured mesh | 50 x 21 linear quadrilaterals |
| Continuum | Intrinsic permeability | 1.0e-21 m2 |
| Continuum | Porosity | 0.001 |
| Continuum | Young modulus | 60.0e9 Pa |
| Continuum | Poisson ratio | 0.0 |
| Boundary load | Top compressive load | 50 MPa |
| Initial pore pressure | Whole domain | 11.0 MPa |
| Fracture | Geometry | Horizontal line at `y = 0.5 m` |
| Fracture | Cohesive law | Elastic |
| Fracture | Shear stiffness | 100.0e9 Pa/m |
| Fracture | Normal stiffness | 100.0e9 Pa/m |
| Fracture | Initial aperture | 1.0e-5 m |
| Injection stage | Left fracture-mouth pressure | 11.9 MPa |
| Injection stage | Right boundary pressure | 11.0 MPa |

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

### Parameters

| Category | Parameter | Value |
| --- | --- | --- |
| Geometry | Domain size | 2.6 x 0.5 m |
| Mesh | Structured mesh | 100 x 1 linear quadrilaterals |
| Fluid | Gas viscosity | 0.005 Pa s |
| Continuum | Intrinsic permeability | 1.0e-10 m2 |
| Continuum | Porosity | 0.15 |
| Continuum | Residual liquid saturation | 0.02 |
| Continuum | Residual gas saturation | 0.001 |
| Continuum | Gas-entry pressure | 5.0e3 Pa |
| Continuum | Brooks-Corey lambda | 3.0 |
| Boundary data | Left gas pressure | 1.0e5 Pa |
| Boundary data | Left liquid saturation | 0.8 |
| Initial data | Initial gas pressure | 1.0e5 Pa |
| Initial data | Initial liquid saturation | 0.05 |
| Analysis | Time span | 1.0e-3 s to 1.0e3 s |
| Analysis | Adaptive step limits | `dtmax = 5.0`, `dtmin = 1.0e-7` |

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

### Parameters

| Category | Parameter | Value |
| --- | --- | --- |
| Geometry | Domain size | 0.1 x 1.0 m |
| Mesh | Structured mesh | 1 x 100 linear quadrilaterals |
| Model | Gravity | `true` |
| Water | Bulk modulus surrogate | 1.0e25 |
| Gas | Type | Ideal gas |
| Gas | Viscosity | 1.8e-5 Pa s |
| Gas | Molar mass | 0.028949 kg mol^-1 |
| Gas | Temperature | 300 K |
| Continuum | Intrinsic permeability | 4.5e-13 m2 |
| Continuum | Porosity | 0.2975 |
| Continuum | Solid bulk modulus | 1.0e25 Pa |
| Continuum | Residual liquid saturation | 0.2 |
| Continuum | Lambda | 3.0 |
| Continuum | Young modulus | 1.3e6 Pa |
| Continuum | Poisson ratio | 0.4 |
| Continuum | Density | 2000 kg/m3 |
| Boundary data | Bottom liquid pressure | 101225 Pa |
| Boundary data | Top and bottom gas pressure | 101325 Pa |
| Initial stress | Stress tensor components | `[101325; 101325; 0; 0]` Pa |
| Analysis | Time span | 1.0e-2 s to 3.0e2 s |
| Analysis | Adaptive step limits | `dtmax = 60.0`, `dtmin = 1.0e-4` |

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
