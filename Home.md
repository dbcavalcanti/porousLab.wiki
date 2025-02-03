Welcome to the porousLab wiki!

### **Navigation**
- [Features](#features)
- [Benchmark Examples](#benchmark-examples)
- [Material Models](#material-models)
- [Analysis](#analysis)

## Features
More coming soon...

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
More coming soon...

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

