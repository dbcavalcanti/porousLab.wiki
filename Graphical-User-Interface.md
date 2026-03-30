# GUI Tutorial

The example below uses the **mechanical (`M`)** workflow and follows the same slope-stability setup used in [`examples/M/example_m_slope_stability.m`](examples/M/example_m_slope_stability.m).

## Before You Start

1. Open MATLAB in the repository root.
2. Open `gui/mainApp.mlapp` and click **Run**.

## Step 1. Create the Model

The GUI process begins with the model creation, where the user selects the type of physics to be modeled. 

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/gui/gui_01.png" width="30%" alt="Main PorousLab GUI window used to create a model">
</p>

## Step 2. Choose How the Mesh Will Be Added

After defining the desired physics, the user is prompted to generate or import the mesh. 

The mesh step offers two routes:

1. **Rectangular domain with structured mesh**
2. **Import**

For this slope-stability tutorial, choose **Import** and then click **Import mesh**.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/gui/gui_02b.png" width="70%">
      <br>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/gui/gui_03b.png" width="70%">
      <br>
    </td>
  </tr>
</table>

We offer an auxiliary process to generate a structured mesh by setting the domain's dimensions and number of subdivisions, which is useful for simple rectangular problems. 

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/gui/gui_02a.png" width="70%">
      <br>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/gui/gui_03a.png" width="70%">
      <br>
    </td>
  </tr>
</table>

## Step 3. Boundary conditions

After generating or importing the mesh, the physics window appears, providing a clear step-by-step interface for applying the necessary simulation settings. Each tab corresponds to a task that must be completed in sequence, reflecting the standard workflow followed when writing code manually. 

Once the mesh and physics are defined, the user proceeds to set the boundary conditions for the model. The GUI provides an easy way to apply prescribed displacements (Dirichlet boundary conditions) and loads (Neumann boundary conditions). Users can specify the location and type of boundary conditions and apply them directly to the model. For the slope-stability example, apply the supports in this order:

1. Set `Ux = 0` and `Uy = 0`, choose `border`, select `bottom`, and click **Apply**.
2. Keep `Ux = 0`, leave `Uy` unchecked, select `left`, and click **Apply**.
3. Repeat the same `Ux = 0` condition for the `right` border.
4. In the <strong>Neumann BCs</strong> tab, turn <strong>Body forces</strong> to <code>Yes</code> to include gravity.

This reproduces the standard setup of a fixed base with horizontal restraint on the two vertical boundaries.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/gui/gui_04.png" width="70%" alt="Bottom boundary fully fixed in the Dirichlet BC tab">
      <br>
      <em>First, fix both <code>Ux</code> and <code>Uy</code> along the bottom border.</em>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/gui/gui_05.png" width="70%" alt="Left boundary with horizontal displacement fixed">
      <br>
      <em>Next, fix only <code>Ux</code> on the left border.</em>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/gui/gui_06.png" width="70%" alt="Right boundary with horizontal displacement fixed">
      <br>
      <em>Repeat the same horizontal restraint on the right border.</em>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/gui/gui_07.png" width="70%" alt="Neumann BC tab showing body forces enabled">
      <br>
      <em>In the <strong>Neumann BCs</strong> tab, turn <strong>Body forces</strong> to <code>Yes</code> to include gravity.</em>
    </td>
  </tr>
</table>

## Step 4. Define the Material

Additionally, the material properties can be modified in the same window, where users can select a material model (e.g., Linear Elastic) and set the property values.

Open the **Porous media** tab and select **Drucker-Prager** as the material model. Then edit the table values and click **Update material**.

The values shown in the screenshots are:

1. `Young modulus = 20000 kPa`
2. `Poisson ratio = 0.4900`
3. `Density = 2 g/cm3`
4. `Cohesion = 50 kPa`
5. `Friction angle = 20 degree`
6. `Dilation angle = 20 degree`

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/gui/gui_08.png" width="40%" alt="Porous media tab with Drucker-Prager material properties">
</p>

## Step 5. Configure and Run the Analysis

Move to the **Analysis** tab and switch the analysis type to **Quasi-static**. Then choose the solution method and update the parameters before running.

The example shown here uses:

1. `Method = Cylindrical Arc Length`
2. `Initial increment = 0.1`
3. `Maximum increment = 0.5`
4. `Maximum load ratio = 10`
5. `Maximum number of steps = 70`
6. `Maximum number of iterations = 20`
7. `Target number of iterations = 9`

Click **Update analysis** first, then click **Run**. The text area on the right is useful for checking convergence while the computation is running.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/gui/gui_09.png" width="40%" alt="Analysis tab showing the quasi-static settings and run log">
</p>

## Step 6. Inspect the Results and Export the Model

After the analysis finishes, open the **Post-Process** tab. From there, you can:

1. Select a field such as `Ux`, `Uy`, `S1`, `E1`, or `PEMAG`.
2. Adjust the colorbar limits.
3. Plot a profile if you want values along a segment.
4. Click **Export model** to save the MATLAB model object.

The screenshot below shows the `PEMAG` field with manual colorbar limits from `0` to `1`.

<p align="center">
  <img src="https://github.com/dbcavalcanti/porousLab/blob/main/docs/figures/gui/gui_10.png" width="40%" alt="Post-processing tab showing the PEMAG contour plot">
</p>