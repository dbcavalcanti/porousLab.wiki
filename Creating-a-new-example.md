# **Initialize the model object**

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