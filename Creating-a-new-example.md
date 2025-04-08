## **Initializatin of the model object**

To begin with, the model object must be created considering the physics that must be solved:

```matlab
%% Create the hydraulic model
mdl = Model_H();
```
The available models are attached in [Classes Documentation](https://github.com/dbcavalcanti/porousLab/wiki/Classes-documentation).

The model can be configured with options such as:

```matlab
mdl.massLumping     = true;  % Diagonalize compressibility matrix (mass lumping)
mdl.lumpStrategy    = 2;     % Impose the mass lumping strategy
mdl.isAxisSymmetric = true;  % The model is axissymetric
mdl.gravityOn       = true;  % The gravity is considered for the problem
```

## **Creation of the mesh**

The presented [Examples](https://github.com/dbcavalcanti/porousLab/tree/main/examples) use the `regularMesh` function to define the regular quadrilateral mesh. To use this function, you must specify the domain limits and the number of divisions in each direction:

```matlab
%% Create the mesh
Lx = 200.0;  % Horizontal dimension (m)
Ly = 6.0;    % Vertical dimension (m)
Nx = 30;     % Number of elements in the x-direction
Ny = 60;     % Number of elements in the y-direction
[node, elem] = regularMesh(Lx, Ly, Nx, Ny);
```

Notice that [`regularMesh`](https://github.com/dbcavalcanti/porousLab/blob/main/src/mesh/regularMesh.m) function also accepts additional inputs, such as the element type and an option to convert elements from linear to quadratic.

To end up the mesh creation process, the mesh nodes coordinates and connectivities must be set to the model:

```matlab
%% Set mesh to model
mdl.setMesh(node, elem);
```

## **Definition of the materials**




**Create the mesh**

`[mdl.NODE,mdl.ELEM] = regularMeshY(Lx, Ly, Nx, Ny);`

**Convert the mesh from linear to quadratic**

`[this.NODE, this.ELEM] = convertToQuadraticMesh(this.NODE, this.ELEM);`

**Different interpolation elements (linear pressure, quadratic displacement**

`differentInterpConversion(mdl);`

# **Create the material**

A data structure containing the fields _porousMedia_, _liquidFluid_ and _gasFluid_ must be created, such as

```matlab
mdl.mat = struct( ...
    'porousMedia', rock, ...
    'liquidFluid', water, ...
    'gasFluid', gas);
```
## Porous media 
The field porousMedia stores an object of the class PorousMedia.

## Fluid of the liquid phase
The field liquidFluid stores an object of the class Fluid.

## Fluid of the gas phase
The field gasFluid stores an object of the class Fluid or IdealGas.