This page is dedicated to explain how a new example is created.

**Navigation**
- [Initialization of the model object](#initialization-of-the-model-object)
- [Creation of the mesh](#creation-of-the-mesh)
- [Definition of the materials](#definition-of-the-materials)
- [Definition of the boundary conditions](#definition-of-the-boundary-conditions)
- [Definition of the process](#definition-of-the-process)
- [Definition of the post-process](#definition-of-the-post-process)





## **Initialization of the model object**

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

Two different types of materials can be defines: the porous media and the fluid (or fluids in the multi-phase flow case).

### **Definition of the porous media**

The porous media is defined as:

```matlab
%% Create porous media
rock = PorousMedia('rock');
```

Despite [`PorousMedia`](https://github.com/dbcavalcanti/porousLab/blob/main/src/material/PorousMedia.m) has some by default material properties, they can be modified as follows:

```matlab
%% PorousMedia property modification
rock.K                  = 4.5e-13;        % Intrinsic permeability (m2)
rock.phi                = 0.2975;         % Porosity
rock.biot               = 1.0;            % Biot's coefficient
rock.Ks                 = 1.0e25;         % Solid bulk modulus (Pa)
rock.Slr                = 0.0;            % Residual liquid saturation
rock.Sgr                = 0.2;            % Residual gas saturation
rock.Pb                 = 0.0;            % Gas-entry pressure
rock.lambda             = 3.0;            % Curve-fitting parameter
rock.liqRelPermeability = 'Liakopoulos';  % Liquid relative permeability
rock.gasRelPermeability = 'BrooksCorey';  % Gas relative permeability
rock.capillaryPressure  = 'Liakopoulos';  % Saturation degree function
```

### **Definition of the fluids**

The definition of the fluid is analog to the porous media. In this case, two different fluid materials will be defined: one for the water, and the other for gas, using the [`IdealGas`](https://github.com/dbcavalcanti/porousLab/blob/main/src/material/IdealGas.m) class

```matlab
%% Fluid materials definition
water = Fluid('water');

gas   = IdealGas('gas');
gas.mu = 1.8e-5;  % Viscosity (Pa*s)
gas.K  = 1.0e25;  % Compressibility/Bulk modulus (1/Pa)
```

### **Setting of the materials**

Finally, the materials must be set to the model as:

```matlab
%% Set materials to model
mdl.setMaterial(rock, water, gas)
```


## **Definition of the boundary conditions**

Coming soon...

## **Definition of the process**

Coming soon...


## **Definition of the post-process**

Coming soon...

