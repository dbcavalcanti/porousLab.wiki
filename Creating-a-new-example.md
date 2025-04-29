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

And it results in the following mesh:

Coming soon...


## **Definition of the materials**

Two different materials have to be defined. On the one hand, a `PorousMedia` material, representing the solid matrix, and on the other hand, a `Fluid` material, representing the water. Notice that, even though `PorousMedia` and `Fluid` have some by default properties, other values can be set.

```matlab
%% Create the porous media
rock = PorousMedia('rock');
rock.K     = 1.15741e-12;   % Intrinsic permeability (m2)
rock.phi   = 0.3;           % Porosity
rock.Young = 1.0e+6;        % Young modulus (Pa)
rock.nu    = 0.3;           % Poisson ratio

%% Create the fluid
water = Fluid('water');

%% Set the material to model
mdl.setMaterial(rock, water);
```

## **Definition of the problem conditions**

Once the model, the mesh and the materials are defined, it is time to define the conditions of the problem.

As seen at the beginning, the horizontal displacements are restricted at the lateral boundaries while both the vertical and horizontal displacements are also restricted at the bottom boundary. To impose them, the following commands must be used:

```matlab
%% Impose Displacements
mdl.setDisplacementDirichletBCAtBorder('bottom', [0.0, 0.0]);      % Bottom boundary
mdl.setDisplacementDirichletBCAtBorder('left',   [0.0, NaN]);      % Left boundary
mdl.setDisplacementDirichletBCAtBorder('right',  [0.0, NaN]);      % Right boundary
```

Atmospheric pressure must be imposed at the bottom border:

```matlab
%% Impose pressure boundary condition
mdl.setPressureDirichletBCAtBorder('top', 0.0);          % Top boundary pressure
```

And finally, the load at the upper boundary must be imposed to induce the consolidation process:

```matlab
%% Impose the load the top border
mdl.addLoadAtBorder('top', 2, -1.0e4);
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
