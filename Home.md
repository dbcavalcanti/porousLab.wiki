Welcome to the porousLab wiki!

**Navigation**
- [Features](#features)
- [Pre-processing tools](#pre-processing-tools)
- [Benchmark Examples](#benchmark-examples)
- [Analysis](#analysis)
- [Publications associated](#publications-associated)

## General features
`PorousLab` is designed as a modular and extensible computational framework for multiphysics FEM simulations of fractured porous media, targeting a broad audience that ranges from graduate engineering students to senior researchers.
To achieve this, the following key characteristics have been considered for its development.

**Open-source**.
`PorousLab` is an open-source project, distributed under the MIT license, to allow code inspection, contributions, and redistribution by its target audience.

**High-level programming language**.
The framework is fully developed in MATLAB, which offers a high-level programming language with numerous built-in functions, particularly for array operations. PorousLab requires only base MATLAB, has been validated on MATLAB R2022a and later, and does not depend on any additional MATLAB toolboxes. This allows for compact and easy-to-read code, thereby promoting a user- and developer-friendly computational environment that is accessible even to those with limited programming experience. At present, the framework is intended for MATLAB and is not compatible with GNU Octave.

**Object-oriented programming**.
The implementation of numerical methodologies follows the object-oriented programming (OOP) paradigm, which promotes modularity and extensibility.
The design of the implemented class architecture makes it straightforward to incorporate new features, often without the need to modify the existing codebase.

**Extensive documentation.**
The source code is thoroughly documented to assist users in writing simulation scripts and developers in familiarizing themselves with the code structure.
It includes Unified Modeling Language (UML) diagrams of OOP classes, HTML version of code files, a project 'wiki' with guided tutorials, as well as several benchmark examples.

**Graphical user interface**
The program features a simple graphical user interface (GUI) for pre- and post-processing, which facilitates usability without prior knowledge of the methods and attributes provided by the OOP classes.

**Regression tests**
`PorousLab` offers regression tests to check if the current results of benchmark models match with their reference results generated with a previous version of the code.
This ensures backward compatibility and guarantees that new modifications do not compromise verified implementations across the program.

**Version control**
The framework is version-controlled using \textit{git}, with project files hosted in a public GitHub repository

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
Several [validation examples](https://github.com/dbcavalcanti/porousLab/wiki/Benchmark-examples) for each physics are presented in the [examples](https://github.com/dbcavalcanti/porousLab/tree/main/examples) folder.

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

## Publications associated

1. Cavalcanti, D., Mejia, C., Roehl, D., de-Pouplana, I., Casas, G., & Martha, L. F. (2024). [Embedded Finite Element formulation for fluid flow in fractured porous medium](https://www.sciencedirect.com/science/article/abs/pii/S0266352X24003203). Computers and Geotechnics, 171, 106384.
2. Cavalcanti, D., Mejia, C., Roehl, D., de-Pouplana, I., & Oñate, E. (2024). [Hydromechanical embedded finite element for conductive and impermeable strong discontinuities in porous media](https://www.sciencedirect.com/science/article/pii/S0266352X2400363X). Computers and Geotechnics, 172, 106427.
