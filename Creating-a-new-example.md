This page is dedicated to explain how a new example is created. The tutorial is made to solve the single-phase coupled hydromechanical [Terzaghi](https://github.com/dbcavalcanti/porousLab/blob/main/examples/HM/example_hm_terzaghi.m) consolidation problem.


**Navigation**
- [Description of the problem](#description-of-the-problem)
- [Initialization of the example and the model object](#initialization-of-the-example-and-the-model-object)
- [Creation of the mesh](#creation-of-the-mesh)
- [Definition of the materials](#definition-of-the-materials)
- [Definition of the boundary conditions](#definition-of-the-boundary-conditions)
- [Definition of the process](#definition-of-the-process)
- [Definition of the post-process](#definition-of-the-post-process)


## **Description of the problem**

Coming soon...


## **Initialisation of the example and the model object**

To initialize the example script, there path to source directory as well as the header of the framework must be included:

```matlab
%% Path to source directory
src_dir = fullfile(fileparts(mfilename('fullpath')), '..', '..', 'src');
addpath(genpath(src_dir));

%% Add the framework header
print_header;
```

Now, the model object must be created considering the physics that must be solved:

```matlab
%% Create the hydromechanical model
mdl = Model_HM();
```

The model can be configured with options such as:

```matlab
mdl.lumpStrategy    = 2;      % Impose the mass lumping strategy (if considered)
mdl.massLumping     = false;  % Diagonalize compressibility matrix (mass lumping)
mdl.isAxisSymmetric = false;  % The model is axissymetric
mdl.gravityOn       = false;  % The gravity is considered for the problem
```

To check the available models and the personalization options, go to [Classes Documentation](https://github.com/dbcavalcanti/porousLab/wiki/Classes-documentation).


## **Creation of the mesh**

To create the mesh, the length and the number of elements in both directions must be imposed. Then, the mesh is created and set to the model

```matlab
%% Create the mesh
Lx = 0.1;  % Horizontal dimension (m)
Ly = 1.0;  % Vertical dimension (m)
Nx = 5;    % Number of elements in the x-direction
Ny = 50;   % Number of elements in the y-direction
[node, elem] = regularMesh(Lx, Ly, Nx, Ny);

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

Despite [`PorousMedia`](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/PorousMedia.html) has some by default material properties, they can be modified as follows:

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

The definition of the fluid is analog to the porous media. In this case, two different fluid materials will be defined: one for the water, and the other for gas, using the [`IdealGas`](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/IdealGas.html) class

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


## **Definition of the problem conditions**

This section focuses on the definition of Dirichlet and Neumann boundary conditions, as well as the initial conditions of the problem.

### **Dirichlet boundary conditions**

The Dirichlet boundary conditions is used to impose a displacement, a liquid or a gas pressure, depending on the physics of the problem. These conditions can be imposed to a specific point, node or border:

```matlab
%% Displacement boundary condition
mdl.setDisplacementDirichletBCAtNode(15, [0.0, 0.0]);             % Impose 0 displacement in both directions at node 15
mdl.setDisplacementDirichletBCAtPoint([0.0, 0.5], [0.0, 0.0]);    % Impose 0 displacement in both directions at point [0, 0.5]
mdl.setDisplacementDirichletBCAtBorder('bottom', [0.0, 0.0]);     % Impose 0 displacement in both directions at bottom border
```

The syntax for both fluid pressure conditions is the same, expect for the imposed value, that only requires one term. Notice that, in the following piece of code, different pressure terms are imposed: liquid, gas and capillary.

```matlab
%% Pressure boundary condition
mdl.setPressureDirichletBCAtNode(15, 120.0);                  % Impose liquid pressure node 15
mdl.setGasPressureDirichletBCAtPoint([0.0, 0.0], 1.5e6);      % Impose gas pressure at point [0.0, 0.0]
mdl.setCapillaryPressureDirichletBCAtBorder('left', 5.0e+3)   % Impose capillary pressure at left border
```

Lastly, the boundary conditions can also be imposed depending on the position of the nodes. In the following case, a piezometric head is imposed depending on the x-coordinate position of the node:

```matlab
%% Imposing variable pressure boundary condition
for i = 1:size(mdl.NODE,1)
    if ((mdl.NODE(i,1) < 8.0) && (abs(mdl.NODE(i,2)-Ly) < 1.0e-9))       % From x=0.0m to x=8.0m, a water table of 12.0m is imposed
        mdl.setPressureDirichletBCAtNode(i, 120.0);
    end
    if ((mdl.NODE(i,1) > 12.0) && (abs(mdl.NODE(i,2)-Ly) < 1.0e-9))      % From x=12.0m to x=24.0m, a water table of 6.0m is imposed
        mdl.setPressureDirichletBCAtNode(i, 60.0);
    end
end
```

### **Neumann boundary conditions**

The imposition of Neumann boundary conditions follows the same idea as the Dirichlet ones. Neumann boundary conditions can be imposed at a node, point or border. 

Some usage examples are attached:

```matlab
%% Neumann boundary conditions usage examples
mdl.setPressureNeumannBCAtNode(60, 1.4e-06);             
mdl.setGasPressureNeumannBCAtBorder('left', 3.8e-05);
```

### **Initial conditions**

Initial conditions for liquid and gas pressure can be assigned either locally at selected nodes or globally throughout the domain. In contrast, capillary pressure must be defined globally.


```matlab
%% Initial liquid pressure conditions 
mdl.setInitialPressureAtNode(16, 200.0);         % Initial liquid pressure of 200 Pa at node 16
mdl.setInitialPressureAtDomain(200000.0);        % Initial liquid pressure of 200 kPa at the whole domain

%% Initial gas pressure conditions
mdl.setInitialGasPressureAtNode(4, 100000.0);    % Initial gas pressure of 100 kPa at node 4
mdl.setInitialGasPressureAtDomain(20000.0);      % Initial gas pressure of 20 kPa at the whole domain

%% Initial capillary pressure conditions
mdl.setInitialCapillaryPressureAtDomain(3.0);    % Initial capillary pressure of 3 Pa at the whole domain
```



## **Definition of the process**

Following the definition of the model, mesh, materials, and boundary conditions, the next step involves specifying the analysis procedure.

First of all, some required parameters must be defined, such as the time step or the total simulation time.

```matlab
%% Analysis basic parameters
ti        = 0.0;    % Initial time
dt        = 1.0;    % Time step
tf        = 500.0;  % Final time
```

According to the documentation, it is possible to employ an adaptive time-stepping strategy. To ensure convergence, appropriate values for the minimum and maximum time steps must be defined:

```matlab
%% Adaptive time step parameters
dtmax     = 50.0;   % Maximum time step
dtmin     = 0.001;  % Minimum time step
adaptStep = true;   % Adaptive step size
```

Once all the parameters have been defined, the transient solver—either [Newton](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/NonlinearScheme_Newton.html) or [Picard](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/NonlinearScheme_Picard.html)—must be selected. The solver is then configured using the specified parameters, and finally, the model can be executed.

```matlab
%% Run analysis
anl = Anl_Transient("Newton");                                  % Set up Newton as the nonlinear solver
anl.setUpTransientSolver(ti, dt, tf, dtmax, dtmin, adaptStep);  % Set up the analysis parameters
anl.run(mdl);                                                   % Execute the model
```




## **Definition of the post-process**

Once the model is executed, there are different ways to display results.

To begin with, the nodal results can be printed on the command window:

```matlab
%% Print results to the command window
mdl.printResults();
```

Another option to check the results is by plotting the field on the domain. This function is prepared to plot the liquid, gas or capillary pressure:

```matlab
%% Print the pressure contours on the domain
mdl.plotField('Pressure');           % Plot the liquid pressure contour
mdl.plotField('CapillaryPressure');  % Plot the capillary pressure contour
mdl.plotField('GasPressure');        % Plot the gas pressure contour
```

If you want to plot the results along a segment, you can use the `plotFieldAlongSegment` function by specifying the start and the end point as well as the variable you want to display:

```matlab
%% Print the results along a segment

% Specify the start and the end point of the segment
Xi = [0.0, 0.0]; 
Xf = [Lx, Ly];

% Specify the results to be displayed:
mdl.plotFieldAlongSegment('LiquidPressure', Xi, Xf, 500, 'x');     % Plot the liquid pressure
mdl.plotFieldAlongSegment('CapillaryPressure', Xi, Xf, 500, 'x');  % Plot the capillary pressure
mdl.plotFieldAlongSegment('GasPressure', Xi, Xf, 500, 'x');        % Plot the gas pressure
mdl.plotFieldAlongSegment('Uy', Xi, Xf, 500, 'y');                 % Plot the vertical displacement
```

For more details on the results display options, look up at [`Model`](https://raw.githack.com/dbcavalcanti/porousLab/main/docs/html/Model.html) documentation.
