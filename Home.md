Welcome to the porousLab wiki!

### **Navigation**
- [Features](#features)
- [Benchmark Examples](#benchmark-examples)
- [Material Models](#material-models)
- [Analysis](#analysis)

## Features
- Different physics:
  - Mechanical
  - Single and two-phase flow in porous media
  - Hydromechanical with single and two-phase flow in porous media
- Considering strong discontinuities (fractures, faults, cracks) using an embedded approach;

## Pre-processing tools
- Structured mesh generation;
- Transforming linear interpolation meshes into quadratic;
- Routines to apply boundary conditions over the borders;
- Automatic identification of the discontinuities inside each element;
- Repel nodes from the continuum mesh that coincide with the discontinuity nodes
- Renumber the nodes of the mesh to reduce the sparsity of the matrices;

## Benchmark examples
Several validation examples for each physics are presented in the [benchmark](https://github.com/dbcavalcanti/porousLab/tree/main/benchmarks) folder.

### Single-phase fluid flow
- Dam example

### Two-phase fluid flow
- McWhorter
- Buckley-Leverett
- Liakopoulos
- Kueper and Frind
- CO2 plume

### Mechanical
- Bar traction
- Elastoplastic pressurized cylinder
- Notched beam with isotropic damage

### Single-phase hydromechanical
- Terzaghi consolidation

### Two-phase hydromechanical
- Liakopoulos

## Material models
The material models available are presented in [this](https://github.com/dbcavalcanti/porousLab/wiki/Material) wiki.

## Analysis
*porousLab* supports three types of analysis:
* Linear:
  - assembles and solves a linear system.
  - used to solve linear elastic mechanical problems or get the permanent response of a fluid flow problem
* Nonlinear
  - solves a nonlinear mechanical problem
  - includes several control strategies: load, displacement, arc length, generalized displacement...
  - provides the load factor vs. displacement response
* Transient
  - solves a transient problem using a fully implicit time integration scheme
  - supports both Newton-Raphson and Picard methods as the nonlinear solver
  - allows adaptive time stepping

