# How to Create an Example in PorousLab

The usage of the **PorousLab** framework follows a structured, object-oriented workflow with two main stages:

1. **Model definition and configuration**
2. **Analysis setup and execution**

The user interacts with two core objects:
- `mdl`: the model object (defines mesh, materials, BCs, etc.)
- `anl`: the analysis object (defines solver settings and runs the simulation)

## 🧠 Workflow Overview

Below is the typical workflow used to set up and run an example:

```matlab
% STEP 1: Create and configure the model object (mdl)
mdl = Model_H();                           % or Model_M, Model_HM, etc.
[node, elem] = regularMesh(...);          % or load mesh externally
mdl.setMesh(node, elem);                  % assign the mesh

% Define and assign material(s)
fluid = Fluid('water');
fluid.rho = 1000;
fluid.mu = 1e-3;
mdl.setMaterial(fluid);

% Apply boundary/initial conditions
mdl.setPressureDirichletBCAtBorder('left', 1e5);
mdl.setPressureDirichletBCAtBorder('right', 0);

% STEP 2: Create and configure the analysis object (anl)
anl = Anl_Linear();                        % or Anl_Transient, etc.
anl.setMaxIter(20);                        % set solver parameters

% STEP 3: Run the simulation
anl.run(mdl);

% STEP 4: Post-process results
mdl.plotField('pressure');
```

---

## 🧩 Pre-processing

### Mesh Generation

- Meshes are defined by:
  - `NODE`: matrix of node coordinates
  - `ELEM`: cell array of element connectivity

- Supported via:
  - Internal generators: `regularMesh(...)` for structured 2D grids
  - External tools: GMSH (see [Gmsh2PorousLab](https://github.com/dbcavalcanti/porousLab/blob/main/src/auxiliary/Gmsh2Porouslab.py))

- Set the mesh using:

```matlab
mdl.setMesh(node, elem);
```

This automatically initializes internal counters such as the number of nodes, elements, and degrees of freedom (DOFs).

---

### Boundary and Initial Conditions

Three options to apply BCs:

| Method | Description |
|--------|-------------|
| `setDirichletBCAtNode` / `setNeumannBCAtNode` | Target a specific node by ID |
| `setDirichletBCAtPoint` / `setNeumannBCAtPoint` | Find and apply to closest node from a point |
| `setDirichletBCAtBorder` / `setNeumannBCAtBorder` | Apply to named borders: `'left'`, `'right'`, `'top'`, `'bottom'` |

Physics-specific wrappers:
- Mechanics: `setDisplacementDirichletBCAtBorder`
- Hydraulics: `setPressureDirichletBCAtNode`, `setPressureDirichletBCAtBorder`

Neumann conditions (e.g., tractions or fluxes) are applied through equivalent nodal loads, and enriched formulations handle integration at discontinuities carefully.

---

## 📊 Post-processing

PorousLab provides built-in visualization tools via the `FEMPlot` class.

### Graphical Outputs

- `plotField('variable')`: Show contours of fields such as pressure or displacement.
- `plotFieldAlongSegment(p1, p2, 'variable')`: Evaluate a field along a segment.
- `plotDeformedMesh(scale)`: Show the deformed configuration (mechanical models only).

### Textual Outputs

- `printResults`: Print nodal values of primary variables (e.g., pressure, displacement).
- `printResultsHeader`: Customize headers for each model type.

---

## 🔍 Additional Resources

- [Slope Stability Example](https://github.com/dbcavalcanti/porousLab/blob/main/benchmarks/M/Example_SlopeStability.m)
- [Gmsh Export Script](https://github.com/dbcavalcanti/porousLab/blob/main/src/auxiliary/Gmsh2Porouslab.py)
